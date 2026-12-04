---
type: proposal
updated: 2026-12-04
tags: [games, pricing, marketing, launch]
---


# RetroStone VC / RetroStone collection — pricing and launch proposal

Reviewed 2026-12-04. Proposal only. Launch target source: the owner’s Company Goals.md (2026-11-30), with supplemental catalog-tracker candidates (2026-11-29).

**Timing:** No owner launch date in Company Goals; additional fork/collection candidate.

**Evidence snapshot:** [Dan8NOD/RetroStoneVC](https://github.com/Dan8NOD/RetroStoneVC), remote default `main`, commit `6116a73bdcda768d17474b9efebfd6d7d09b8e06`. This is a source audit, not a live storefront audit or device playtest. “Current” prices below mean the checked-in reference, fallback or StoreKit test catalog; actual localized store prices and approvals remain unverified. All proposed dollar amounts are USD planning prices.

## What exists

GitHub marks this repo as a fork, with upstream PaddleStroke/RetroStoneVC and 8BCraft identities retained. It is a collection, not 253 independently priced IAPs. iOS Board and Arcade each define one full unlock with price fetched from StoreKit (no fixed USD price established). Android RetroStone opens every game and configures three optional consumable tips; its checklist proposes EUR 1 / 2 / 5, not verified live prices. iOS tips are not implemented. Planned tip4, tip5 and a supporter subscription in the checklist are not active catalog items.

## Current items and proposed ladder

| Item | Product ID | Current source price/status | Proposed regular USD | One-line reason |
| --- | --- | --- | --- | --- |
| Board full unlock (iOS) | com.eightbcraft.retrostoneboard.unlock | Unknown; StoreKit supplies it | $4.99 | Existing full Board scope; one finite unlock avoids inventing smaller content tiers. |
| Arcade full unlock (iOS) | com.eightbcraft.retrostonearcade.unlock | Unknown; StoreKit supplies it | $4.99 | Existing full Arcade scope is a separate app entitlement, not a second rung in Board. |
| Small Tip (Android) | com.eightbcraft.retrostone.tip1 | €1 proposed in checklist; live unknown | $0.99 | Smallest voluntary support amount; unlocks nothing. |
| Nice Tip (Android) | com.eightbcraft.retrostone.tip2 | €2 proposed in checklist; live unknown | $1.99 | Middle support amount; no extra content or power. |
| Big Tip (Android) | com.eightbcraft.retrostone.tip3 | €5 proposed in checklist; live unknown | $4.99 | Largest configured support amount; no reason to force a $14.99 tip tier. |

USD figures are new planning proposals, not currency conversions of the EUR checklist or verified live prices. Board and Arcade are separate platform products inside one repo; Android RetroStone is free with tips. Future tip4/tip5/subscriptions lack the UI/state paths needed for sale and are excluded. No tip is a content unlock.

## Marketing and launch plan

**Starter offer:** For Android, propose the existing Small Tip at $0.99 USD, clearly “supports development; unlocks nothing.” Keep the all-games-free model. For iOS Board/Arcade, there is no evidenced smaller paid content tier; keep the free sample and evaluate the existing full unlock only after publishing ownership is settled.

**Launch-window pack/feature:** Android: an unpaid “Pick Three Classics” launch playlist, with the optional tips visible only in Settings. iOS: propose the existing Board or Arcade full unlock at $3.99 for actual launch days 1–7, then $4.99 each, conditional on scope/ownership and real catalog verification. No cross-app combined unlock or new supporter benefits are implied.

**Store angle:** Conditional hook: “Classic games, one quiet collection.” Clearly separate Android’s free-with-tips model from iOS’s free sample plus full unlock. Use only current generated counts after checking them; avoid copy that says one purchase unlocks both apps.

**Social angle:** After an ownership/publishing decision, prepare board→puzzle→arcade clips and a Settings demonstration explaining tips. No “support our original studio games” claim for upstream work; no tip pressure or gameplay advantage.

Use D as the actual verified release day, not an expired target. D−7 to D−1: owner checks the proposed price/contents, captures real footage and prepares one store page plus three organic clips. D to D+2: publish the clearest gameplay clip and feature the starter choice only after availability is confirmed. D+3 to D+7: explain the launch feature/pack and exact ending date if paid. D+8: remove expired messaging and restore the stated regular offer if one was approved. D+14 and D+28: review aggregate outcomes before changing one offer or creative at a time. If already live, use a dated relaunch/update window and do not call it a first launch. These are tasks for a later authorized release, not actions performed by this review.

## Release dependencies and measurement

Resolve whether the fork is an owned catalog product, a contribution or a reference. Verify the actual app/store identity and content count; establish prices from the intended publisher’s console later. Keep iOS/Android entitlement promises separate.

**Measure:** For Android: optional tip conversion and complaint rate alongside continued free play. For iOS: sample-to-unlock conversion and restore success. Do not equate a larger tip with a stronger item.

Discount claims must use a genuine comparison price or the stated component total. Honor prior ownership, keep permanent unlocks permanent, and show store-localized prices in any implemented purchase UI. A new bundle here is an implementation dependency, not an existing product. No prices, purchase logic, gameplay files, engine version, store settings or public posts are changed by this document.

## Evidence

- [README.md](https://github.com/Dan8NOD/RetroStoneVC/blob/6116a73bdcda768d17474b9efebfd6d7d09b8e06/README.md)
- [apps/ios/board/app.conf](https://github.com/Dan8NOD/RetroStoneVC/blob/6116a73bdcda768d17474b9efebfd6d7d09b8e06/apps/ios/board/app.conf)
- [apps/ios/arcade/app.conf](https://github.com/Dan8NOD/RetroStoneVC/blob/6116a73bdcda768d17474b9efebfd6d7d09b8e06/apps/ios/arcade/app.conf)
- [apps/android/app-retrostone.conf](https://github.com/Dan8NOD/RetroStoneVC/blob/6116a73bdcda768d17474b9efebfd6d7d09b8e06/apps/android/app-retrostone.conf)
- [apps/android/store/CHECKLIST-retrostone.md](https://github.com/Dan8NOD/RetroStoneVC/blob/6116a73bdcda768d17474b9efebfd6d7d09b8e06/apps/android/store/CHECKLIST-retrostone.md)
- [apps/common/iap.h](https://github.com/Dan8NOD/RetroStoneVC/blob/6116a73bdcda768d17474b9efebfd6d7d09b8e06/apps/common/iap.h)
