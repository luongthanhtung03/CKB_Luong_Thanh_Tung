# CKBuilder Weekly Report — Week 9

**Participant:** Luong Thanh Tung ([@luongthanhtung03](https://github.com/luongthanhtung03))
**Track:** Builders'
**Week:** 9 — 23 – 28 Nov 2026
**Publication date:** 2026-11-30

> **Tooling.** Built with Claude Code as a pair programmer; every commit is
> co-authored. This report was drafted by Claude Code from my fact sheet and
> reviewed and edited by me.

---

## This week in one table

| | |
|---|---|
| **Focus** | Three ckb-cycle-tools releases: named frames for stripped deployed binaries (1.5.0), `ckb-cycles bench`, the cargo bench workflow quake suggested (1.6.0), and a docs pass (1.6.1); a hardening pass on ckb-session-kit (2.3.0, session lock unchanged), then `recoverSessions` that never loses a sent sweep, a docs pass and an integration walkthrough (2.4.0), then 2.4.1 so one recovery call sweeps every session; CrowdCell's pre-merge asks done and a second pull request; ckb-js-vm#104 approved and merged, and #105 opened; the mainnet atlas re-run |
| **Dates** | 24 Nov: session-kit 2.3.0 and cycle-tools 1.5.0 and 1.6.0 on npm; CrowdCell PR #14 updated, PR #15 opened; ckb-js-vm#104 green; second review rounds asked on #46 and #47 · 26 Nov: ckb-js-vm#104 on LLVM 19 from the Ubuntu 26.04 archive; mainnet atlas re-run pushed and posted; session-kit integration walkthrough; cycle-tools 1.6.1 on npm · 27 Nov: ckb-js-vm#104 approved and merged by mohanson · 28 Nov: ckb-js-vm#105 opened; session-kit 2.4.0 and 2.4.1 on npm; cycle-tools demo e2e fix pushed |
| **npm** | [ckb-session-kit 2.3.0](https://www.npmjs.com/package/ckb-session-kit/v/2.3.0) (24 Nov), [ckb-cycle-tools 1.5.0](https://www.npmjs.com/package/ckb-cycle-tools/v/1.5.0) and [1.6.0](https://www.npmjs.com/package/ckb-cycle-tools/v/1.6.0) (24 Nov), [1.6.1](https://www.npmjs.com/package/ckb-cycle-tools/v/1.6.1) (26 Nov); [ckb-session-kit 2.4.0](https://www.npmjs.com/package/ckb-session-kit/v/2.4.0) and [2.4.1](https://www.npmjs.com/package/ckb-session-kit/v/2.4.1) (28 Nov) |
| **CrowdCell** | [PR #14](https://github.com/alesfer001/CrowdCell/pull/14): both pre-merge asks in [`69e2911`](https://github.com/alesfer001/CrowdCell/pull/14#issuecomment-7128556373); [PR #15](https://github.com/alesfer001/CrowdCell/pull/15) opened |
| **Upstream** | [ckb-js-vm#104](https://github.com/nervosnetwork/ckb-js-vm/pull/104) reworked as mohanson suggested, approved and merged ([`f315fd2`](https://github.com/nervosnetwork/ckb-js-vm/commit/f315fd21df293bed6fefa00ea2f3d8e54027052d), 27 Nov); [ckb-js-vm#105](https://github.com/nervosnetwork/ckb-js-vm/pull/105) opened (28 Nov, closes #102); [ckb-script-templates#45](https://github.com/nervosnetwork/ckb-script-templates/issues/45#issuecomment-7131062152) answered with `ckb-cycles bench` |
| **Community** | Kaylahray [found the Crowns game's hot function](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/45#issuecomment-7138152489) with ckb-cycle-tools; mainnet atlas re-run [on Nervos Talk](https://talk.nervos.org/t/11245/2) |
| **CI** | Green on every release commit: session-kit [run 45374137141](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/45374137141) (6 of 6); cycle-tools [run 45374151089](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/45374151089) and [run 45381688134](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/45381688134) (7 of 7 each), [run 45848436237](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/45848436237) and [run 46099399201](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/46099399201) (7 of 7); session-kit 2.4.0 release commit [run 46099395270](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/46099395270) and 2.4.1 release commit [run 46102733313](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/46102733313) (6 of 6 each) |

---

## Goal for this week

Follow up on what Week 8 opened: the two changes CrowdCell asked for before
merging PR #14; named frames for stripped deployed binaries, the step
Kaylahray's Crowns profile showed is needed; a hardening pass on
ckb-session-kit ahead of the CrowdCell follow-ups; CI green on ckb-js-vm#104.
Then answer the template maintainers with the cargo bench workflow quake had
suggested, and ask both mentors for a second review round.

## What I did

### ckb-session-kit 2.3.0 on npm: a hardening pass, lock unchanged (24 Nov)

An independent review of 2.2.0 found no path to lose funds, but it found ways a
third party could get in the way, and places where the library chose cells too
loosely. All fixed and released as
[ckb-session-kit 2.3.0](https://www.npmjs.com/package/ckb-session-kit/v/2.3.0),
tagged [v2.3.0](https://github.com/luongthanhtung03/ckb-session-kit/tree/v2.3.0)
on [`4314389`](https://github.com/luongthanhtung03/ckb-session-kit/commit/4314389):

- `spendInSession` takes the largest cells first and never leaves change
  smaller than a cell, so a small cell someone plants under the session lock no
  longer blocks payments
  ([`389e076`](https://github.com/luongthanhtung03/ckb-session-kit/commit/389e076)).
- The owner sweep proves ownership only with a plain cell under the exact owner
  lock ([`f28e565`](https://github.com/luongthanhtung03/ckb-session-kit/commit/f28e565)),
  and session fees come only from cells under the key's own lock
  ([`2ecd27e`](https://github.com/luongthanhtung03/ckb-session-kit/commit/2ecd27e)).
- `openSession` refuses a session that is already open or expired, and a
  session store will not replace a stored binding with a different one
  ([`121ddb2`](https://github.com/luongthanhtung03/ckb-session-kit/commit/121ddb2),
  [`a2f2fc4`](https://github.com/luongthanhtung03/ckb-session-kit/commit/a2f2fc4)).
- Refusals carry a reason code an app can branch on: `ScopeError.reason`
  ([`8f4ed41`](https://github.com/luongthanhtung03/ckb-session-kit/commit/8f4ed41)),
  `session-expired`, `wrong-signer`, `subscription-already-open`,
  `no-owner-cell`
  ([`77c0d18`](https://github.com/luongthanhtung03/ckb-session-kit/commit/77c0d18))
  and `not-indexed-yet` for `closeSession`'s close-again refusals (`4314389`).
- Smaller fixes: amount and token in one request are refused, recovery skips
  token-session args on legacy deployments, `fundInSession`'s check hook gets a
  copy, and a single cell holding exactly the amount needed is preferred.

The on-chain session lock did not change: `check:lock-hash` is byte-identical,
same code hash, no redeployment. The
[CHANGELOG](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/CHANGELOG.md)
has an "Upgrading from 2.2.0" section. 720 tests pass (local run); CI on the
release commit passed 6 of 6 jobs (Ubuntu on Node 20, 22 and 24, Windows on
Node 22, lock-hash, session-lock):
[run 45374137141](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/45374137141).

### ckb-cycle-tools 1.5.0: named frames for a stripped deployed binary (24 Nov)

A deployed CKB script is usually stripped, so its flamegraph shows addresses.
Kaylahray got function names in Week 8 by rebuilding with a linker map and
naming the frames by hand. 1.5.0 does that in the tool:

- `flame --map <code-hash>=<linker map>` names the frames of a stripped
  deployed binary from the linker map (GNU ld or lld / rust-lld) of a
  byte-identical build. The deployed binary is what runs; a copy with the map's
  functions as its symbol table is only read for where functions start
  (`--vm-symbols`, ckb-debugger 1.1.2 or later), so the cycles are the deployed
  binary's. A map from another build (`.text` or `_start` not matching) is
  refused ([`9c8d9cb`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/9c8d9cb),
  [`4d42608`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/4d42608)).
- A release build with only its DWARF stripped keeps a `.symtab`; frames are
  now named from it with no `--bin` or `--map`, for the group's script and each
  spawned one, where ckb-debugger alone writes `func_0x<address>`
  ([`8cb923e`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/8cb923e)).
- Two fixes to the 1.4.0 per-child code: a child replay that did not finish is
  reported as failed
  ([`3d1fad3`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/3d1fad3)),
  and `diff` no longer compares two different scripts at the same VM id
  ([`0982c98`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/0982c98)).

On the spawn fixture, the stripped binaries plus their rust-lld maps give the
same `.folded` files, byte for byte, as the unstripped builds, and a real
deployed GNU ld binary (the secp256k1-blake160 lock) is tested with a
GNU-format map. 466 tests pass, 29 skipped (local run).
[ckb-cycle-tools 1.5.0](https://www.npmjs.com/package/ckb-cycle-tools/v/1.5.0),
tag [v1.5.0](https://github.com/luongthanhtung03/ckb-cycle-tools/tree/v1.5.0);
CI 7 of 7 on the release commit
([run 45374151089](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/45374151089))
and on the README update
([`69d0c7d`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/69d0c7d),
[run 45374839763](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/45374839763)).

### ckb-cycle-tools 1.6.0: `ckb-cycles bench` for ckb-script-templates (24 Nov)

On #46 in October, quake suggested a cargo bench style workflow for contracts
built from ckb-script-templates. `ckb-cycles bench`
([`a07bcce`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/a07bcce))
runs inside such a project with no change to the template: it builds
(`make build`), runs the tests with the transaction dump directory set
(`cargo test -p tests`), writes cycles.json, and compares each test's cycles
with a saved baseline (`--save-baseline <name>`, `--baseline <name>`). The
`diff` gates apply, and `scripts/templates-e2e.sh` runs it on a freshly
generated template workspace in CI.

`report` also names functions from a linker map now: a `"map"` on a binary in
cycles.json, with the same checks as `flame --map`
([`6f4eb78`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/6f4eb78)).

[ckb-cycle-tools 1.6.0](https://www.npmjs.com/package/ckb-cycle-tools/v/1.6.0)
went to npm the same evening, tag
[v1.6.0](https://github.com/luongthanhtung03/ckb-cycle-tools/tree/v1.6.0) on
[`6991976`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/6991976);
489 tests pass, 27 skipped (local run); CI 7 of 7
([run 45381688134](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/45381688134)),
README and CHANGELOG date in
[`78d7b8b`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/78d7b8b)
([run 45390578260](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/45390578260)).

I offered it on
[ckb-script-templates#45](https://github.com/nervosnetwork/ckb-script-templates/issues/45#issuecomment-7131062152)
as an answer to where the transaction dump could live: `--save-baseline before`,
then `--baseline before` after a change.

### ckb-cycle-tools 1.6.1: `--help` on every command and a docs pass (26 Nov)

- `ckb-cycles <command> --help` (and `-h`) prints the usage and exits 0; before,
  every command but the transaction form failed with "Unknown option"
  ([`9263eb2`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/9263eb2)).
- The README, the Action's README and the ckb-testtool design note checked
  against 1.6.0's behaviour, examples re-run with ckb-debugger 1.1.2
  ([`174c530`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/174c530),
  [`327360b`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/327360b),
  [`a424e19`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/a424e19)).
- The note on a spawned script whose own replay ends non-zero while its group
  verified now says it is that script's own exit code, not a failure. It covers
  a ckb-script-ipc 1.1.1 server that returns when the pipe closes and exits
  with a code of its own, as the Crowns game does (exit 4), not only one left
  waiting (-1)
  ([`28c4d2d`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/28c4d2d)).

Release commit
[`8f52c7a`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/8f52c7a),
503 tests pass, 27 skipped (local run); CI 7 of 7
([run 45848436237](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/45848436237));
[ckb-cycle-tools 1.6.1](https://www.npmjs.com/package/ckb-cycle-tools/v/1.6.1)
on npm on 26 Nov, tag
[v1.6.1](https://github.com/luongthanhtung03/ckb-cycle-tools/tree/v1.6.1). The
same evening I
[pointed Kaylahray at it on #45](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/45#issuecomment-7196349071):
since 1.5.0 the linker map goes straight to `flame --map`, with no `--bin` built
by hand, and the exit-4 note on their game now reads as the game's own exit code.

The reworded note also changed a line the live-demo smoke test looks for, so
the scheduled smoke test on the release commit failed at its e2e step. The test
now matches the new wording
([`3a966e6`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/3a966e6),
pushed 28 Nov; CI 7 of 7,
[run 46099399201](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/46099399201)).
The demo's end-to-end test, run against the live site after the fix, passes 4 of 4, and the
scheduled smoke test on `3a966e6` passed on 28 Nov
([run 46154896267](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/46154896267)).

### Crowns names its game's costliest function (24 Nov)

I [replied on #45](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/45#issuecomment-7128594417)
with the per-VM profile command, `--bin <code-hash>=<elf>` for names and
`ckb-cycles diff` for before and after. The same day Kaylahray
[ran 1.4.0](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/45#issuecomment-7138152489)
on their latest race transaction: the total matches the node (65,322,821
cycles), the spawned game (vm 1) is 55.6M of it, and with names from a linker
map `Track::closest` is 33.1M, about 60%. That is their next optimisation, and
they plan to measure it with `ckb-cycles diff`.

### The CrowdCell pull requests (24 Nov)

**PR #14.** Both changes the maintainer asked for before merging are in
`69e2911`: a line in the open copy warning against private windows for a
pledge session, and `ckb-session-kit` pinned to exactly 2.2.0. The PR is now
2 commits, 5 files, +480 / -5, and approved.
[Reply](https://github.com/alesfer001/CrowdCell/pull/14#issuecomment-7128556373)
with the seven follow-ups listed, ready as a separate pull request after the
merge, on ckb-session-kit 2.3.0.

**PR #15.** When two pledges race for the campaign cell and the other one wins,
the node refuses ours with `PoolRejectedRBF` while the rival is still pending.
[PR #15](https://github.com/alesfer001/CrowdCell/pull/15) makes the retry wait
for the rival pledge to commit before rebuilding, instead of failing (1 commit,
3 files, +134 / -18, with a test). It is the race the 7 Nov testnet run hit
against CrowdCell's live deployment (Week 7), and it stands on CrowdCell's main
independently of #14.

On #6, alesfer001
[removed the stale code hashes](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/6#issuecomment-7168456031)
from the indexer and CLAUDE.md (CrowdCell#12), which now point only at the
deployment file I had checked my testnet pledges against. I
[thanked them and linked both PRs](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/6#issuecomment-7195268689)
on 26 Nov.

### ckb-js-vm#104 merged, and #105 for Windows (24 – 28 Nov)

The CI failure on #104 was unrelated to its change: `ubuntu-latest` is now
Ubuntu 26.04, where the build-tools action's purge of LLVM 14 exits 100 and
apt.llvm.org has no LLVM 19 suite. On 24 Nov I pinned the Linux jobs to
`ubuntu-24.04` (`e61cee8`, checked first in an ubuntu:24.04 container) and the
global pnpm to 10.4.1, the version `packageManager` names, since pnpm 11
refused esbuild's build script (`d91a92d`). All three workflows passed
([ckb-js-vm](https://github.com/nervosnetwork/ckb-js-vm/actions/runs/45388094389),
[ckb-js-std](https://github.com/nervosnetwork/ckb-js-vm/actions/runs/45388094350),
[Nix reproducible build](https://github.com/nervosnetwork/ckb-js-vm/actions/runs/45388094402);
[CI comment](https://github.com/nervosnetwork/ckb-js-vm/pull/104#issuecomment-7128571094)).

mohanson [replied](https://github.com/nervosnetwork/ckb-js-vm/pull/104#issuecomment-7150860339)
that Ubuntu 26.04 can stay, installing `llvm-19 clang-19 lld-19` with apt. On
26 Nov I did that in `cc6ed18`: the pin is gone, both jobs are back on
`ubuntu-latest`, and the action installs the three packages from the 26.04
archive (3 files, +4 / -7). Before pushing I ran the ci.yml and node.yml steps
in an ubuntu:26.04 container. PR CI on `cc6ed18` passed all three workflows
again ([ckb-js-vm](https://github.com/nervosnetwork/ckb-js-vm/actions/runs/45841676248),
[ckb-js-std](https://github.com/nervosnetwork/ckb-js-vm/actions/runs/45841676421),
[Nix reproducible build](https://github.com/nervosnetwork/ckb-js-vm/actions/runs/45841676646);
[reply](https://github.com/nervosnetwork/ckb-js-vm/pull/104#issuecomment-7195248478)).

On 27 Nov mohanson
[approved #104](https://github.com/nervosnetwork/ckb-js-vm/pull/104#pullrequestreview-6082660241)
and merged it into ckb-js-vm main as
[`f315fd2`](https://github.com/nervosnetwork/ckb-js-vm/commit/f315fd21df293bed6fefa00ea2f3d8e54027052d):
`import "ckb-testtool"` now works in plain Node, and the LLVM 19 install keeps
the CI on Ubuntu 26.04 (2 files, +3 / -9). That closes ckb-js-vm#103, filed on
17 Nov.

With #104 in, I opened
[ckb-js-vm#105](https://github.com/nervosnetwork/ckb-js-vm/pull/105) on 28 Nov
for the other issue I filed, #102. On Windows ckb-debugger is often installed as
a `.cmd` shim, which `spawnSync` cannot run without a shell, so ckb-testtool
reported "ckb-debugger not found" or crashed on an EINVAL spawn error. The
`Verifier` now reads the debugger path from `CKB_DEBUGGER_PATH`, and a spawn
failure says what went wrong and how to fix it (1 commit, 3 files, +111 / -7, on
main after #104). Checked on Windows (again after the rebase onto #104) and, before the
rebase, in an ubuntu:26.04 container; PR CI: ckb-js-vm and Nix reproducible build passed
([run 46099741529](https://github.com/nervosnetwork/ckb-js-vm/actions/runs/46099741529),
[run 46099741250](https://github.com/nervosnetwork/ckb-js-vm/actions/runs/46099741250)),
and ckb-js-std
([run 46099741416](https://github.com/nervosnetwork/ckb-js-vm/actions/runs/46099741416)) all passed.

### The mainnet cycle atlas, re-run with 1.6.0 (24 – 26 Nov)

Same method as on 7 Nov, with ckb-cycle-tools 1.6.0 and ckb-debugger 1.1.2:
every 12th block from 21,080,688 to 21,098,256 (about 50 hours), each
transaction replayed per script group and checked against the node. 1,002 of
1,002 transactions match, none excluded. Per transaction: median 1,727,096
cycles, p90 2,816,911, max 23,182,906. The 293 transactions in both runs give
identical group cycles and names under 1.3.0 with debugger 1.1.1 and under
1.6.0 with 1.1.2. Pushed as
[`065cfbc`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/065cfbc)
([report](https://github.com/luongthanhtung03/ckb-cycle-tools/blob/main/atlas/2026-11-24/report.md),
[CI](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/45841686746))
and posted as a
[follow-up on Nervos Talk](https://talk.nervos.org/t/11245/2), with what
changed since 7 Nov.

### ckb-session-kit: an integration walkthrough (26 Nov)

[docs/integration-walkthrough.md](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/docs/integration-walkthrough.md)
shows how to add an opt-in session to an existing CCC dApp, step by step, with
CrowdCell's pledge flow as the example: sizing the session, opening it with one
wallet signature, deciding per payment whether the session pays, races and the
app's own retry loop, branching on reason codes, closing and recovering funds
without the key, what the user must be told, and a checklist
([`fdc28b1`](https://github.com/luongthanhtung03/ckb-session-kit/commit/fdc28b1)).
A second agent reviewed it independently; all 16 findings are fixed in
[`5ab61d8`](https://github.com/luongthanhtung03/ckb-session-kit/commit/5ab61d8),
with the code snippets typechecked
([CI green](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/45841713557)).

### ckb-session-kit 2.4.0: recovery that never loses a sent sweep (26 – 28 Nov)

`recoverSessions` lets an owner take back what is left in their sessions without
the session key. When the combined sweep was refused, it swept the sessions one
at a time, and a fault on a later session (for example `no-owner-cell`) was
thrown after earlier sweeps had already been sent: the caller lost those
transaction hashes and believed nothing had happened. A sweep whose outcome was
unknown (`SendOutcomeUnknownError`: the send failed and its status could not be
looked up) was only counted, and its hash was lost too.

- `recoverSessions` now returns a `RecoverResult`: the sweeps it sent in
  `txHashes`, a fault after a sweep was sent in `error` instead of a throw, the
  sessions it could not sweep in `failed`, and unknown-outcome sweeps in
  `unknown` with the hash to look for, never retried
  ([`d817a9e`](https://github.com/luongthanhtung03/ckb-session-kit/commit/d817a9e),
  [`daeb219`](https://github.com/luongthanhtung03/ckb-session-kit/commit/daeb219)).
  With nothing sent it throws as before; every 2.3.0 export keeps its signature.
- A docs pass: three stale doc comments corrected, reason codes added where
  API.md left them out, the examples keep a key that may hold funds after an
  unknown send, and the README brought up to 2.3.0
  ([`780ced2`](https://github.com/luongthanhtung03/ckb-session-kit/commit/780ced2),
  [`0d5904c`](https://github.com/luongthanhtung03/ckb-session-kit/commit/0d5904c),
  [`423ae00`](https://github.com/luongthanhtung03/ckb-session-kit/commit/423ae00),
  [`f127237`](https://github.com/luongthanhtung03/ckb-session-kit/commit/f127237)).
- Unit tests no longer reach the network: two tests were calling testnet on
  every run; they are fixed, and a setup file now fails any unit test that tries
  to reach another host
  ([`0f4635b`](https://github.com/luongthanhtung03/ckb-session-kit/commit/0f4635b)).

The docs pass and the merged release branch were each reviewed by a separate
agent, and the findings applied. The session lock is unchanged (no change under the lock's code,
`check:lock-hash` byte-identical). Release commit
[`5d80b66`](https://github.com/luongthanhtung03/ckb-session-kit/commit/5d80b66)
went to main on 28 Nov with the walkthrough, the
[CHANGELOG](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/CHANGELOG.md)
has an "Upgrading from 2.3.0" note; 565 tests pass, 165 skipped (local run); CI
6 of 6
([run 46099395270](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/46099395270)).
[ckb-session-kit 2.4.0](https://www.npmjs.com/package/ckb-session-kit/v/2.4.0)
on npm (28 Nov, tag [v2.4.0](https://github.com/luongthanhtung03/ckb-session-kit/releases/tag/v2.4.0) on `cc6a261`).

### ckb-session-kit 2.4.1: one recovery call sweeps every session (28 Nov)

When the combined sweep is refused, `recoverSessions` sweeps the sessions one at
a time. Each of those sweeps used to search for the owner's plain cell again,
but the previous sweep's change is not indexed until it commits. Where CCC's
client cache did not know that change (a sweep whose reply was lost, a cleared
cache, a client without one), the search returned the cell the previous sweep
had just spent, and recovery got through about one session per call.

2.4.1 chains the sweeps: each one spends the still-pending change of the sweep
before it, so one call recovers every session it can
([`c6a6baf`](https://github.com/luongthanhtung03/ckb-session-kit/commit/c6a6baf)).
A refused or unknown sweep leaves the chain where it was; if the node reports
the chained change as spent, that session searches once for another plain cell,
and no search takes an input of a sweep already sent in the same call
([`fab24a8`](https://github.com/luongthanhtung03/ckb-session-kit/commit/fab24a8),
[`714a738`](https://github.com/luongthanhtung03/ckb-session-kit/commit/714a738)).
The chained cell is passed in with its output and data, so CCC does not look it
up over RPC.

Two independent reviews by separate agents read the change against CCC's
source; every medium finding and most low ones were fixed (the rest
were noted as no change needed), with docs in
[`c268fc4`](https://github.com/luongthanhtung03/ckb-session-kit/commit/c268fc4),
[`795d918`](https://github.com/luongthanhtung03/ckb-session-kit/commit/795d918)
and [`658846d`](https://github.com/luongthanhtung03/ckb-session-kit/commit/658846d).
The session lock is byte-identical and no export changes its signature.
743 tests pass (local run); CI 6 of 6 on the release commit
[`9894bf0`](https://github.com/luongthanhtung03/ckb-session-kit/commit/9894bf0)
([run 46102733313](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/46102733313)).
[ckb-session-kit 2.4.1](https://www.npmjs.com/package/ckb-session-kit/v/2.4.1)
on npm (28 Nov, tag [v2.4.1](https://github.com/luongthanhtung03/ckb-session-kit/releases/tag/v2.4.1) on `9894bf0`),
with a 2.4.1 entry in the
[CHANGELOG](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/CHANGELOG.md).

### Second review rounds (24 Nov)

- **#47 (ckb-session-kit), gpBlockchain:**
  [what changed in 2.3.0](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/47#issuecomment-7129766731),
  the lock unchanged, and a request to look at the sweep and fee cell selection
  and the open-once rule.
- **#46 (ckb-cycle-tools), quake:**
  [the four releases since 7 Nov](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/46#issuecomment-7131045839)
  (1.3.0 to 1.6.0, including the cargo bench workflow) and a request for a
  second round.

### Demos, Week 8 report and plan

Both demos moved to Next.js 16.4.6 for two advisories
([cycle-tools `c26c558`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/c26c558),
[session-kit `c82f32e`](https://github.com/luongthanhtung03/ckb-session-kit/commit/c82f32ede273f4ec8e10be9f093a4dac1123377a),
[CI](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/45318150009));
the daily smoke tests against both live demos passed after the push
([cycle-tools](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/45650437360),
[session-kit](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/45650461949)).
The [Week 8 report](week-08-report.md)
and the plan updates
([`ce1bb02`](https://github.com/luongthanhtung03/CKB_Luong_Thanh_Tung/commit/ce1bb02),
[`983dc4b`](https://github.com/luongthanhtung03/CKB_Luong_Thanh_Tung/commit/983dc4b),
[CI](https://github.com/luongthanhtung03/CKB_Luong_Thanh_Tung/actions/runs/45841695951))
were pushed.

## Commands and output

```bash
# Crowns race 0xcef2e225...d515 (Kaylahray, ckb-cycle-tools 1.4.0, 24 Nov)
measured total = node         65,322,821
  vm 1, the game              55.6M
    Track::closest            33.1M   (~60%, names from a linker map)

# mainnet atlas re-run, 1.6.0 + ckb-debugger 1.1.2 (24 Nov)
random sample: 1,002 of 1,002 match the node, 0 excluded
per tx: median 1,727,096   p90 2,816,911   max 23,182,906
293 txs in both runs: identical group cycles and names (1.3.0/1.1.1 vs 1.6.0/1.1.2)

# ckb-cycles bench in a ckb-script-templates project
ckb-cycles bench --save-baseline before     # on the code you start from
# ...change a contract...
ckb-cycles bench --baseline before          # this run against it; saves nothing
```

## Evidence

| Item | Result | Link |
|---|---|---|
| ckb-session-kit 2.3.0 | On npm, tagged; lock unchanged | [npm](https://www.npmjs.com/package/ckb-session-kit/v/2.3.0) · [tag v2.3.0](https://github.com/luongthanhtung03/ckb-session-kit/tree/v2.3.0) · [CHANGELOG](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/CHANGELOG.md) · [run 45374137141](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/45374137141) |
| ckb-cycle-tools 1.5.0 | On npm, tagged; CI 7 of 7 | [npm](https://www.npmjs.com/package/ckb-cycle-tools/v/1.5.0) · [tag v1.5.0](https://github.com/luongthanhtung03/ckb-cycle-tools/tree/v1.5.0) · [run 45374151089](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/45374151089) |
| ckb-cycle-tools 1.6.0 | On npm, tagged; CI 7 of 7 | [npm](https://www.npmjs.com/package/ckb-cycle-tools/v/1.6.0) · [tag v1.6.0](https://github.com/luongthanhtung03/ckb-cycle-tools/tree/v1.6.0) · [`6991976`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/6991976) · [run 45381688134](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/45381688134) |
| ckb-cycle-tools 1.6.1 | On npm 26 Nov, tagged; CI 7 of 7 | [npm](https://www.npmjs.com/package/ckb-cycle-tools/v/1.6.1) · [tag v1.6.1](https://github.com/luongthanhtung03/ckb-cycle-tools/tree/v1.6.1) · [`8f52c7a`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/8f52c7a) · [run 45848436237](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/45848436237) · [#45 reply](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/45#issuecomment-7196349071) |
| Demo e2e fix | Pushed 28 Nov, CI 7 of 7 | [`3a966e6`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/3a966e6) · [run 46099399201](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/46099399201) |
| ckb-session-kit 2.4.0 | Release commit on main, CI 6 of 6; lock unchanged | [`5d80b66`](https://github.com/luongthanhtung03/ckb-session-kit/commit/5d80b66) · [run 46099395270](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/46099395270) · [CHANGELOG](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/CHANGELOG.md) · [npm](https://www.npmjs.com/package/ckb-session-kit/v/2.4.0), tag v2.4.0 |
| ckb-session-kit 2.4.1 | On npm 28 Nov, tagged; CI 6 of 6; lock unchanged | [npm](https://www.npmjs.com/package/ckb-session-kit/v/2.4.1) · [tag v2.4.1](https://github.com/luongthanhtung03/ckb-session-kit/tree/v2.4.1) · [`9894bf0`](https://github.com/luongthanhtung03/ckb-session-kit/commit/9894bf0) · [run 46102733313](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/46102733313) · [CHANGELOG](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/CHANGELOG.md) |
| Outside use | Crowns: `Track::closest` 33.1M of the game's 55.6M | [#45](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/45#issuecomment-7138152489) |
| CrowdCell PR #14 | Pre-merge asks done, approved | [PR](https://github.com/alesfer001/CrowdCell/pull/14) · [reply](https://github.com/alesfer001/CrowdCell/pull/14#issuecomment-7128556373) |
| CrowdCell PR #15 | Opened | [PR](https://github.com/alesfer001/CrowdCell/pull/15) |
| ckb-js-vm#104 | Green on `cc6ed18` (LLVM 19 from the 26.04 archive); approved and merged 27 Nov | [PR](https://github.com/nervosnetwork/ckb-js-vm/pull/104) · [runs on cc6ed18](https://github.com/nervosnetwork/ckb-js-vm/actions/runs/45841676248) · [approval](https://github.com/nervosnetwork/ckb-js-vm/pull/104#pullrequestreview-6082660241) · [`f315fd2`](https://github.com/nervosnetwork/ckb-js-vm/commit/f315fd21df293bed6fefa00ea2f3d8e54027052d) |
| ckb-js-vm#105 | Opened 28 Nov, closes #102 | [PR](https://github.com/nervosnetwork/ckb-js-vm/pull/105) · [run 46099741529](https://github.com/nervosnetwork/ckb-js-vm/actions/runs/46099741529) · [run 46099741250](https://github.com/nervosnetwork/ckb-js-vm/actions/runs/46099741250) |
| Mainnet atlas re-run | 1,002 of 1,002 match the node | [`065cfbc`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/065cfbc) · [report](https://github.com/luongthanhtung03/ckb-cycle-tools/blob/main/atlas/2026-11-24/report.md) · [run 45841686746](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/45841686746) · [t/11245/2](https://talk.nervos.org/t/11245/2) |
| Integration walkthrough | Reviewed, 16 findings fixed, CI green | [doc](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/docs/integration-walkthrough.md) · [`5ab61d8`](https://github.com/luongthanhtung03/ckb-session-kit/commit/5ab61d8) · [run 45841713557](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/45841713557) |
| Review rounds | Asked on #46 and #47 | [#46](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/46#issuecomment-7131045839) · [#47](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/47#issuecomment-7129766731) |
| Upstream and tracker comments | ckb-script-templates#45, #45, #6 | [templates#45](https://github.com/nervosnetwork/ckb-script-templates/issues/45#issuecomment-7131062152) · [#45](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/45#issuecomment-7128594417) · [#6](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/6#issuecomment-7195268689) |
| Demos on Next.js 16.4.6 | CI and daily smoke tests green | [`c26c558`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/c26c558) · [`c82f32e`](https://github.com/luongthanhtung03/ckb-session-kit/commit/c82f32ede273f4ec8e10be9f093a4dac1123377a) · [smoke](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/45650437360) · [smoke](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/45650461949) |
| Week 8 report and plan | Pushed, CI green | [report](week-08-report.md) · [`983dc4b`](https://github.com/luongthanhtung03/CKB_Luong_Thanh_Tung/commit/983dc4b) · [run 45841695951](https://github.com/luongthanhtung03/CKB_Luong_Thanh_Tung/actions/runs/45841695951) |

## What went wrong, and how I fixed it

**Review found two bugs in 1.4.0's per-child code.** A child replay that did not
finish was taken for a server exit, and `diff` could compare two different
scripts at the same VM id. Both fixed (`3d1fad3`, `0982c98`) and shipped in 1.5.0.

**Planted cells and loose cell choice in the session kit.** The 2.2.0 review
found that a small planted cell could leave an unspendable change sliver, the
sweep could pick a cell not under the owner lock, and a store could overwrite a
binding. None of these could lose funds; all are fixed in 2.3.0 with the lock
unchanged.

**`flame --map` refused every GNU ld layout at first.** The review of the branch
caught that, and a regular expression that slowed down super-linearly on large
maps. Both were fixed before 1.5.0, and a real GNU ld binary is now in the tests.

**Ubuntu 26.04 under ckb-js-vm's CI.** `ubuntu-latest` moved, the LLVM setup
broke, and pnpm 11 stopped the create-app step. The pin made CI green on
24 Nov; mohanson's simpler route, LLVM 19 from the Ubuntu archive, replaced it on
26 Nov, and CI stayed green.

**A walkthrough snippet that skipped a rule.** The review of the integration
walkthrough found that its balance check ignored the change rule (no change, or
change of at least 121 CKB) plus 15 smaller points. All were fixed before it went
to main.

**A demo smoke test that went stale.** The 1.6.1 rewording of the spawned-script
exit note changed text the live-demo e2e test matched, so the scheduled smoke
test failed on the release commit (26 and 27 Nov). The test was updated in
`3a966e6` and pushed on 28 Nov.

**Recovery that could hide sent sweeps.** The review of the docs pass showed that
`recoverSessions` could throw after some sweeps were already sent. 2.4.0
returns them, and the unknown-outcome ones, instead.

**Recovery that swept one session per call.** Without a client cache that knew
the previous sweep's pending change, each one-session sweep found the cell that
sweep had just spent, so `recoverSessions` recovered about one session per
call. 2.4.1 chains each sweep off the previous one's change, and the two
reviews' medium findings were fixed before it went to npm.

**A wrong date.** The 1.6.0 CHANGELOG heading said 25 Nov; corrected to 24 Nov
in `78d7b8b`.

## What I learned

Answering a mentor's suggestion with a command they can run lands better than
a description: quake's cargo bench idea from October is now `ckb-cycles bench`,
and the same command answers the template maintainers' question on
ckb-script-templates#45. Kaylahray again took the profiler further than I had,
and their linker-map step became `--map` in the tool.

When a maintainer suggests a simpler fix than mine, taking it is quicker than
defending the first one: the LLVM 19 change for #104 is smaller than the pin it
replaced, kept the project on the runner it wanted, and was merged the next day.

## Hours

| Sun 22 | Mon 23 | Tue 24 | Wed 25 | Thu 26 | Fri 27 | Sat 28 |
|---|---|---|---|---|---|---|
| 1 | 2 | 2 | 0 | 3 | 2 | 1 |

Total 11 hours.

## Next week

- Cycle tools to Spark (Week 10, as agreed): the application on Nervos Talk
  with a short recording.
- CrowdCell: the seven follow-ups as their own pull request once #14 is merged,
  on ckb-session-kit 2.3.0.
- Answer the second review rounds on #46 and #47, and the template maintainers
  on ckb-script-templates#45, as replies come in.
- ckb-session-kit: short demo recordings on 2.4.1.
- ckb-js-vm#105: follow the maintainers' review.
