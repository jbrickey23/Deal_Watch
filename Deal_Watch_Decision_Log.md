# Deal_Watch — Decision Log

Newest decisions first. Record durable decisions, not every discussion.

Legacy `FDW-*` IDs remain stable historical identifiers. New decision IDs use the `DW-*` prefix.

## DW-DEC-019 — Keep the Fenwick Eagle as primary Medium spinning rod
**Date:** 2026-09-27
**Status:** Current

**Decision: KEEP** Fenwick Eagle Walleye `EGLW66M-FS-2`. Its 6'6" Medium Fast, 6–12 lb, 1/8–3/4 oz profile supplies a shorter, stronger general spinning option next to the 7'2" Medium Light Fast HMG `HMGW72ML-FS-2` (4–10 lb, 1/8–5/8 oz), which remains the Stradic 1000HG Worker for trout, panfish, finesse and light bass. Although their printed lure ranges overlap, length and power give the Eagle a distinct primary Medium role.

The closest overlap is the 6'6" Medium GX2 spinning `USGXSP662M` (6–15 lb, 1/8–5/8 oz). Assign the Eagle and incoming JDM 23 Stradic `C2500S` to primary compact Medium service; keep the GX2 and Spirex `SR1000FG` for rough-duty, loaner and backup use. This changes role priority, not ownership. GX2's conventional taper remains unknown; its `Action: Medium` stamp cannot substantiate a Fast-action comparison. The heavier-rated DreamCatcher `Z201` (3/16–2 oz, 8–20 lb) remains available above this slot.

The reel is ordered but has not arrived, and rod/reel balance and on-water feel are untested. Revisit only if actual use reveals poor fit. No return deadline appears in the current records; request/verify it if a return is still contemplated. Avoid ordinary duplicate alerts for both filled rod slots and the procured C2500S.

## DW-DEC-018 — Use Git object path for binary GitHub writes
**Date:** 2026-09-26  
**Status:** Current

GitHub write access is verified for `JBrickey23/Deal_Watch`. The simple file contents wrapper is appropriate for UTF-8 text files, but binary assets should be written with the Git object workflow:

- create binary blobs with `create_blob` using base64 content;
- create or extend a tree with `create_tree`;
- create a commit with `create_commit`;
- fast-forward the branch with `update_ref`.

This workflow was proven by mirroring the current reel reference images into `assets/reels/` and updating `REEL_IMAGES.md`, `FISHING_INVENTORY.md`, and `Deal_Watch_TODO.md` in commit `33c24c8e1a9624ce891512b471a63cc32ee73437`.

Do not treat binary GitHub upload as blocked merely because the UTF-8 contents wrapper is the first exposed write tool.

## DW-DEC-017 — Shift Fishing search after Worker and Stradic 1000 procurement
**Date:** 2026-09-26  
**Status:** Current

The user has procured the Fenwick HMG Walleye `HMGW72ML-FS-2` Worker benchmark and a Stradic 1000HG / `ST1000HGFM`-class reel. Future `Deal_Watch:Fishing:WorkerRod` and `Deal_Watch:Fishing:StradicReel` execution should not continue alerting on ordinary duplicates of those exact roles.

Fishing searches now prioritize:
- rods that fill a meaningfully different lineup slot from the owned HMG Worker;
- exceptional backup/flip pricing on Worker-like rods;
- 2500-size Stradic FM variants that complement the owned 1000-size reel;
- evaluation of the user's other received Fenwick rod before return, specifically whether it replaces another rod or overlaps too closely with the owned HMG Worker.

The other received Fenwick rod has since been identified as `EGLW66M-FS-2`: 6'6", Medium, Fast, 2-piece, 6-12 lb, 1/8-3/4 oz. Evaluate it as a possible shorter/heavier utility slot versus overlap with the owned HMG Worker before further narrowing the watchlist.

## DW-DEC-016 — Canonical watches use Project:Domain:WatchType
**Date:** 2026-09-16  
**Status:** Current

