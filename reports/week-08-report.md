# CKBuilder Weekly Report — Week 8

**Participant:** Luong Thanh Tung ([@luongthanhtung03](https://github.com/luongthanhtung03))
**Track:** Builders'
**Week:** 8 — 16 – 21 Nov 2026
**Publication date:** 2026-11-24

> **Tooling.** Built with Claude Code as a pair programmer; every commit is
> co-authored. This report was drafted by Claude Code from my fact sheet and
> reviewed and edited by me.

---

## This week in one table

| | |
|---|---|
| **Focus** | ckb-cycle-tools 1.4.0: a profile for each script a spawning script starts, built on the ckb-debugger 1.1.2 fix I had reported; the CrowdCell pull request opened and approved after the maintainer's own JoyID test on testnet; upstream issues and pull requests filed, two of them merged |
| **Dates** | 17 Nov: ckb-debugger 1.1.2 checked across 16 builds and pinned; CrowdCell PR, upstream issues, tracker replies and the mainnet atlas post · 18 Nov: per-child profiles and the demo; PRs to offckb, ckb-standalone-debugger and ckb-js-vm · 19 Nov: 1.4.0 on npm; offckb#559 and debugger#212 merged; CrowdCell PR approved |
| **npm** | [ckb-cycle-tools 1.4.0](https://www.npmjs.com/package/ckb-cycle-tools) (19 Nov), tag [v1.4.0](https://github.com/luongthanhtung03/ckb-cycle-tools/tree/v1.4.0) |
| **CrowdCell** | [PR #14](https://github.com/alesfer001/CrowdCell/pull/14) [approved](https://github.com/alesfer001/CrowdCell/pull/14#pullrequestreview-5978466616) by the maintainer: "Works nicely" |
| **Upstream** | [offckb#559](https://github.com/ckb-devrel/offckb/pull/559) and [ckb-standalone-debugger#212](https://github.com/nervosnetwork/ckb-standalone-debugger/pull/212) merged; 4 of the 7 issues I filed closed as completed by 19 Nov |
| **Community** | Kaylahray [profiled the Crowns game as its own VM](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/45#issuecomment-6986176870) and drew its flame graph with ckb-cycle-tools; mainnet atlas on [Nervos Talk](https://talk.nervos.org/t/11245) |
| **CI** | Green on the release commits: [run 44430579547](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/44430579547) and [run 44436444088](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/44436444088), 7 of 7 jobs each |

---

## Goal for this week

Rebase the CrowdCell patch on CrowdCell's current main and open the pull
request; file the upstream issues and the ckb-script-templates question that
were ready, and post the mainnet cycle atlas on Nervos Talk. When ckb-debugger
1.1.2 came out on 16 Nov with the `--vm-id` fix, profiling spawned scripts
became possible, so I built that too.

## What I did

### ckb-debugger 1.1.2 checked and pinned (17 Nov)

ckb-debugger 1.1.2 (released 16 Nov) fixes the `--vm-id` replay bug I reported
on [CKBuilder-projects#45](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/45#issuecomment-6661265151)
on 5 Nov: the replayed `inherited_fds` did not write the count back. On my spawn
fixture, `--mode full --vm-id 1` exited with 3 at 7,772 cycles on 1.1.1; on 1.1.2
it exits with 0, at 638,327 cycles (heavy) and 21,815 (light).

I added 1.1.2 to the cross-version check (linux, win32 and wasm builds, sha256
checked against the release's sha256 files and GitHub's asset digests) and ran
it over all 16 debugger builds, 0.121.0 to 1.1.2: 35 scenarios, 525 runs,
1,350 script groups, 525 identical, 0 different, 0 could not run. I ran it once
with 1.1.1 as the reference and once with 1.1.2; both were clean
([compat/RESULTS.md](https://github.com/luongthanhtung03/ckb-cycle-tools/blob/main/compat/RESULTS.md)).

Then I moved the pins to 1.1.2: CI (testnet-profile, bench, templates-e2e), the
Action's default and the compat reference
([commit `158e139`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/158e1390ae0e186fcae3fb1844651eeb73fcf426),
[CI green](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/44097670372)).
Per-group totals and flamegraph folded stacks are byte-identical on 14 runs.

### A profile for each spawned script (18 Nov)

On #45, Kaylahray ran ckb-cycle-tools on a real Crowns race finish: the groups
add up to exactly the node's 125,466,425 cycles, but `ckb-cycles flame` showed
only the match script's own ~8.0M, and Kaylahray asked whether it would follow
the child with `--vm-id` now that 1.1.2 supports it.

It does now. `flame`, `report` and `diff` replay each spawned script with
`--vm-id` on ckb-debugger 1.1.2 or later and give it its own profile and
flamegraph; the report JSON gets a `children` field, additive, so the report
stays version 1
([commit `69a63cc`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/69a63cc),
docs in `c30999b`). A spawned script that ends non-zero after its group has
verified, such as a ckb-script-ipc server waiting for another call, gets a note
explaining it instead of an error (`f1b8a21`).

The web demo shows each spawned script under its group and now runs the
official ckb-debugger 1.1.2 wasm, downloaded and sha256-checked at build time
([`873354a`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/873354a),
[`d16184c`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/d16184c)).
A second agent reviewed the demo change independently; its 5 findings are fixed
in [`e7a5a8d`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/e7a5a8d0e35ac5ce6cb056890cd6e95da4073572)
([CI green, 7 of 7 jobs](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/44309500632)).

On the [Crowns race transaction](https://testnet.explorer.nervos.org/transaction/0x2502c0b4ed1205cf33c80294c5bfcf60da80063af4e0cbf0665bce8971997c4d)
Kaylahray linked, the [live demo](https://ckb-cycle-tools.vercel.app/?tx=0x2502c0b4ed1205cf33c80294c5bfcf60da80063af4e0cbf0665bce8971997c4d)
splits the group of 123,718,667 cycles into the spawning script's own 7,993,759
and the spawned game (vm 1) at 115,556,444; the measured total equals the node's
125,466,425. I [replied on #45](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/45#issuecomment-6979386072)
with that split and the link, and suggested passing the unstripped builds with
`--bin <code-hash>=<elf>` to get function names.

The same night Kaylahray
[used it](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/45#issuecomment-6986176870):
they rebuilt the game with a linker map (the rebuild matches the on-chain binary
byte for byte), named the frames from the map, and posted the flame graph of the
game process (vm 1) drawn with the ckb-cycle-tools renderer. Their breakdown of
the game's 56.5M cycles: about 56% in `Track::closest`, about 31% in the wall
check that calls it, about 1M for IPC and JSON reading, so `Track::closest` is
where they would cut cycles. (Kaylahray had just
[bumped ckb-script-ipc to 1.1.1](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/45#issuecomment-6985473449)
after XuJiandong's suggestion; the game now ends cleanly and costs about 56.5M,
down from about 78.1M.)

### ckb-cycle-tools 1.4.0 on npm (19 Nov)

[ckb-cycle-tools 1.4.0](https://www.npmjs.com/package/ckb-cycle-tools) went to
npm on 19 Nov, tagged
[v1.4.0](https://github.com/luongthanhtung03/ckb-cycle-tools/tree/v1.4.0) on
[`3e2ca85`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/3e2ca858385b41c7ebf7e77114cf728ee75f891a),
with the README updated in
[`3667b9d`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/3667b9d6bf29574d547613010d6c1e3d0ccc7fb8).
It ships the per-child profiles in the CLI, the web page split by spawned
script, ckb-debugger 1.1.2 as the Action default and CI and compat reference,
and reads the U+037E that debugger#212 puts in frame names back as `;`
([`3fbf528`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/3fbf528); see below)
([CHANGELOG](https://github.com/luongthanhtung03/ckb-cycle-tools/blob/v1.4.0/CHANGELOG.md)).

Before the release: vitest 425 passed / 27 skipped, typecheck and `pack:check`
(local run); the published tarball's shasum equals the local dry run's. CI on
both release commits passed 7 of 7 jobs (Ubuntu on Node 20, 22 and 24, Windows
on Node 22, testnet-profile, bench-session-lock, templates-e2e):
[run 44430579547](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/44430579547),
[run 44436444088](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/44436444088).
The scheduled demo smoke test against the live demo passed on 19, 20 and 21 Nov.

### The CrowdCell pull request, opened and approved (17 – 19 Nov)

I rebased the patch on CrowdCell's main `78f8ec6`, which had merged the
pledge-deadline fix and moved to connector-react 2.2.2 / `@ckb-ccc/core` 1.23.
So there is now one copy of CCC and the type bridge from Week 7 is gone.
`npm ci`, `tsc --noEmit` and `npm run build` pass (local run). Before opening
it I checked on RPC that `deployment/deployed-contracts-testnet.json`, the
deployment the live site runs, is identical to what the 7 Nov testnet runs used
([rebuilt race pledge](https://testnet.explorer.nervos.org/transaction/0x4659b9b2bde18f2038b2b9b4930402f283c1cff3db55ef730b6a2f64b317ca28)).

[PR #14](https://github.com/alesfer001/CrowdCell/pull/14), "Opt-in pledge
session: resend a pledge that lost the race without a second wallet prompt
(testnet)", went up on 17 Nov: 1 commit, 5 files, +478 / -5. It also has a short
note on how Dang Ty's CellGuard pilot (t/11161) could hook in at the same place.
I posted the link on [#6](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/6#issuecomment-6950576478).

On 19 Nov the maintainer, alesfer001,
[approved it](https://github.com/alesfer001/CrowdCell/pull/14#pullrequestreview-5978466616)
after testing it on testnet in the browser with JoyID: opened a session (100 CKB
cap, 2 pledges), pledged 100 CKB with no wallet prompt, saw a 150 CKB pledge get
the notice and fall back to the wallet, and closed the session, with the sweep
and key cell coming back. After the deadline the bot finalized the campaign as
failed and refunded both pledges, and both receipts, the session one included,
were reclaimed. The verdict: "Works nicely". The review asks for two small
changes before merge (a line in the open copy about not clearing site data or
using a private window, and pinning `ckb-session-kit` to exactly 2.2.0) and
lists seven non-blocking follow-ups.

### Upstream issues and pull requests (17 – 19 Nov)

On 17 Nov I filed seven issues found while building; by 19 Nov maintainers had
closed four of them as completed, two through pull requests of mine.

| Issue | What happened |
|---|---|
| [offckb#555](https://github.com/ckb-devrel/offckb/issues/555) Windows: the ckb-debugger shim is a `.cmd` that ckb-testtool cannot spawn | RetricSu welcomed a PR; closed by my [offckb#559](https://github.com/ckb-devrel/offckb/pull/559) |
| [offckb#556](https://github.com/ckb-devrel/offckb/issues/556) raw MODULE_NOT_FOUND object on first run on Windows | Closed as completed by RetricSu, 18 Nov |
| [offckb#557](https://github.com/ckb-devrel/offckb/issues/557) point the reserved `offckb` npm name to `@offckb/cli` | RetricSu: ["a good idea"](https://github.com/ckb-devrel/offckb/issues/557#issuecomment-6975363648); closed with a [placeholder commit](https://github.com/RetricSu/offckb-placeholder/commit/722b9caced85e8e9da982e8481fa38bc4c988920) |
| [ckb-standalone-debugger#211](https://github.com/nervosnetwork/ckb-standalone-debugger/issues/211) flamegraph frames joined with `; ` collide with Rust type names | mohanson [proposed the fix](https://github.com/nervosnetwork/ckb-standalone-debugger/issues/211#issuecomment-6966958123); closed by my [#212](https://github.com/nervosnetwork/ckb-standalone-debugger/pull/212) |
| [ckb-js-vm#103](https://github.com/nervosnetwork/ckb-js-vm/issues/103) ckb-testtool's ESM build fails in plain Node | mohanson [agreed and asked for a PR](https://github.com/nervosnetwork/ckb-js-vm/issues/103#issuecomment-6967552975); my [#104](https://github.com/nervosnetwork/ckb-js-vm/pull/104) is open |
| [ckb-js-vm#102](https://github.com/nervosnetwork/ckb-js-vm/issues/102) ckb-testtool: debugger path from an env var, say why a spawn failed on Windows | Filed |
| [ckb-script-templates#45](https://github.com/nervosnetwork/ckb-script-templates/issues/45) per-test cycle reports | Filed |

On #555 RetricSu asked whether tools like ckb-debugger should move into the
extension module being built for offckb v5. I
[answered](https://github.com/ckb-devrel/offckb/issues/555#issuecomment-6978178698)
that this is fine as long as other tools can run the binary directly, since
ckb-testtool and ckb-cycle-tools spawn it many times per run: a path that
survives upgrades or an env var, an easy pin upgrade (`--vm-id` needs 1.1.2 or
later), and a real `.exe` on PATH on Windows. RetricSu
[will give it some thought](https://github.com/ckb-devrel/offckb/issues/555#issuecomment-6981360321).

The three pull requests went up on 18 Nov:

- **[offckb#559](https://github.com/ckb-devrel/offckb/pull/559)** puts a real
  `ckb-debugger.exe` on PATH on Windows (3 commits, 3 files, +306 / -15). It went
  through two review rounds the same day: CodeRabbit's 3 inline comments
  (`b2bec28`), then RetricSu's
  [request](https://github.com/ckb-devrel/offckb/pull/559#discussion_r4615605677)
  to keep cleanup failures out of the optional PATH step (`325e97b`). RetricSu
  [approved](https://github.com/ckb-devrel/offckb/pull/559#pullrequestreview-5959259441)
  and merged it into develop on 19 Nov
  ([`edc9948`](https://github.com/ckb-devrel/offckb/commit/edc9948508d90381c419f2080e42d05b4ad3140b)).
- **[ckb-standalone-debugger#212](https://github.com/nervosnetwork/ckb-standalone-debugger/pull/212)**
  replaces `;` inside flamegraph frame names with U+037E in ckb-vm-pprof and
  ckb-debugger, as mohanson proposed (1 commit, 2 files, +70 / -2; tested
  locally on Windows and in Docker on Linux). mohanson
  [approved it ("LGTM")](https://github.com/nervosnetwork/ckb-standalone-debugger/pull/212#pullrequestreview-5968484806)
  and merged it into develop on 19 Nov (`72df4bb`).
- **[ckb-js-vm#104](https://github.com/nervosnetwork/ckb-js-vm/pull/104)**
  resolves ckb-testtool's ESM imports to its CommonJS build (1 file, -3 lines).

### The mainnet cycle atlas on Nervos Talk (17 Nov)

[What recent mainnet transactions cost in cycles, script by script](https://talk.nervos.org/t/11245),
in the Infrastructure category, gives the 7 Nov atlas numbers (1,002 of 1,002
random mainnet transactions match the node), with the cross-version paragraph
updated to 16 builds, 0.121.0 to 1.1.2. It had 34 views and 2 likes on 24 Nov.

### Tracker replies (17 Nov)

- **#51 Owl Pilot:** a
  [since-based path](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/51#issuecomment-6950564627)
  that lets anyone revoke a session after its deadline, for Birdmannn's
  revocation idea. Birdmannn
  [thanked me](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/51#issuecomment-7003315691)
  on 19 Nov.
- **#6 CrowdCell:** the evidence checked against the live deployment file, and
  the PR link (above).
- **#45 Crowns:** the `--vm-id 1` exit 3 Kaylahray hit was the
  [replay bug fixed in 1.1.2](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/45#issuecomment-6950586192).

### Week 7 report and plan (17 Nov)

The Week 7 report
([`b8c0c02`](https://github.com/luongthanhtung03/CKB_Luong_Thanh_Tung/commit/b8c0c02),
[CI](https://github.com/luongthanhtung03/CKB_Luong_Thanh_Tung/actions/runs/44102643424))
and the plan update
([`24acd3a`](https://github.com/luongthanhtung03/CKB_Luong_Thanh_Tung/commit/24acd3a),
[CI](https://github.com/luongthanhtung03/CKB_Luong_Thanh_Tung/actions/runs/44106724097))
were pushed with CI green.

## Commands and output

```bash
# ckb-debugger --vm-id replay on the spawn fixture, --mode full --vm-id 1
1.1.1: exit 3 at 7,772 cycles
1.1.2: exit 0, 638,327 cycles (heavy), 21,815 cycles (light)

# cross-version check, 16 builds (0.121.0 to 1.1.2, native + wasm), 17 Nov
35 scenarios, 525 runs, 1,350 script groups: 525 identical, 0 different, 0 could not run
(run with reference 1.1.1 and with reference 1.1.2, both clean)

# Crowns race finish, per child (live demo, 18 Nov)
group                        123,718,667
  spawning script (own)        7,993,759
  vm 1, the game             115,556,444   exit -1 (ckb-script-ipc server, after answering)
measured total = node        125,466,425
```

## Evidence

| Item | Result | Link |
|---|---|---|
| ckb-cycle-tools 1.4.0 | On npm, tagged | [npm](https://www.npmjs.com/package/ckb-cycle-tools) · [tag v1.4.0](https://github.com/luongthanhtung03/ckb-cycle-tools/tree/v1.4.0) · [CHANGELOG](https://github.com/luongthanhtung03/ckb-cycle-tools/blob/v1.4.0/CHANGELOG.md) |
| Release commits | CI green, 7 of 7 jobs | [`3e2ca85`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/3e2ca858385b41c7ebf7e77114cf728ee75f891a) · [run 44430579547](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/44430579547) · [`3667b9d`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/3667b9d6bf29574d547613010d6c1e3d0ccc7fb8) · [run 44436444088](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/44436444088) |
| Per-child profiles and demo | CI green, 7 of 7 jobs | [`e7a5a8d`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/e7a5a8d0e35ac5ce6cb056890cd6e95da4073572) · [run 44309500632](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/44309500632) · [live demo](https://ckb-cycle-tools.vercel.app/) |
| Crowns race split per child | Total equals the node's 125,466,425 | [tx](https://testnet.explorer.nervos.org/transaction/0x2502c0b4ed1205cf33c80294c5bfcf60da80063af4e0cbf0665bce8971997c4d) · [demo](https://ckb-cycle-tools.vercel.app/?tx=0x2502c0b4ed1205cf33c80294c5bfcf60da80063af4e0cbf0665bce8971997c4d) · [reply](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/45#issuecomment-6979386072) |
| Outside use of the per-child profile | Crowns game flame graph drawn with ckb-cycle-tools | [#45](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/45#issuecomment-6986176870) |
| ckb-debugger 1.1.2 pins | 16 builds, 525 of 525 identical; CI green | [RESULTS.md](https://github.com/luongthanhtung03/ckb-cycle-tools/blob/main/compat/RESULTS.md) · [`158e139`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/158e1390ae0e186fcae3fb1844651eeb73fcf426) · [run 44097670372](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/44097670372) · [v1.1.2](https://github.com/nervosnetwork/ckb-standalone-debugger/releases/tag/v1.1.2) |
| CrowdCell PR #14 | Approved after the maintainer's JoyID test on testnet | [PR](https://github.com/alesfer001/CrowdCell/pull/14) · [review](https://github.com/alesfer001/CrowdCell/pull/14#pullrequestreview-5978466616) |
| offckb#559 | Approved and merged, 19 Nov | [PR](https://github.com/ckb-devrel/offckb/pull/559) · [approval](https://github.com/ckb-devrel/offckb/pull/559#pullrequestreview-5959259441) · [merge](https://github.com/ckb-devrel/offckb/commit/edc9948508d90381c419f2080e42d05b4ad3140b) |
| ckb-standalone-debugger#212 | Approved and merged, 19 Nov | [PR](https://github.com/nervosnetwork/ckb-standalone-debugger/pull/212) · [approval](https://github.com/nervosnetwork/ckb-standalone-debugger/pull/212#pullrequestreview-5968484806) |
| ckb-js-vm#104 | Opened | [PR](https://github.com/nervosnetwork/ckb-js-vm/pull/104) |
| Issues closed as completed | offckb #555, #556, #557; debugger #211 | [#555](https://github.com/ckb-devrel/offckb/issues/555) · [#556](https://github.com/ckb-devrel/offckb/issues/556) · [#557](https://github.com/ckb-devrel/offckb/issues/557) · [#211](https://github.com/nervosnetwork/ckb-standalone-debugger/issues/211) |
| Other issues filed | ckb-js-vm #102, #103; ckb-script-templates #45 | [#102](https://github.com/nervosnetwork/ckb-js-vm/issues/102) · [#103](https://github.com/nervosnetwork/ckb-js-vm/issues/103) · [#45](https://github.com/nervosnetwork/ckb-script-templates/issues/45) |
| Forum post | Nervos Talk, Infrastructure | [t/11245](https://talk.nervos.org/t/11245) |
| Tracker replies | #51, #6, #45 | [#51](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/51#issuecomment-6950564627) · [#6](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/6#issuecomment-6950576478) · [#45](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/45#issuecomment-6950586192) |
| Week 7 report and plan | Pushed, CI green | [`b8c0c02`](https://github.com/luongthanhtung03/CKB_Luong_Thanh_Tung/commit/b8c0c02) · [run 44102643424](https://github.com/luongthanhtung03/CKB_Luong_Thanh_Tung/actions/runs/44102643424) · [`24acd3a`](https://github.com/luongthanhtung03/CKB_Luong_Thanh_Tung/commit/24acd3a) · [run 44106724097](https://github.com/luongthanhtung03/CKB_Luong_Thanh_Tung/actions/runs/44106724097) |

## What went wrong, and how I fixed it

**A number that changed with the debugger.** ckb-debugger 1.1.2 counts the
program load cost in the exported `profiledCycles()` (upstream #209), so the
spawn heavy case went from 14,974 to 18,801. Totals and flamegraphs did not
change. I recorded the new value as a test fixture, and the CHANGELOG notes
that a gated `diff` against a report saved with 1.1.1 now fails on "another
debugger".

**A spawned server that never says it is done.** Replayed with `--vm-id 1`, a
ckb-script-ipc server ends with exit -1 after answering, because it waits for
another call. The cycles before that are the full replay, so `flame` and
`report` show a note instead of an error (`f1b8a21`).

**A fix upstream that changes our input.** debugger#212 makes ckb-debugger
write `;` inside a frame name as U+037E. ckb-cycle-tools reads it back as `;`
(`3fbf528`), so its function tables keep the Rust names; this shipped in 1.4.0.

**Two review rounds on offckb#559.** The first version got 3 comments from
CodeRabbit, answered in a second commit. RetricSu then pointed out that a
cleanup error could escape the optional PATH step; I made the cleanup best
effort the same evening, and the PR was approved and merged.

**CrowdCell moved under the patch.** CrowdCell's main merged the
pledge-deadline fix and moved to CCC 2.x, so I rebased on `78f8ec6`. The
upside: one CCC copy, no type bridge.

**A reply that went out of date.** My draft for #45 still described the
`--vm-id` bug as open; 1.1.2 fixed it, so I rewrote the reply before posting.

## What I learned

Reporting a bug upstream with a small reproduction paid back within two weeks:
the `--vm-id` fix landed in 1.1.2, and it unlocked the feature Crowns asked
for. Kaylahray then took the per-child profile further than I had, naming the
frames from a linker map and finding the one function where most of the game's
cycles go. A tool is most useful when someone can point at a function name.

Small, focused upstream pull requests get merged quickly when they follow what
the maintainer proposed: debugger#212 was mohanson's own suggestion, and both
it and offckb#559 were merged within a day of opening.

## Hours

| Sun 15 | Mon 16 | Tue 17 | Wed 18 | Thu 19 | Fri 20 | Sat 21 |
|---|---|---|---|---|---|---|
| 1 | 2 | 2 | 1 | 2 | 3 | 2 |

Total 13 hours: 12 from Mon 16 to Sat 21, plus 1 on Sun 15, logged in this week.

## Next week

- CrowdCell: the two pre-merge changes for PR #14 (the note in the open copy,
  `ckb-session-kit` pinned to 2.2.0), then the maintainer's seven follow-ups as
  their own pull request once #14 is merged.
- ckb-cycle-tools: named frames for stripped deployed binaries, from a linker
  map or the binary's own symbol table, the step Kaylahray's Crowns profile
  showed is needed.
- ckb-session-kit: a hardening pass on the library ahead of the CrowdCell
  follow-ups.
- ckb-js-vm#104: get its CI green.
