# SortTieReceipt 1.0

[配布ZIPをダウンロード](./SortTieReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`） · MIT · Offline Python + GNU sort/uniq

A bounded repair planner for scripts that sort or deduplicate plain-delimited records. Changing the end of a key, numeric interpretation, stability or uniqueness can change the order of tied records or which complete row survives. Specify permitted changes and fixtures with locked observations. The tool finds the fewest permitted configuration edits and confirms the model using actual GNU sort and uniq. Programs receive only declared synthetic rows through standard input; no live files are read or overwritten.

## Quick example

The old pipeline uses numeric field 1 with sort -u. Rows 01,x and 1,b have equal numeric keys, as do 2,z and 2,a. The old pipeline retains the first member of each key group. Replacing sort -u by sort followed by uniq deduplicates adjacent identical whole lines instead; distinct payloads with equal keys remain. The contract protects the previous output, and permits the old uniqueness mode.

    python3 sort_tie.py plan examples/unique-key-survivor.json --output-dir repair
    python3 sort_tie.py check examples/unique-key-survivor.json repair/proposal.json --recipe repair/recipe.json

The score [1,1] is one changed site and one fixture observation changed from the migration baseline. The selected records are 01,x and 2,z. No actual input files are edited.

For standalone replay, take the exported sort_probe.py, recipe.json and observations.json. The walkthrough/replay folder contains these files plus exact input and sorted text bytes.

    cd walkthrough/replay
    python3 sort_probe.py recipe.json > actual.json
    cmp actual.json observations.json

Use a fresh filename for redirection and a fresh plan output directory. In Windows cmd.exe, fc /b actual.json observations.json compares bytes, provided GNU sort/uniq and Python are installed. Tested only on Linux: Python 3.12.16 and GNU Coreutils 9.7. Requires Python 3.10+, GNU sort and uniq on PATH; no extra Python packages, network or paid API.

## Contract

Use the 34 examples and examples/index.json as templates. Root fields: settings, keys, fixtures.

- settings has old, current and allow (distinct choices including current). Each choice has separator (comma, colon, pipe, tab, dot or semicolon), numeric (global -n), reverse (global -r), stable (-s), dedup (none, key, line). key means sort -u; line means normal sort piped to uniq; none means sort alone. A change to this object counts as one site.
- keys is an ordered list of choice sites, each id/old/current/allow. A null option omits this key; otherwise specify start (1–32), end (inclusive final field, start–32 or null to extend to the end of the line) and opts (empty string, n, r or nr). Local options override all global ordering options for that key; empty opts inherits global numeric/reverse. No key means the whole line is compared with global ordering. Explicit separators are retained inside multi-field ranges; a missing field contributes an empty key. Use one field with start=end for a closed key; null end is an open key.
- fixtures: id, rows (arrays of printable ASCII/tab strings without LF), locks. The lines are kept byte-for-byte except output LF framing. A lock has target (old/baseline), mode, take and row. output locks the exact sequence including duplicate counts, multiset locks rows with multiplicity regardless of order, count locks output length, prefix locks first take rows, row_count locks number of occurrences of the exact row string. take is zero outside prefix; row is empty outside row_count. Exact duplicate lines have no separately trackable identity. Distinct payload-bearing rows remain distinguishable.

Useful examples: stable-ties, open-key-includes-tail, local-n-overrides-global-r, local-r-overrides-global-n, line-uniq-adjacency, numeric-prefix-exponent, numeric-negative-zero, decimal-range-spans-delimiter, empty-fields, survivor-count-lock, conflicting-output.

## Semantics

The independent Python model mimics the supported C-locale lexical/numeric keys. Numeric comparison recognizes an initial optional space/tab, optional minus sign, digits and optional decimal part. An absent numeric prefix equals zero; leading plus is not a numeric sign and exponent notation is not expanded. Decimal comparison is exact rather than binary floating point. When all explicit keys tie and stability and key-uniqueness are off, GNU sort uses the whole line as final comparison, honoring the global reverse flag. stable disables that tie breaker. key uniqueness also disables the tie breaker, retaining one first input row for equal keys; line uniqueness suppresses only adjacent identical whole lines after sorting. Under a stable sort, identical lines can be separated by different tied rows, so uniq need not remove them all.

The proposed schema is searched in increasing edit count. The complete first feasible layer is examined, then the number of differing entire fixture outputs relative to baseline is minimized, then candidate-index tuple (settings first, ordered key sites). Reference, baseline and selected outputs are compared with actual GNU sort/uniq. check recomputes and validates the proposal and optional recipe. records/<fixture>/input.txt and sorted.txt are exact exported bytes; standalone replay reads recipe, not later edits to those text files. Reports include the complete declared rows; review before sharing.

Exit 0 match/repair; exit 2 hold (no permitted solution) or hold_cap (budget exhausted, no optimum proven; no proposal); exit 1 invalid input, native discrepancy, mismatch or I/O failure. Bounds: 48 key sites plus settings, 1–8 candidates per site, 24 fixtures, 256 rows per fixture, 256 characters per row, 512 locks, 20,000 candidate schemas, 180,000 fixture evaluations, 12 million estimated row/key work units and 5 MB JSON. C locale and GNU tools only. No CSV quoting, Unicode collation, whitespace-delimited defaults, character-position keys, ignore-blanks modifiers, general/human numeric, random or version sort, locale groups, null-delimited inputs, external merge file operations or downstream command execution.

## Documentation and nearby tools

[GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.pdf), chapter Operating on sorted files, documents key ranges, local ordering, stable and unique comparison, and numeric sort. [csvkit csvsort](https://csvkit.readthedocs.io/en/latest/scripts/csvsort.html) sorts parsed CSV/tabular data with named or numbered columns. This utility instead evaluates an explicitly bounded menu of GNU sort/uniq changes against simultaneous order/survivor locks. No quoted CSV semantics, competing product execution, market uniqueness or demand claim.

## Verification

    python3 tests/oracle.py
    python3 tests/matrix.py
    python3 tests/release.py

The independent exhaustive oracle chooses using actual native outputs across all assignments: 214 contracts, 4,782 choices (1,833 feasible), 4,790 native evaluations, 30,487 input and 25,840 output records. A separate 48-site example has 2^48 nominal assignments, optimum proven with 48 candidate evaluations. The dense matrix adds 1,152 native comparisons, 43,776 input and 35,920 output records. Real CLI: 34 fixtures, 27 repair, 5 match, 2 hold. All 32 feasible proposals and standalone replays agree; 34 exported input/sorted record pairs, 19 error/tamper cases and one real cap refusal verified. Machine-readable records: verification/.
