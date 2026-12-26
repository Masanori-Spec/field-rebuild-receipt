# FieldRebuildReceipt

[配布ZIPをダウンロード](./FieldRebuildReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Preserve approved AWK record layouts and downstream field bindings across record-edit migrations.**

MIT | Free offline Python 3.10+ standard library planner | Existing mawk for native execution

日本語（配布ZIP内: `README.ja.md`） · Method, sources and validation（配布ZIP内: `VALIDATION.md`）

## The problem

An export job receives a row with deliberately preserved whitespace, such as leading spaces, a zero-padded item ID and a tab. Even assigning a field to itself with AWK's $1=$1 reconstructs $0 using OFS, which may erase those delimiters. Changing OFS by itself does not rewrite the source row. Also, the internal field vector can remain two or more fields while the emitted text splits into a different vector when a downstream process reads it.

FieldRebuildReceipt compares a bounded sequence of declared AWK field/record operations using old and current strategies. It searches only authorized alternatives, preserving selected old or current observations and explicit downstream reparse conditions. It can retain the existing row for genuinely unchanged assignments, or replace an exact original field interval and reparse the record when that does not alter the intended field vector. It rejects unsafe span edits rather than pretending empty or delimiter-containing fields are always representable. The selected program is then emitted and executed with actual mawk.

## Try it

Extract the ZIP and enter its FieldRebuildReceipt folder:

    python field_rebuild.py plan examples/touch-layout-preserve/contract.json --output reviewed.json > report.json
    python field_rebuild.py check examples/touch-layout-preserve/contract.json reviewed.json
    python native_awk.py examples/touch-layout-preserve/contract.json reviewed.json --output-dir native
    LC_ALL=C mawk -f native/program.awk

The touch-layout-preserve example has a raw row beginning with two spaces, field 001, whitespace including a tab and field bb, and trailing spaces. The current native self-assignment canonicalizes that row to "001 bb". The old keep strategy leaves the field vector and raw whitespace intact. The smallest permitted repair is changing one operation to keep.

splice-actual-edit shows a genuine edit that changes BB to Z but preserves leading, separating and trailing whitespace. empty-token-comma-repair shows why changing output separator AND reader configuration can matter: a deliberately empty internal field can be lost when read under whitespace splitting. The plan can restore roundtrip only with an allowed compatible representation. single-empty-field-not-representable demonstrates the limit: a lone empty internal field represented by an empty record becomes zero fields when split.

There are 36 synthetic examples. Each contains its input text, a contract and the review receipt. 28 ready examples also contain a checked proposal, generated AWK program, actual native trace, final output text and handoff.tsv. Eight deliberately hold.

## Contract

Use an example contract.json as the template. The top-level fields are:

- initial: {"fs":" ","ofs":" ","reader":" "}, the common initial splitting, output separator and separate downstream reader setting before each record is assigned.
- records: [{"id":"r0","raw":"  A B  "}]. Each row is plain printable ASCII/tab, no embedded LF/CR/NUL. IDs are unique and each record independently starts with the same settings.
- ops: the shared ordered operations, each with kind, old, current and allow (permitted choices including current). Content-edit intent is fixed, only permitted strategy/settings may vary.
- locks: selected observations for a record ID and step (0 is initial, 1 is after the first operation, etc.).

All records execute the same choices. A site setting can vary by operation, but is shared across records for that operation.

Operations:

| Kind | Extra fields | Choices and meaning |
|---|---|---|
| write | index, value | Assign the literal value to the 1-based field. native/splice/keep. |
| touch | index | Assign the existing field string, or empty if out of range. native/splice/keep. |
| resize | size | Set NF to a specified nonnegative field count. native/keep. |
| fs | none | A supported input separator choice. Does not independently reparse an already-observed row. |
| ofs | none | A permitted output separator string (ASCII/tab, max 16). |
| reader | none | A supported downstream reader separator choice. |
| reset | value | apply only; assign the supplied raw string to $0. |
| reparse | none | apply only; assign $0=$0 to reparse under the current FS. |

Supported input/reader separators: space (special AWK whitespace splitting), comma, colon, pipe and TAB. All non-space choices are literal single-byte separators, not user regex. Space mode trims boundaries and collapses space/tab runs. A genuinely empty record splits into zero fields, including under literal separators. A literal separator otherwise preserves empty fields including the leading/trailing ones.

Strategy definitions:

- native uses actual $i=value or NF=n semantics, reconstructing $0 with OFS. Assigning beyond NF extends intervening empty fields. Referencing missing fields alone does not create them.
- keep is permitted only if the target field already exists with identical textual value, or resize leaves NF unchanged. It makes no actual field/record change.
- splice is permitted only for an existing field with a trustworthy exact raw interval. Reparse the current raw row under current FS, require the same complete internal field vector, replace that one interval, and require reparsing the candidate to yield the exact intended updated vector. Assign the candidate to $0 so other fields and raw gaps survive. It cannot extend NF, and may reject a delimiter-containing/empty replacement, inconsistent FS/OFS or stale field binding. This is intentionally a guarded adapter, not standard AWK assignment semantics.

Examples of locks:

    {"id":"r0","step":1,"target":"old","mode":"raw"}
    {"id":"r0","step":2,"target":"baseline","mode":"fields"}
    {"id":"r0","step":3,"target":"self","mode":"roundtrip"}

For old/baseline targets, raw compares whole row text, fields compares exact ordered internal field strings (including their count), reader compares the downstream parsed vector, layout compares the exact leading/inter-field/trailing raw gaps under each snapshot's reader separator, and free reports without requiring equality. roundtrip compares the candidate's actual downstream field vector with its own internal vector; it uses target:self. The layout lock is about gaps, not fixed character column widths, and does not itself pin field values. A baseline that took an unavailable action has no subsequent observation; it cannot be used as a required target.

All stages intentionally force observation of $0 and NF before proceeding. This models a scheduled pipeline with explicit observation after each operation; arbitrary AWK programs with different lazy-evaluation or record-loading order may behave differently.

## Exact selection and output

Objective is lexicographic: number of changed operation choices, then number of record/step observations differing from baseline (raw string, internal field vector, downstream vector or reader gaps; unavailable counts as a difference), then ordered strategy/setting strings. Locks are mandatory. Current settings with a valid trace and all locks passed win at zero edits.

The planner tracks the complete record-state tuple jointly for every record. For the same state at the same stage, all future choices have identical consequences. It retains the best accumulated score and choice prefix, which gives the exact bounded optimum. If no supported valid choices can pass the locks, HOLD. If the search resource bound is reached, HOLD_CAP with no proposal and no impossibility claim.

The proposal binds the canonical contract SHA-256, choices, score and selected trace digest; check recomputes it. native_awk.py rechecks the selected proposal, generates a finite standalone mawk program using safe encoded literal input and fixed operations, executes it in the C locale, reads the real $0, NF, field strings and independent split results at every step, and refuses a mismatch. It writes native.json, native-trace.tsv (hex for byte-exact values), output.txt (one final ASCII LF row per input record) and program.awk. Run the exported program itself with mawk -f to replay the TSV. It contains the exact contract records and finite operation schedule, not a generic stdin filter. No arbitrary user-supplied AWK source is executed or rewritten.

Exit 0: match/repair/check/native output success; exit 2: plan hold or hold_cap, no proposal; exit 1: invalid contract, old trace unavailable, mismatched proposal, I/O or native mismatch. --output and --output-dir must be new; shell redirection can overwrite so never redirect onto input.

## Bounds and limitations

24 records; 64 operation sites; 64 internal fields; source line and reset max 512 characters; write string max 256; OFS max 16; internal raw state max 4,096 characters; 12 choices/site; 1,024 locks; JSON <=5 MB. The reader may split more fields than the internal limit, bounded by the raw length. Search limits: 5,000 frontier states, 6 million logical state-size units, 180,000 transitions or one million record transitions. These are implementation caps, not measured memory/time. Any native invocation has a 30-second timeout. A strategy outside supported state bounds is treated as unavailable rather than a valid transition.

Only ASCII printable text/tab, C locale and supported single-character separators. This is not CSV quoting, arbitrary regex FS, multiline or binary records, numeric coercion/arithmetic repair, arbitrary source transformation, dynamic pattern actions or unobserved lazy execution. Old reference and allowed adapter choices must be explicitly reviewed. No outside files, account, network or install are required for the planner or native synthetic replay. Other AWK dialects/versions, production performance, actual downstream software beyond actual mawk split and demand are not verified.

## Reproduce

    python -B tests/oracle.py
    python -B tests/oracle.py --pure
    python -B tests/guards.py
    python -B tests/fixtures.py

Fixture generation creates new example folders, so move the supplied examples aside first. The planner/check alone need only Python. The tests require already-installed mawk. Reports and precise native checks are in VALIDATION.md and verification/.
