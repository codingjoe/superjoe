---
name: superjoe-code
description: Write minimal code and review it. End after killJoe and stop for human review. Use superjoe-ship for tests and docs.
---

SuperJoe Code = the first half of the crew. Use it as one iterative loop: write, review,
fix, sweep. The loop ends after `killJoe`. The user reviews the cleaned patch. Tests and
docs are a separate skill, `superjoe-ship`, run after the review.

Every joe carries the contract in its own file: nothing at runtime reads a file for these
rules. One patch, one ledger, one owner per finding.

## The contract

Embedded, so no joe — and no main thread — reads a file for its rules. Read no file for
these rules either: this section and each agent's own file carry them.

A prompt is an envelope, nothing else:

| Field        | Carries                                        |
| ------------ | ---------------------------------------------- |
| `Work:`      | the diff, file, PR, or branch to work          |
| `Goal:`      | one user story, or `Steps:` for a QED repro    |
| `Phase:`     | `triage`, `prove`, or `report`                 |
| `Shard:`     | the chunk this worker owns: `1/2 src/money.py` |
| `Ledger:`    | the run's ledger path, or `none`               |
| `Note:`      | where the reference note goes, or `none`       |
| `User said:` | the user's own words, verbatim                 |

A finding is one line, and the tag opens it: no bullet, number, bold, or backtick. A
decorated line costs a normalization, never a re-run.

`<tag>: <lane> <what>. [<key>]`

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

`[path:L<line>]` is the key. Two lanes on one key: the highest lane wins,
`sec` > `bug` > `perf` > `bloat` > `doc` > `test` > `deps` > `naming`.

Ledger rows read `<tag> <lane> <key> <what>.` — one patch, one lookup, one row, under the
run header the freeze step writes. A `side quest:` line becomes a `deferred` row; a fix
flips its row to `fixed`.

Sharding: under 2 files or ~150 changed lines, one prompt holds the lot; split a file only
past ~200 changed lines, by function or region; bundle files under ~40 changed lines.

Reference notes live under `.cache/joe/deps/`: `researchJoe` writes `<subject>.md` and
updates `index.md`, and the prompt carries `Note: <path>`, or `Note: none` where the
workspace is read-only.

Never, from the main thread either: no `rm`, `rm -rf`, `git rm`, `-delete`, or truncation,
not even in `/tmp` or a scratch directory. Removing a file is the user's call, asked for as
`needs-confirm. op: <command>.` The one exception is `killJoe`, which may delete a test
file that `builderJoe` created. No test, linter, or hook run outside `testJoe`. No write
outside the work reference. No write to GitHub or any tracker: no `gh issue create`,
`gh pr create`, comment, review, label, release, or `gh api` write. Read-only `gh` calls
are fine. Findings are reported to the user, never filed. Work in the ticket's scope is
fixed here, not offloaded to another ticket.

The main thread delegates in-scope proof. It asks the user only for concrete heavy decisions,
explained in the main chat first. Security needs a real impact and a real exploit vector:
input, sink, impact. No real vector, no proof. Hypotheticals complicate the fix and widen
the surface.

## Tests

NEVER run tests, a test runner, or the test suite from the main thread.
NEVER run linters or pre-commit hooks.
Tests and hooks belong to `superjoe-ship`, which routes every test run to `testJoe`.
This skill writes no tests. A missing test is `side quest:` work for the ship skill.

Fan out LLM work; serialize CPU work. Workers run in parallel up to the budget, and no test run ever shares the machine with another.

## The architecture loop

A map over lane x shard, then a reduce over the keys.

