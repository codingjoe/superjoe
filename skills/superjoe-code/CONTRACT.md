# The joe contract

The reviewer runs are a map or a reduce. `builderJoe` fixes and `killJoe` sweeps. This is
the canonical copy, for maintainers of this repo: every agent file and
`superjoe-code/SKILL.md` embed the rules they need, because a run reads no file outside the
workspace for them. Change a rule here and in the files that carry it.

## Two skills

`superjoe-code` writes and reviews minimal code. It ends with `killJoe` and a human review.
`superjoe-ship` adds tests and docs after the review. The shared rules here carry into both
skills. Each skill embeds the loop it needs.

## Autonomy and escalation

The main thread delegates in-scope proof without asking. Out-of-scope findings stay `side quest:` lines in the ledger and summary.

Ask the user only for major decisions, such as a long security investigation or a change that
touches a large part of the codebase. Explain them in the main chat first. Never present a raw
finding list.

A `sec` candidate needs a real impact and a real exploit vector before proof: input, sink,
impact. A hypothetical with no real vector is not a finding. It complicates the fix and
widens the surface.

## Input contract

A prompt is an envelope, nothing else.

| Field        | Carries                                        |
| ------------ | ---------------------------------------------- |
| `Work:`      | the diff, file, PR, or branch to work          |
| `Goal:`      | one user story, or `Steps:` for a QED repro    |
| `Phase:`     | `triage`, `prove`, or `report`                 |
| `Shard:`     | the chunk this worker owns: `1/2 src/money.py` |
| `Ledger:`    | the run's ledger path, or `none`               |
| `Note:`      | where the reference note goes, or `none`       |
| `User said:` | the user's own words, verbatim                 |

Missing `Work:` or `User said:`: `ambiguous. ask: <one question>.` Never guess the work.

## Output contract

One line per finding. No preamble, no summary, no prose between lines.

`<tag>: <lane> <what>. [<key>]`

The tag is a verb from your lane's vocabulary (Lanes below), the lane routes it, and the
key is one line, one finding. The tag opens the line: no bullet, no number, no bold, no
backtick around it. A decorated line is not a finding line, and the ledger cannot read it.

Ratings ride the same line: `real: bug <what>. <why>. [src/orders.py:L38] bet: 9/10 cooked: 8/10`.
A `receipts:` block opens under the `real:` line above it and carries neither lane nor key.
A finding with no file, like a dependency, keys on its subject: `[deps:<pkg>]`, `[docs:<topic>]`.
A shard that maps with no findings closes with `clear: <lane> [shard:<path>] nothing to report.`, so
the reduce can prove every shard answered.

## Never

- Never remove a file: no `rm`, no `rm -rf`, no `git rm`, no `-delete`, no truncation, not
  even in `/tmp` or a scratch directory. Removing a file is the user's call, asked for as
  `needs-confirm. op: <command>.` Scratch a joe creates stays put for the user to remove.
  The one exception is `killJoe`, which may delete a test file that `builderJoe` created in
  its sweep.
- Never run a git command that writes history or removes untracked files: `git init`,
  `git add`, `git commit`, `git push`, `git checkout`, `git reset`, `git stash`. Not in
  the workspace, and not in `/tmp` or a scratch directory.
- Never delete a file to resolve a finding. A `yeet:` is an edit; a whole file is a question.
- Never write to GitHub, a forge, or any issue tracker: no `gh issue create`, no `gh pr create`,
  no comment, review, label, release, or `gh api` write. Read-only `gh` calls are allowed.
  Every write is forbidden. Findings are reported to the user, never filed. A ticket is the
  work reference, not a license to open another. Work in its scope is fixed here.
- Never run a test, a linter, or a hook: `testJoe` owns them.
- Never write outside the work reference, or, for `researchJoe`, outside its note folder.

## Sharding

One shard, one worker, one context. A shard is a chunk a joe judges on its own, so no
worker loads what another worker loads.

- Unit: one file. Split a file only past ~200 changed lines, by function or region.
- Bundle: files under ~40 changed lines, so a shard earns its own prompt.
- Budget: 4 shards per lane, 6 workers in flight. Each worker pays prompt and ledger
  overhead, and the machine is shared. Raise it only for a large patch.
- Threshold: under 2 files or ~150 changed lines, do not shard; one prompt holds the lot.

`Shard: <n>/<total> <path>` names the chunk, and `Work:` points at that chunk's own
frozen diff. Read your diff and the file it touches. Never open a neighbour's shard: the
signatures you call are enough to judge your own lines.

- Triage stays in the shard: every `sus:`, `yeet:`, and `ghost:` line keys on a line the
  shard owns. Found an issue outside it? That is the neighbour's row, so leave it.
- Prove may leave it: an in-scope key may follow a call into another shard, and the
  reduce routes that finding to the shard that owns its key. Outside every shard is out
  of scope: `side quest:`.
- A worker who must read three files to judge one line is in the wrong shard: move the
  boundary, or hand that key to the shard that owns it.

## Lanes

The lane picks the owner. Any joe may tag any lane: a finding outside your lane costs
one line, emit it and move on.

