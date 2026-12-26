# PruneFlowReceipt 1.0

[配布ZIPをダウンロード](./PruneFlowReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`） · MIT · Offline Python + GNU find

Review changes to a bounded GNU find search expression before using it in a script. A refactor can retain the visible filenames yet descend into a previously excluded directory, or lose printed paths because of logical operator precedence. Declare a synthetic directory tree, candidate changes and the observations to preserve. The tool finds the fewest permitted changes, exports the selected expression as data and validates the model using actual GNU find.

All native tests and replay operate on newly created temporary synthetic trees containing empty regular files and directories. The program never accepts a live search root, follows a symlink, runs a user-provided action, or reads real file contents.

## Try an example

The old expression skips directories named skip, while printing matching files elsewhere. The proposed migration enables depth-first evaluation (contents before their directory). The expression still calls prune on skip, but its descendants have already been evaluated. It can now include files that were previously excluded. The fixture locks evaluated paths, printed paths and prune-action records. The candidate that restores pre-order evaluation preserves those observations.

From the extracted directory, with Python 3.10+ and GNU find on PATH (tested on Python 3.12.16 and GNU findutils 4.10.0):

    python3 prune_flow.py plan examples/depth-nullifies-prune.json --output-dir repair
    python3 prune_flow.py check examples/depth-nullifies-prune.json repair/proposal.json --recipe repair/recipe.json

The selected settings use depth=false; score [1,1] means one edited settings/fragment site and one fixture with a changed total observation relative to the migration baseline. For a different problem, precedence-print-loss shows how removing parentheses around an OR can prevent one class of matching filenames from being printed.

To replay without the planner, take only the exported find_probe.py, recipe.json and observations.json. A copy is in walkthrough/replay.

    cd walkthrough/replay
    python3 find_probe.py recipe.json > actual.json
    cmp actual.json observations.json

This runs real GNU find in private throwaway directories, not in your project directory. Choose a new output directory for plan and a new name for redirection. A shell environment with GNU find is necessary; the Windows system find command is not GNU find. No network or third-party Python packages required.

## Contract

Copy one of 34 synthetic examples. The root object has settings, sites, fixtures.

- settings: old, current, allow (distinct settings choices including current). Each setting has depth (boolean), mindepth and maxdepth (integers 0–16). Depth 0 is the starting directory. The whole settings object counts as one change.
- sites: ordered token fragments. Each has id, old, current, allow. Fragment choices are arrays of already-tokenized strings, including an empty array to omit the fragment. They concatenate in order; parentheses or predicate arguments can cross fragment boundaries. Supported expression tokens are parentheses, !, -a (including implicit conjunction), -o, -true, -false, -type f/d, -name PATTERN, -path PATTERN, -prune and -print. Every valid expression must contain at least one explicit -print. Patterns use only ASCII letters, numbers, dot, underscore, space, hyphen, *, ? and (for path only) slash. Patterns are passed directly to find, without shell expansion. The path tested starts at "." or "./…". A name test matches only the base component.
- fixtures: id, entries and locks. Entries are {"path":"src/sub","type":"d"} or {"path":"src/sub/a.c","type":"f"}; list all required parent directories. The root "." is implicit. Paths are restricted to safe relative ASCII components, with no . or .. components. Empty fixture means an empty starting directory. Each lock has target (old or baseline), mode and path. printed is the sorted multiset of print invocations. evaluated is the sorted list of paths where the expression ran (not every kernel/file-system access). prune_actions is a sorted multiset of executed prune actions, including on files or under -depth where no descent is prevented. all combines these. Use printed_count/evaluated_count/prune_count and an existing displayed path (e.g. "./src/sub/a.c", or ".") to lock one record count. Other lock modes use an empty path. Sorting discards traversal order but retains duplicate records.

The full reference, baseline and selected observations and per-lock outcomes appear in the report. The proposal's choices are zero-based indexes, settings first then each fragment. check recomputes the optimum and checks recipe if given. No command is executed on a real user-supplied tree. If you later adapt the selected tokens to a live script, review them separately on appropriate test data.

Useful fixtures: prune-before-false (the prune side effect survives a later false test), not-prune-has-effect, file-prune-still-true, print-before-prune, mindepth-skips-root-prune, path-excluded-subtree-output-free vs path-excluded-subtree-lock-eval (same printed result, different evaluated paths), and conflicting-locks.

## Method, proof and boundaries

A small expression parser uses the precedence and short-circuit behavior of the supported operators; encountering prune during pre-order directory evaluation prevents recursive descent, even if a later part of the expression becomes false. Under -depth, the children are evaluated first; GNU find 4.10.0 still returns true for prune, but its descent effect is too late. At levels below mindepth the evaluator skips the expression rather than pruning.

The planner first checks baseline locks, then enumerates every permitted expression at increasing edit counts. At the first feasible count it checks the full cost layer, minimizing the number of changed whole fixture observations and then the candidate index tuple. A cap before proof yields hold_cap with no proposal. Native replay instrumented the original expression with NUL-terminated markers for the three observed record types; it also runs a separate uninstrumented expression using -print0 in place of -print to confirm the printed paths. Native reference, migration and selected observations must agree with the model for a result to be issued.

Exit 0: match or repair. Exit 2: hold (no permitted solution) or hold_cap (budget exhausted). Exit 1: invalid contract, reference/baseline expression rejected, native disagreement, proposal mismatch or I/O failure. A candidate containing invalid grammar or unsupported tokens is skipped. Bounds: up to 48 token sites plus settings, 1–8 candidates per site, 160 assembled tokens of at most 128 characters, 24 fixtures with 128 entries each, 16 levels, 512 locks, 20,000 candidate combinations, 200,000 fixture evaluations, 12 million estimated node-token work units and 5 MB JSON.

Deliberately unsupported: live filesystems, symlinks, permissions, file content, timestamps, hardlinks, locale-sensitive bracket patterns, regex, arbitrary find options, shell evaluation, deletion or command execution actions, implicit default print, directory enumeration order, OS filesystem races, non-GNU implementations. This is a bounded compatibility check, not a certificate of safety on arbitrary live data.

## Sources and nearby tools

- GNU findutils 4.10 manual, [Directories and Combining Primaries](https://docs.jade.fyi/gnu/findutils/find.html) (mirror of the versioned upstream manual), and installed GNU find --help. The manual discusses prune, depth, short-circuit operators and path/name matching. Some older manual versions phrase the depth/prune return value differently; this tool verifies the behavior with installed 4.10.0.
- [uutils findutils](https://github.com/uutils/findutils) is a replacement implementation of find and other commands, with improved expression diagnostics.
- [rawhide](https://github.com/raforg/rawhide) offers a C-like expression language to select files.

This project targets a separate task: minimum edits from a fixed, permitted menu under multiple fixtures and locks, including explicit action and evaluation records. These are documentation-based comparisons; no competing runtime was executed and no user demand or market exclusivity is asserted.

## Verification

    python3 tests/oracle.py
    python3 tests/matrix.py
    python3 tests/release.py

An independent oracle enumerates every assignment and uses native GNU find rendering on literal synthetic trees for compatibility, not the planner's Python AST to choose solutions. It checks 214 contracts, 3,274 assignments (3,271 valid, 1,014 feasible), and 3,282 native fixture evaluations including instrumented and uninstrumented output checks for valid expressions. A 47-mutable-site case has 2^47 nominal combinations, but 47 candidates prove an optimum. Additional precedence/depth matrix: 3,072 fixture evaluations, 19,914 evaluated paths, 10,224 printed records, 3,284 prune action records. The actual CLI ran all 34 fixtures (29 repair, 3 match, 2 hold), all 32 feasible outputs checked and replayed the exported standalone native probe. Eighteen negative tests and one real cap refusal passed. Verification files are under verification/. Tested Linux GNU findutils 4.10.0 only.