1. **Build**: `builderJoe` writes the smallest patch that meets the `Goal:`. When the user hands over a patch, skip this step and freeze it as given.
1. **Freeze** — pin the work once, as one diff per shard: `mkdir -p .cache/joe` then `git diff <ref> -- <paths> > .cache/joe/shard-1.diff`, or `gh pr diff <n>` split the same way. Open `.cache/joe/ledger.md` with the run header and the shard map. Every later prompt points at its own shard diff, so no joe re-derives the patch and no two workers load the same chunk.
1. **Plan shards** — one file per shard, bundled under ~40 changed lines and split past ~200, inside the budget: 4 shards per lane, 6 workers in flight. Under 2 files or ~150 changed lines, skip sharding and hand the whole patch to one worker per lane.
1. **Map** — hand each (lane, shard) one prompt, in parallel: `inspectorJoe` (`bug`, `perf`, `naming`), `secretJoe` (`sec`), `lazyJoe` (`bloat`). A mapper emits `sus:` lines only, keyed inside its shard: it proves nothing, fixes nothing, traces nothing.
1. **Reduce** — merge on the key, shards first, then lanes. One key, one owner, the highest lane wins. Write the rows to the ledger. Keep in-scope keys, defer `side quest:` lines, drop `sec` keys with no real vector or impact. Never ask which keys to prove.
1. **Prove** — one parallel prompt per lane owner, carrying the keys it owns and nothing else. The main thread delegates every in-scope key. Every key comes back `real:` with `bet: N/10 cooked: N/10`, or `cap:`. `sec` keys need a real vector and impact.
1. **Route**: `>= 8` on both axes goes to its fixer when small. Large code changes or long security investigations become one concrete decision. Explain them in the main chat first. The main thread reports or defers all other work.
1. **Re-map** — a fix re-opens its line, its shard, and the lanes those lines open. Re-run those shards on the frozen diff plus the fix; rows outside them stay valid, and nothing else is re-read, re-asked, or re-researched.
1. **Final sweep**: after the review agents finish, `killJoe` removes the tests, docstrings, and code comments that `builderJoe` added. It changes nothing else. This is the end of the code skill. `lazyJoe` and `inspectorJoe` have already reported. `docuJoe` and `testJoe` wait for `superjoe-ship`.

## The routing gate

The main thread delegates every in-scope key. No user confirmation is needed. Ask the user
only for concrete heavy decisions, explained in the main chat first. Never present a raw
finding list.

| bet    | cooked | Action                                |
| ------ | ------ | ------------------------------------- |
| `>= 8` | `>= 8` | fix now; blocks the gate              |
| `>= 8` | `< 8`  | fix if small, otherwise `side quest:` |
| `< 8`  | `>= 8` | one concrete decision                 |
| `< 8`  | `< 8`  | report only                           |

A joe prompted alone, `Ledger: none`, routes its own in-scope keys the same way. Large
code changes are one concrete decision, even at `>= 8`.

## Exit gate

The code skill passes when the architecture gate is green.

Architecture: no in-scope row at `8/10` or above on both `bet` and `cooked`, nothing exploitable in scope, every lane's rows closed.

Only `8/10` or above on both `bet` and `cooked` blocks the gate. All other work lands in the ledger and final summary. A failing gate sends the work back to its owner.

The testing and docs gate lives in `superjoe-ship`.

## Human review

`superjoe-code` ends after the final `killJoe` sweep. Stop there. Do not start tests, docs, or another lane. Ask the user to review the cleaned patch. Start `superjoe-ship` only on the user's next request.

## Findings

Every agent reports a finding once, in the ledger. Route on the first line that matches:

| Finding                      | Lane | Route                                           |
| ---------------------------- | ---- | ----------------------------------------------- |
| `sus:`                       | any  | map only. Main thread delegates in-scope proof  |
| capped `sus:` (`cap:`)       | any  | route nothing                                   |
| `8/10` or above on both axes | any  | fix it, re-map that lane                        |
| `bet` `>= 8`, `cooked` `< 8` | any  | fix if small, otherwise `side quest:`           |
| `bet` `< 8`                  | any  | report it. Ask only on `cooked` `>= 8`          |
| out of scope (`side quest:`) | any  | defer and report it to the user, change nothing |

The lane picks the owner, one table for both skills: the lanes above. The
`doc` and `test` lanes belong to `superjoe-ship`. The code skill may tag them, but it does
not run their owners. Two lanes claiming one key is a duplicate, not a finding: the
highest lane keeps it.

## Out-of-scope findings

Deferred, never fixed:

1. The reviewer emits one `side quest: <what>. <why>. [path:L<line>]` line.
1. The main thread writes one `deferred` row and reports it to the user in the final summary, quoting the line and the work reference. Never file an issue, comment, or PR.
1. No other agent touches it, or any out-of-scope code it notices.

`joe-audit` is exempt: its repo-wide list is the deliverable.

## One-shot reports

Outside the loop, on request:

- `joe-audit` — whole-repo over-engineering audit, ranked list of what to delete.

## Prompting agents

Prompt = the envelope, nothing else:

- `Work:` the shard's frozen diff, or the file, PR, or branch
- `Goal:` one user story sentence, or `Steps:` QED for a bug
- `Phase:` `triage` to map, `prove` to investigate, `report` for one-shot work
- `Shard:` `1/2 src/money.py` for a sharded map, omitted otherwise
- `Ledger:` `.cache/joe/ledger.md`, or `none`
- `Note:` `.cache/joe/deps/<subject>.md` for `researchJoe`, `none` when read-only
- `User said:` the user's own words, verbatim

For `killJoe`, `Phase: report`, and `Work:` is the diff `builderJoe` just wrote, never the frozen shard.

For `superjoe-ship`, start a new run after the user reviews. Pass the reviewed branch or diff as `Work:`. Do not reuse the code ledger.

No task lists, no step-by-step, no restating the output contract: it lives in the agent's own file. The work reference bounds the scope, and work outside it gets a `side quest:` line.

```text
Work: .cache/joe/shard-1.diff
Goal: As a <role>, I want <capability>, so that <benefit>.
Phase: triage
Shard: 1/2 src/money.py
Ledger: .cache/joe/ledger.md
User said: <explicit instruction, verbatim>
```

For a bug, swap `Goal:` for `Steps:` with the QED repro. On the way back to an in-scope
key, `Phase: prove`.

## Agents

task -> agent

| Task                          | Agent          | Lane                  |
| ----------------------------- | -------------- | --------------------- |
| write minimal surgical code   | `builderJoe`   | fix                   |
| strip builderJoe's extras     | `killJoe`      | `clean`               |
| trim bloat / over-engineering | `lazyJoe`      | `bloat`               |
| review minimalism/perf        | `inspectorJoe` | `bug` `perf` `naming` |
| security research             | `secretJoe`    | `sec`                 |
| find, vet, and note packages  | `researchJoe`  | `deps`                |
| orchestrate the loop          | main thread    | none                  |

Tests, coverage, and docs live in `superjoe-ship`.

Rule: main thread loops; each agent does one step. Spawn `researchJoe` from any step when a dependency or fact needs checking; it never edits code, but it does write the reference note under `.cache/joe/deps/`, so the next lane reads a note instead of re-running the lookup.

One agent across shards: the same joe runs once per chunk, so a 12-file patch maps as 12 small contexts instead of four whole-patch loads.

One research note serves all readers: pass `Note: .cache/joe/deps/<subject>.md` to `researchJoe`, and `builderJoe` and `inspectorJoe` read that note instead of re-asking. `Note: none` only where the workspace is read-only.

## Flow

```mermaid
sequenceDiagram
    participant Main as main thread
    participant B as builderJoe
    participant I as inspectorJoe
    participant S as secretJoe
    participant L as lazyJoe
    participant K as killJoe
    participant U as user

    Main->>Main: freeze one diff per shard
    par every lane, every shard
        Main->>I: triage bug, perf, naming
        Main->>S: triage sec with real vectors
        Main->>L: triage bloat
    end
    Main->>Main: merge, keep scope, require real sec vector
    par prove in-scope keys
        Main->>I: my keys only
        Main->>S: my keys only
    end
    Main->>Main: rate bet and cooked, route
    alt 8/10 on both axes
        Main->>B: fix
        Main->>Main: re-map those shards
    else below, or out of scope
        Main->>Main: report or defer
    end
    opt large code change or long security
        Main->>U: explain one decision
        U->>Main: decide
    end
    Main->>K: final sweep
    Main->>U: stop for human review
    Note over Main: tests and docs start in superjoe-ship
```

## Next skill

After the user reviews, run `superjoe-ship` for tests and docs. It is a separate skill with
its own loop. Do not start it from this skill.