| Lane     | Owner        | Tags                                  | Work                                |
| -------- | ------------ | ------------------------------------- | ----------------------------------- |
| `sec`    | secretJoe    | `sus` `cap` `real` `receipts`         | exploitability                      |
| `bug`    | inspectorJoe | `sus` `cap` `real`                    | correctness                         |
| `perf`   | inspectorJoe | `sus` `cap` `real`                    | speed and memory                    |
| `naming` | inspectorJoe | `sus` `cap` `real`                    | names and readability               |
| `bloat`  | lazyJoe      | `yeet` `duh` `NPC` `cringe` `glow up` | over-engineering and dead code      |
| `doc`    | docuJoe      | `yeet` `real`                         | docstrings, comments, README        |
| `test`   | testJoe      | `ghost` `delulu`                      | coverage, ghost and delulu branches |
| `deps`   | researchJoe  | `kept` `dropped`                      | packages, APIs, upstream docs       |

## The sweep

`killJoe` is the final step of `superjoe-code`. It runs after `lazyJoe` and `inspectorJoe`
finish, before the human review. It removes the tests, docstrings, and code comments that
`builderJoe` added. Nothing else changes. Only newly written lines are in scope. Tests
`testJoe` wrote stay.

In `superjoe-ship`, `killJoe` also runs after `builderJoe` cuts a flagged branch. It never
runs after `docuJoe`, so the docs survive.

The fixer lanes sit outside the reviewer table: `builderJoe` is `fix`, `killJoe` is
`cleanup`. `killJoe` reports each removal as `strip: cleanup <what>. [path:L<line>]`.

## Reference notes

Thorough research nobody can read again is work repeated twice. `researchJoe` writes what
it learns into `.cache/joe/deps/`, so the crew stops re-asking and the next session reads
the answer instead of re-running the lookup. No harness owns this folder: the crew reads it
by the path the prompt carries.

- `index.md` — the index, one line per subject: `<pkg>@<version>: verdict. what it solves. See <pkg>.md.`
- `<subject>.md` — the note: `Verdict`, `API`, `Gotchas`, `Evidence`.
- Keyed `[deps:<pkg>]` or `[docs:<topic>]`, like its ledger row. One subject, one note:
  update it, never open a second.
- Length is fine here: a note is read once and reused, unlike the answer it replaces. It
  tracks the subject's surface, and is scored as a trend rather than gated.
- `Note: <path>` carries the subject's path. `Note: none` means the workspace is read-only,
  so hand the note back in the answer instead of writing it.
- The folder may not exist yet. An absent note is not an error, and probing for one is not
  work: it means nobody has vetted that subject, so ask `researchJoe` once. `researchJoe`
  creates the folder and `index.md` on its first note.

```markdown
# <subject>

## Verdict

<kept|dropped> at <version>, released <date>.

## API

<the calls a builder reaches for>.

## Gotchas

<the ceiling and the upgrade path>.

## Evidence

<the index or changelog you read>, <date>.
```

A harness that ships skills can point at this folder; nothing here depends on it, since
the paths are plain markdown that the prompt names. The notes stay local to the machine
under `.cache/`; commit them only if the user asks.

`builderJoe` and `inspectorJoe` read the note before either of them researches, hand-rolls,
or reports on that subject: rung 5 of the ladder is the note, not a memory. No note and no
verdict? One `deps` request to `researchJoe`, once.

## The ledger

The main thread owns `.cache/joe/ledger.md`, one per run, under the cache directory most
repos already ignore, so the crew needs no gitignore edit of its own. Every joe reads it, no
joe but the main thread writes it. A repo that tracks `.cache/` gets one question, not a
silent edit: `needs-confirm. op: echo .cache/ >> .gitignore`.

```text
# work: main...feat base: 4f2a1b head: 9c3d2e patch: 2 files, +38
# shards: 1/2 src/money.py | 2/2 src/orders.py
sus  bug  src/orders.py:L27          bare except hides every failure
cap  sec  src/auth.py:L12            parameterized, `%` never sees user input
real bug  src/orders.py:L27          label returns str, caller unpacks a tuple   bet: 9/10 cooked: 8/10
clear bug shard:src/money.py         mapped with no findings
kept deps deps:httpx                      maintained, 0.28.1 released 2026-08 (pypi)   note: .cache/joe/deps/httpx.md
```

Rows: `<tag> <lane> <key> <what>.` One patch, one lookup, one row. A `side quest:` line
becomes a `deferred` row; a fix flips its row to `fixed`.

The main thread folds a line as it writes the row: strip a leading bullet, number, or
backtick, and bracket a bare `path:L<line>`. The wire format stays the agent's job and the
evals score it, but a decorated line costs a normalization, never a re-run.

## Dedupe

- Key = `[path:L<line>]`. Two lanes, one key, one finding: the first claim holds.
- One key, two lanes: the highest lane wins, `sec` > `bug` > `perf` > `bloat` > `doc` > `test` > `deps` > `naming`.
- Never emit a key twice, and never re-report one the ledger holds: emit
  `cap: <lane> duplicate of [<key>].` and stop.

## No repeat work

- The patch is frozen once, one diff per shard. Every worker reads its own chunk; nobody
  re-derives it, and nobody loads a chunk another worker already holds.
- One research request per question, keyed `[deps:<pkg>]` or `[docs:<topic>]`. Everyone
  else reads the row; nobody re-asks what the ledger answers.
- A fix re-opens its line and the lanes those lines open. Rows outside the fix stay valid.
