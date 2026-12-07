# CKBuilder Weekly Report — Week 10

**Participant:** Luong Thanh Tung ([@luongthanhtung03](https://github.com/luongthanhtung03))
**Track:** Builders'
**Week:** 10 — 29 Nov – 5 Dec 2026
**Publication date:** 2026-12-07

> **Tooling.** Built with Claude Code as a pair programmer; every commit is
> co-authored. This report was drafted by Claude Code from my fact sheet and
> reviewed and edited by me.

---

## This week in one table

| | |
|---|---|
| **Focus** | ckb-session-kit 2.5.0 (subscription and paywall fixes, session lock unchanged) and a CrowdCell case study; ckb-cycle-tools 1.7.0 and 1.7.1 (the web page, the library and the CLI fall back across public nodes when one is slow); ckb-js-vm#105 and CrowdCell #14 merged; CrowdCell #15 approved; answers to other builders; Spark scope question to the programme |
| **Dates** | 30 Nov: ckb-js-vm#105 merged by mohanson; CrowdCell #14 merged and #15 approved by alesfer001, #15 rebased; #51 (Owl) answer; ReuseLoop review on Talk; Week 9 report · 1 Dec: session-kit 2.5.0, cycle-tools 1.7.0 on npm; CrowdCell case study · 2 Dec: cycle-tools 1.7.1 on npm; seeded property tests and HTTPS-only demo nodes for session-kit |

## Goal for this week

Ship the fixes from a review of the session-kit subscription and paywall code,
make the cycle-tools web page reliable when a public testnet node is slow,
follow CrowdCell #14 and #15 and ckb-js-vm#105 through to merge, and prepare the
Spark application for the cycle tools.

## What I did

### ckb-js-vm#105 merged: ckb-testtool on Windows (30 Nov)

mohanson approved and merged #105 ([`d121fdd`](https://github.com/nervosnetwork/ckb-js-vm/commit/d121fdd7890658e5f58fb709014954e7f72d1d5f)).
ckb-testtool now reads the debugger path from `CKB_DEBUGGER_PATH` and explains a
failed spawn instead of failing silently on Windows. Issue #102 closed with it.
With #104 merged the week before, both issues I filed on ckb-js-vm are now fixed
upstream by my pull requests.

### CrowdCell: #14 merged, #15 approved (30 Nov)

alesfer001 merged #14, the opt-in pledge session built on ckb-session-kit
([`29657ec`](https://github.com/alesfer001/CrowdCell/commit/29657ec71a62546b788dc256b7e596791b1bc0ad)).
This is the first time the kit runs on the main branch of a project I don't
maintain. The same evening he approved #15 ("Tests pass here (7/7) and tsc is
clean"), the fix that makes a refused pledge wait for the rival pledge to commit.
I rebased it on the new main with both of his notes done; he merges after his
own testnet pledge.

### ckb-session-kit 2.5.0: subscription and paywall fixes (1 Dec)

A review of the subscription and paywall code found four bugs, all fixed in
2.5.0. The session lock is unchanged (same code hash, no redeployment).

- Two charges in one block over one fee cell failed every retry. The charger's
  fee cell is now picked against the node's pool, with a new `fee-busy` reason
  when every fee cell is taken by another pending charge.
- `chargesLeft` was one short when the balance is an exact multiple of the price.
- `openSubscription` always spends a cell under the subscriber's own lock, or
  stops with `no-owner-cell` before signing.
- `verifyAccess` counts only plain cells toward a CKB price.

The example servers were hardened as well (body size cap, retry codes,
confirmation check at start). The fixes were reviewed twice by independent
agents before release.

After the release: seeded property tests for the subscription changes
([`ff6f53a`](https://github.com/luongthanhtung03/ckb-session-kit/commit/ff6f53a)),
and the demo now reads and sends over HTTPS public nodes only
([`822953e`](https://github.com/luongthanhtung03/ckb-session-kit/commit/822953e)).

### A CrowdCell case study for ckb-session-kit (1 Dec)

[docs/CASE-STUDY-CROWDCELL.md](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/docs/CASE-STUDY-CROWDCELL.md)
covers the problem CrowdCell had, what the integration does, which kit calls it
uses, what each review round found, and lessons for the next integrator. The
integration walkthrough was corrected in the same pass: a key is cleared only on
a refusal the kit recognises, never because a funding transaction was not found
yet ([`37844fc`](https://github.com/luongthanhtung03/ckb-session-kit/commit/37844fc)).

### ckb-cycle-tools 1.7.0: public-node fallback on the web page and in the library (1 Dec)

The web page's per-script replay timed out on testnet.ckb.dev for a transaction
with large cells. The page now tries the public testnet nodes one after another,
15 s each, and lists the nodes that answered. On transaction
`0x206011ca…e860` the inspect and replay steps went from about 100 s to about
6.5 s, and the total (2,671,121 cycles) matches the node.

The library gets the same behaviour: `fallbackRpc(urls)` gives one RPC over
several nodes of a chain, and `PUBLIC_RPC_NODES` lists the public nodes per
network.

### ckb-cycle-tools 1.7.1: the CLI falls back too (2 Dec)

The CLI now falls back across the public nodes when `--rpc` is not given, 15 s
per node; a slow transaction went from 65 s to 23 s. The published type
definitions no longer reference the `NodeJS` namespace, so they compile in
projects without `@types/node`.

### Answers to other builders (30 Nov)

- [CKBuilder-projects #51](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/51#issuecomment-7284568564)
  (Owl Pilot & Owl Paymaster): how to measure their spawn design with
  `ckb-cycles` and `flame`, and a data point from my session-lock benchmark:
  about 15k cycles per spend in Rust against about 15M in ckb-js-vm.
- [ReuseLoop on Nervos Talk](https://talk.nervos.org/t/11356/2): a review of the
  contracts and app, answering the author's three questions.

### Spark scope

Before posting the cycle-tools application, I asked the programme whether
developer tools are still in Spark's scope, since several recent dev-tool
applications were declined as out of scope. The programme raised it with the
Spark side; the answer is to argue the fit with the Q3 report and the original
Spark thread, then apply.

### Dependencies, Week 9 report and plan

Both repos moved to @ckb-ccc/core 1.24.0, Playwright 1.65.1 and React 19.3.1,
within their ranges, with CI green. The Week 9 report and plan were published on
30 Nov.

## Evidence

| Item | Result | Link |
|---|---|---|
| ckb-session-kit 2.5.0 | On npm 1 Dec, tagged; CI green; lock unchanged | [npm](https://www.npmjs.com/package/ckb-session-kit/v/2.5.0) · [tag v2.5.0](https://github.com/luongthanhtung03/ckb-session-kit/tree/v2.5.0) · [`891e406`](https://github.com/luongthanhtung03/ckb-session-kit/commit/891e406) · [run 46553495296](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/46553495296) · [CHANGELOG](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/CHANGELOG.md) |
| session-kit after 2.5.0 | Property tests, HTTPS demo nodes; CI green | [`ff6f53a`](https://github.com/luongthanhtung03/ckb-session-kit/commit/ff6f53a) · [run 46666108398](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/46666108398) · [`822953e`](https://github.com/luongthanhtung03/ckb-session-kit/commit/822953e) · [run 46666475740](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/46666475740) |
| CrowdCell case study | On main | [doc](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/docs/CASE-STUDY-CROWDCELL.md) · [`9cc8703`](https://github.com/luongthanhtung03/ckb-session-kit/commit/9cc8703) · [`37844fc`](https://github.com/luongthanhtung03/ckb-session-kit/commit/37844fc) |
| ckb-cycle-tools 1.7.0 | On npm 1 Dec, tagged; CI green | [npm](https://www.npmjs.com/package/ckb-cycle-tools/v/1.7.0) · [tag v1.7.0](https://github.com/luongthanhtung03/ckb-cycle-tools/tree/v1.7.0) · [`60b0120`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/60b0120df405a4422a45a57f0d4ccc46d7de96f1) · [run 46645289544](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/46645289544) |
| ckb-cycle-tools 1.7.1 | On npm 2 Dec, tagged; CI green | [npm](https://www.npmjs.com/package/ckb-cycle-tools/v/1.7.1) · [tag v1.7.1](https://github.com/luongthanhtung03/ckb-cycle-tools/tree/v1.7.1) · [`b266ab0`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/b266ab0) · [run 46666666654](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/46666666654) |
| Web demo | Public-node fallback live; ~100 s to ~6.5 s on a large-cell tx | [ckb-cycle-tools.vercel.app](https://ckb-cycle-tools.vercel.app/) |
| ckb-js-vm#105 | Approved and merged 30 Nov, closes #102 | [PR](https://github.com/nervosnetwork/ckb-js-vm/pull/105) · [`d121fdd`](https://github.com/nervosnetwork/ckb-js-vm/commit/d121fdd7890658e5f58fb709014954e7f72d1d5f) |
| CrowdCell #14 | Merged 30 Nov | [PR](https://github.com/alesfer001/CrowdCell/pull/14) · [`29657ec`](https://github.com/alesfer001/CrowdCell/commit/29657ec71a62546b788dc256b7e596791b1bc0ad) |
| CrowdCell #15 | Approved 30 Nov, rebased | [approval](https://github.com/alesfer001/CrowdCell/pull/15#pullrequestreview-6112535894) · [reply](https://github.com/alesfer001/CrowdCell/pull/15#issuecomment-7283723775) |
| Answers | #51 (Owl), ReuseLoop review | [#51](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/51#issuecomment-7284568564) · [t/11356/2](https://talk.nervos.org/t/11356/2) |
| Daily demo smoke tests | Green all week in both repos | [cycle-tools](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/47662196318) · [session-kit](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/47662261174) |
| Week 9 report and plan | Published 30 Nov | [report](week-09-report.md) · [`a99cfaf`](https://github.com/luongthanhtung03/CKB_Luong_Thanh_Tung/commit/a99cfaf) |

## What went wrong, and how I fixed it

**A slow public node broke the web page.** testnet.ckb.dev took 16 to 30+ s per
request for a transaction with large cells, so the replay timed out. 1.7.0 moves
on to the next public node after 15 s; 1.7.1 does the same in the CLI.

**Four bugs in the subscription code.** Found by the review on 1 Dec: retries
that could never succeed over a shared fee cell, an off-by-one in
`chargesLeft`, an opening without an input under the subscriber's lock, and
typed cells counted toward a price. All fixed in 2.5.0 without touching the lock.

**Walkthrough advice that could lose a funded key.** The old text said to clear
a key when the funding transaction was not found, which can happen before it is
indexed. Corrected in `37844fc`.

## What I learned

A tool is only as reliable as the node behind it. Falling back across public
nodes made the web page usable for everyone, not just on a fast connection, and
the same change carried over to the library and the CLI almost unchanged.

Writing the CrowdCell case study showed which parts of the kit an integrator
actually touches, which is a better guide for the docs than my own list.

## Hours

| Sun 29 | Mon 30 | Tue 1 | Wed 2 | Thu 3 | Fri 4 | Sat 5 |
|---|---|---|---|---|---|---|
| 2 | 3 | 1 | 0 | 2 | 0 | 3 |

Total 11 hours.

## Next week

- Cycle tools to Spark: post the application on Nervos Talk, written around
  the scope in the Q3 report and the original Spark thread.
- CrowdCell: the follow-ups as their own pull request once #15 is merged.
- A docs pass on both projects ahead of the final weeks.
- ckb-session-kit: short demo recordings on 2.5.0.