Use `Project:Domain:WatchType` as the canonical cross-project naming grammar. Inside a project, `Domain:WatchType` is acceptable shorthand when unambiguous.

Current watch keys:
- `Deal_Watch:Fishing:WorkerRod`
- `Deal_Watch:Fishing:StradicReel`
- `Deal_Watch:Hat:SweatbandMachine`

Names must use a singular domain and a concrete, singular PascalCase watch type. A role may be incorporated when it materially defines the item, as in `WorkerRod`. Avoid domain-only identifiers such as `Fishing` and overly generic watch types such as `Machine`.

Exact models are targets beneath a watch key, not additional namespace levels. Existing filenames may remain stable storage names when renaming them would add migration risk; their contents and references must state the canonical watch key.

This decision supersedes the broad active-domain naming in `DW-DEC-015` while preserving that decision's core requirement that watches remain operationally separate.

## DW-DEC-015 — Broad Fishing and Hat:Machine domain naming (superseded)
**Date:** 2026-09-16  
**Status:** Superseded in naming by DW-DEC-016

Fishing and `Hat:SweatbandMachine` were recorded as active Deal_Watch domains. Neither replaces or renames the other, and the possible felt-hat acquisition/upcycling domain remains separate and inactive.

Use shared `WATCHLIST.md` and `SOURCES.md`, but keep domain evaluation and history separate:
- Fishing: `DEAL_RULES.md` and `LISTINGS.md`.
- Hat:SweatbandMachine: `HAT_MACHINE_DEAL_RULES.md` and `HAT_MACHINE_LISTINGS.md`.

A run must identify its selected domain, apply only that domain's rules, write to only that domain's ledger, and report actual source coverage. The existing `Deal Watch — Fishing` automation remains Fishing-specific; no Hat:SweatbandMachine automation is implied.

## DW-DEC-014 — Define the Worker go-to light spinning role
**Date:** 2026-09-15  
**Status:** Current

Add `Worker` as a named fishing-domain rod role/specification class rather than a single model. The Worker is intended to be the go-to light spinning rod when the exact target species or presentation is not known: panfish and trout through finesse/general light-duty bass, while existing heavier rods cover bigger lures, heavy cover, and larger-fish work.

Worker preferences are maintained authoritatively in `WATCHLIST.md`. Key durable characteristics are Medium-Light power, Fast/Extra Fast action, approximately 6'8"–7'2", strong preference for 2-piece transportability, good performance around 1/8 oz with useful upper range through at least 3/8 and preferably 1/2–5/8 oz, shorter rear handle, and continuous/full cork when available.

For the Worker role specifically, 2-piece construction carries more ranking weight than it does in the general rod framework. Exceptional 1-piece rods can still be surfaced but must be identified as a transport compromise.

Current Fenwick Worker anchors:
- `EGLW70ML-FS-2` at about $99.95 new is the value baseline.
- `HMGW72ML-FS-2` at about $179.95 new is the current performance benchmark.

Deal_Watch should search beyond these exact SKUs, including current and prior Eagle/HMG/Elite/Walleye/Inshore/general Fenwick spinning rods and poorly identified used listings whose photos/specifications fit the Worker role.

## DW-DEC-013 — BidRush is a promising validated source
**Date:** 2026-09-15  
**Status:** Current

BidRush should be included as a Deal_Watch discovery source. A direct test of `https://bidrush.com/items/vintage-men-s-hats-KYK5H9` returned `200 OK` and exposed machine-readable listing details in the page HTML, including title, description, location, listing status, end time, highest bid, bid count, pickup/shipping flags, auction metadata, and image URLs.

Treat BidRush as promising for local/estate-style auction discovery across watch domains, including the current fishing domain and possible future thrift/upcycle felt-hat domain. Direct item-page reading is validated from this example; broader BidRush search coverage should still be validated during future runs and reported honestly in source coverage.

## DW-DEC-011 — Preserve full clickable listing URLs and evidence links
**Date:** 2026-09-14  
**Status:** Current

