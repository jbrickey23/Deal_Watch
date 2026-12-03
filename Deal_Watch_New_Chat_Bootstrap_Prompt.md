# Deal_Watch — New Chat Bootstrap Prompt

Copy/paste the section below into a completely fresh ChatGPT conversation inside the `Deal_Watch` project.

---

Restore the current **Deal_Watch** project state from GitHub.

Repository: `JBrickey23/Deal_Watch`  
Default branch: `main`

GitHub is the durable source of truth. Do not rely on old conversation memory when it conflicts with current repository state.

GitHub write note: normal UTF-8 file edits can use `fetch_file` plus `update_file` / `create_file`. Binary assets require the Git object path: `create_blob` with base64 content, `create_tree`, `create_commit`, then `update_ref` to fast-forward `main`. This was verified in commit `33c24c8e1a9624ce891512b471a63cc32ee73437`.

## Restore procedure

Read, in this order:
1. `README.md`
2. `Deal_Watch_Context.md`
3. `Deal_Watch_TODO.md`
4. `Deal_Watch_Decision_Log.md`
5. `WATCHLIST.md`
6. `SOURCES.md`
7. `DEAL_RULES.md`
8. `LISTINGS.md`
9. `HAT_MACHINE_DEAL_RULES.md`
10. `HAT_MACHINE_LISTINGS.md`
11. `REEL_IMAGES.md`
12. `FISHING_INVENTORY.md`
13. `COMPUTING_PC_LISTINGS.md`
14. `Deal_Watch_New_Chat_Bootstrap_Prompt.md`

Then tell me concisely:
1. the current authoritative project state;
2. the active domains;
3. what work is open;
4. the immediate continuation point;
5. the next unused durable task ID;
6. whether GitHub read/write access is currently available.

Do not make repository changes until restoration is complete unless I explicitly ask you to reconcile immediately.

## Current checkpoint

`Deal_Watch` is initialized as a durable, multi-domain deal-discovery framework.

Active canonical watches:
- `Deal_Watch:Fishing:WorkerRod`
- `Deal_Watch:Fishing:StradicReel`
- `Deal_Watch:Hat:SweatbandMachine`
- `Deal_Watch:Computing:HybridPC`

The possible felt-hat acquisition/upcycling watch remains a separately scoped future domain and is not active.

Shared records:
- `WATCHLIST.md`
- `SOURCES.md`
- durable Context, TODO, Decision Log, and Bootstrap files.

Domain records:
- Fishing: `DEAL_RULES.md`, `LISTINGS.md`
- Hat:SweatbandMachine: `HAT_MACHINE_DEAL_RULES.md`, `HAT_MACHINE_LISTINGS.md`

## Watch-key separation rule

Select the requested canonical watch key before searching. Apply only its rules and label findings with that key. Do not blend Fishing and Hat:SweatbandMachine findings into one run or ledger.

## Current continuation — December 3 checkpoint

## 2026-12-03 — Current HybridPC acquisition checkpoint

User confirmed the Fractal Design Meshify C case (FD-CA-MESH-C-BKO-TG) and MSI SPATIUM M470 PRO 1TB NVMe SSD (SM470PN1TB) acquired, inferred from the immediately preceding BUY items. Actual paid amounts are unconfirmed; $439.98 is the previously confirmed pre-tax subtotal for CPU, motherboard, cooler and PSU. Only 64GB desktop DDR5 remains active, preferably a 2×32GB kit. Continue used/open-box and donor RAM searches.

## 2026-12-02 — Previous acquisition checkpoint

User-confirmed: Newegg combo 4891937 acquired Dec 1 for $369.99 before tax: Intel Core Ultra 7 270K Plus BX80768270K, Gigabyte Z890 AORUS ELITE WIFI7 ICE full ATX, Rosewill five-heat-pipe air cooler. Super Flower Zillion FG 850W SF-850Z12FG acquired Dec 2 for $69.99 before tax. Total $439.98 before tax. Exclude these components and replacement prebuilts from active search. Remaining: compatible airflow ATX case, 1TB NVMe, 64GB desktop DDR5 (2x32 preferred); reuse existing 1TB SATA SSD, defer discrete GPU. Buy other qualified parts independently of RAM timing. Report active remaining parts in simple Item | direct buy link | price | BUY/WAIT | brief note table, retaining still-valid BUY options. Resolve compatibility, seller and stock evidence before BUY; do not invent destination checkout. Prior price/requirements records below are historical where superseded.

Fishing daily and HybridPC hourly condition watches are enabled; prompts updated Dec 2. Fishing records every run and suppresses routine notifications. Hat watch is on demand. Older continuation text below is historical.

## Historical continuation

The latest continuation focus is **owned Fishing inventory and the `EGLW66M-FS-2` keep/return decision**. Read `FISHING_INVENTORY.md` and the 2026-09-26 session handoff in `Deal_Watch_Context.md` first for the current corrections and open questions. `Deal_Watch:Hat:SweatbandMachine` remains active for a separately requested run. When that watch is requested, search exact-purpose machines plus convertible and sleeper industrial machines, including cylinder-arm, post-bed, off-the-arm/free-arm, upholstery, leather, canvas, shoe-repair, shop-liquidation, and used-industrial-dealer sources.

For every candidate, answer the formed-hat geometry question first and identify any actual modification path and all-in cost. Record meaningful findings and actual source coverage in `HAT_MACHINE_LISTINGS.md`.

`Deal_Watch:Fishing:WorkerRod` and `Deal_Watch:Fishing:StradicReel` remain active and can be run separately.

## Automation state

A daily condition-watch automation named `Deal Watch — Fishing` is enabled for Fishing. It is only an execution mechanism. No Hat:SweatbandMachine automation is assumed unless separately created.

## Naming and cleanup

The canonical project name is `Deal_Watch`. `Fishing` and `Hat` are domains; `WorkerRod`, `StradicReel`, and `SweatbandMachine` are watch types. Domain-only labels are not canonical watch identifiers. Existing `FDW-*` IDs remain stable; new durable IDs use `DW-*`.

Old chats can be deleted only after important decisions, listings, source findings, rule changes, and continuation details have been reconciled into GitHub.

## Do not repeat

Do not recreate project initialization. Do not treat unchanged or previously rejected listings as new. Do not claim a source was searched when it was inaccessible or not searched.

---


## 2026-12-03 — HybridPC execution repair
For `Deal_Watch:Computing:HybridPC`, use [HYBRIDPC_RUNBOOK.md](HYBRIDPC_RUNBOOK.md), [HYBRIDPC_STATE.md](HYBRIDPC_STATE.md), and [HYBRIDPC_COVERAGE.md](HYBRIDPC_COVERAGE.md). These specialize execution and bounded retrieval; WATCHLIST and latest user-confirmed acquisition decisions remain authoritative. Preserve full ledger history without emitting it into model context. Public applicable shipping evidence may qualify a BUY without personal checkout access; never invent delivered cost. User approved execution repairs and updates; schedule and unrelated watches unchanged. Full market execution validation remains outstanding.