Notable listing entries must preserve a full clickable URL whenever available, not only source names, search terms, listing titles, or relative hrefs.

For Facebook Marketplace, store stable item links as:

`https://www.facebook.com/marketplace/item/<listing_id>/`

Also preserve the listing ID, observed title, price, location, source/search scope, and verification status. Search-result tracking query strings are not needed for durable item links unless they are the only way to recover the listing.

Authenticated Marketplace coverage must be reported truthfully. Public indexed Facebook results are not equivalent to native authenticated Marketplace searching.

## DW-DEC-012 — Felt hats are a candidate future domain, not the active domain
**Date:** 2026-09-14  
**Status:** Current

A possible future watch domain for thrift/garage-sale quality felt hats was scoped but not activated. Fishing remains the current active domain until the user explicitly requests a domain switch.

The felt-hat domain should target reshape/upcycle candidates, especially rabbit felt, beaver felt, beaver blends, and explicit 50/50 beaver/rabbit felt. Early value guidance: verified quality fur felt under $100 is generally interesting, with thresholds to be refined from observed listings.

Hat verification should prioritize visible material markings, size, condition, price, and upcycle potential. X/XXX ratings are useful clues but not standardized across brands or eras; exact material markings carry more confidence than X-count alone.

## DW-DEC-010 — Old chats are disposable only after reconciliation
**Date:** 2026-09-14  
**Status:** Current

ChatGPT conversations are working sessions, not durable project records. Durable state lives in the GitHub repository files.

Before deleting an old chat, assume any unreconciled decisions, actions, listings, source findings, rule changes, or continuation details that exist only in that chat may be lost from the project record. When unsure, reconcile the chat into `Deal_Watch` first, then delete it after confirming the repository either changed appropriately or already contained the relevant state.

A specific phrase such as `reconcile Deal_Watch` is a reliable trigger, but the important requirement is the action: review the session and update the affected durable repository records.

## DW-DEC-009 — Watch properties use REQUIRED, PREFERRED, and EXCLUDE levels
**Date:** 2026-09-13  
**Status:** Current

Watchlist properties may be assigned one of three behavioral levels:
- `REQUIRED` — must be satisfied for specification-driven discovery unless a named priority target explicitly documents an exception;
- `PREFERRED` — improves relevance/ranking but is not mandatory;
- `EXCLUDE` — hard rejection when the property is verified.

If a material REQUIRED or EXCLUDE property cannot be established from the listing, record it as `UNVERIFIED` rather than assuming eligibility. A potentially strong listing may be surfaced specifically because verification is needed.

This structure lets the watch evolve from broad discovery into precise filtering without forcing every useful preference to become a hard rule.

## DW-DEC-008 — Rod discovery uses specifications plus named priority targets
**Date:** 2026-09-13  
**Status:** Current

Rod discovery must not be limited to an exhaustive list of known model names. Organize the fishing-domain rod watch as a layered search:
- preferred brands;
- broad preferred specifications and qualities;
- named high-priority model families/exact models;
- opportunistic comparable finds.

Current rod properties are maintained authoritatively in `WATCHLIST.md` using the REQUIRED/PREFERRED/EXCLUDE semantics established by `DW-DEC-009`.

Preferred brands currently include Shimano, Fenwick, and G. Loomis. Named models remain priority targets and useful value anchors, but unfamiliar rods that credibly match the watch-property profile and present unusually strong value should also be surfaced.

## DW-DEC-007 — Canonical naming consistency
**Date:** 2026-09-13  
**Status:** Current

The canonical project name is `Deal_Watch`, with repository `JBrickey23/Deal_Watch`. Fishing is the current watch domain, not the project name. Descriptive aliases such as `Fishing Deal Watch`, `Fishing_Deal_Watch`, or `Deal_Watcher` must not silently become canonical names.

Existing `FDW-*` task and decision IDs are preserved because durable IDs should remain stable. New durable IDs use the `DW-*` prefix.

## FDW-DEC-006 — Defer software automation until search workflow is proven
**Date:** 2026-09-13  
**Status:** Current

Do not build collectors, GitHub Actions, or a custom application yet. First operate the durable workflow across repeated runs and identify actual limitations. Revisit after roughly 10–20 runs.

## FDW-DEC-005 — Preserve source-coverage truth explicitly
**Date:** 2026-09-13  
**Status:** Current

Every substantive search run should distinguish sources actually searched from sources inaccessible or not searched. `Nothing found` must never be used to imply a source was checked when it was not.

Preferred states:
- `SEARCHED`
- `INACCESSIBLE`
- `NOT SEARCHED`

## FDW-DEC-004 — Preserve listing lifecycle/history
**Date:** 2026-09-13  
**Status:** Current

Known listings should retain history rather than being rediscovered from scratch. Useful lifecycle states include:
- `NEW`
- `PRICE DROP`
- `STILL AVAILABLE`
- `SOLD/ENDED`
- `REJECTED`

## FDW-DEC-003 — Delivered price and verifiability drive deal scoring
**Date:** 2026-09-13  
**Status:** Current

Deal Score is based on acquisition value, not product quality alone. Delivered price, exact-model confidence, condition, transaction/seller risk, and realistic market value all matter. Shipping is part of acquisition cost.

A mislabeled listing can become more interesting when photos credibly indicate a better product than the seller recognizes.

## FDW-DEC-002 — GitHub is the durable source of truth
**Date:** 2026-09-13  
**Status:** Current

Use the Durable_CHATGPT operating pattern for `Deal_Watch`. ChatGPT conversations are working sessions; GitHub stores authoritative watch targets, rules, source coverage, listing history, open tasks, and handoff state.

Scheduled ChatGPT automations are execution mechanisms, not the durable authority.

## FDW-DEC-001 — Define the fishing watch as bargain discovery, not generic shopping
**Date:** 2026-09-13  
**Status:** Current

The fishing domain should prioritize `garage-find` style opportunities: undervalued, older, discontinued, misidentified, or unusually discounted fishing tackle. Fair market pricing is useful as a benchmark but normally should not trigger a deal alert.


## 2026-12-03 — HybridPC execution repair
For `Deal_Watch:Computing:HybridPC`, use [HYBRIDPC_RUNBOOK.md](HYBRIDPC_RUNBOOK.md), [HYBRIDPC_STATE.md](HYBRIDPC_STATE.md), and [HYBRIDPC_COVERAGE.md](HYBRIDPC_COVERAGE.md). These specialize execution and bounded retrieval; WATCHLIST and latest user-confirmed acquisition decisions remain authoritative. Preserve full ledger history without emitting it into model context. Public applicable shipping evidence may qualify a BUY without personal checkout access; never invent delivered cost. User approved execution repairs and updates; schedule and unrelated watches unchanged. Full market execution validation remains outstanding.


## DW-DEC-020 — Limit active HybridPC acquisition to RAM

**Date:** 2026-12-03

User confirmed the Fractal Design Meshify C case (FD-CA-MESH-C-BKO-TG) and MSI SPATIUM M470 PRO 1TB NVMe SSD (SM470PN1TB) acquired, inferred from the immediately preceding BUY items. Actual paid amounts are unconfirmed; $439.98 is the previously confirmed pre-tax subtotal for CPU, motherboard, cooler and PSU. Only 64GB desktop DDR5 remains active, preferably a 2×32GB kit. Continue used/open-box and donor RAM searches.


## DW-DEC-021 — Set the active HybridPC target to 2×16GB DDR5

**Date:** 2026-12-03

User authorized 32GB (matched 2×16GB) desktop DDR5 as the active HybridPC search. Use 288-pin non-ECC unbuffered DIMMs and verify exact model compatibility with the Z890 AORUS ELITE WIFI7 ICE. Consider new, used/open-box and donor options. 64GB is a historical comparison for this run; the prior $400 working figure was for 64GB and is not a new 32GB threshold.
