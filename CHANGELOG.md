<h1 align="center"><a href="https://github.com/Nomi-CEu/Nomi-CEu/releases/tag/1.7.7"><img src="https://raw.githubusercontent.com/Nomi-CEu/Branding/main/Nomi%20CEu/Releases/1.7.7/1.7.7.png" alt="Release 1.7.7"></a></h1>

<p align="center"><b>Patch Release</b></p>

<p align="center"><em>Featuring: many bug fixes!</em></p>

<hr>

## Warning

**Please DO NOT revert any saves that have been loaded in this release to 1.7-beta-5c, 1.6.1b, 1.6.1a, or prior!**

<hr>

Wondering how this will impact your setups and patterns? **Checkout the [Recipe Changelog](https://github.com/Nomi-CEu/Branding/blob/main/Nomi%20CEu/Releases/1.7.7/RECIPE_CHANGELOG.md).**

<hr>

# Changes Since 1.7.6

## Breaking Changes:
* Disable In-World P2P Type Changing ([#1486](https://github.com/Nomi-CEu/Nomi-CEu/pull/1486)) - @nomi-ceu-management[bot], @IntegerLimit ([`986d8a7`](https://github.com/Nomi-CEu/Nomi-CEu/commit/986d8a76484639a132de2a6a7beccb6415c62d5c))
  * This means you can no longer, say, right click a bucket on a p2p and have it turn to fluid.
  * This change was made to reduce accidental type changes; and made in the view that a lot of alternative ways to change type are already possible (advanced memory card, assembler recipe and shift-scrolling)
  * If you do not like this change, you can always revert the behaviour in Nomi Labs config (under the `Mod Integration` category)

## Feature Additions:
### Quality of Life:
* Improve Default Sorting of Advanced Memory Card ([#1496](https://github.com/Nomi-CEu/Nomi-CEu/pull/1496)) - @nomi-ceu-management[bot], @IntegerLimit ([`31f268d`](https://github.com/Nomi-CEu/Nomi-CEu/commit/31f268dcf918fa840304a05396441e355f37642c))
  * Sorts frequency groups by distance of closest input, rather than by their frequency (which is meaningless)

## Bug Fixes:
### Both Modes:
* Fix JEI Ghost Item Dragging ([#1486](https://github.com/Nomi-CEu/Nomi-CEu/pull/1486)) - @nomi-ceu-management[bot], @IntegerLimit ([`986d8a7`](https://github.com/Nomi-CEu/Nomi-CEu/commit/986d8a76484639a132de2a6a7beccb6415c62d5c))
  * Fixes ghost item dragging from JEI Utiltiies' recent box to AE2 and GT filters
  * Fixes ghost item dragging from bookmarks to GT filters
* Fix Recipe for View Cell ([#1500](https://github.com/Nomi-CEu/Nomi-CEu/pull/1500)) - @IntegerLimit ([`940339d`](https://github.com/Nomi-CEu/Nomi-CEu/commit/940339d62a3a418b3930e84c8572f716863036bb))
  * Both recipes now have the same cost.
* Fix Nomi-CEu's Custom Default Keybinds Not Properly Applying ([#1497](https://github.com/Nomi-CEu/Nomi-CEu/pull/1497)) - @nomi-ceu-management[bot], @IntegerLimit ([`e30d9da`](https://github.com/Nomi-CEu/Nomi-CEu/commit/e30d9da0076eb6d0061135c01db4890b34bdef71))
* Fix Inconsistent Recipe for ZPM 4A Dynamo Hatch ([#1494]()) - @IntegerLimit ([`1495bff`](https://github.com/Nomi-CEu/Nomi-CEu/commit/1495bff6877febe0996cb3f52b6a01a7c01baa3a))
  * Old recipe included a transformer; which is inconsistent with all other 4A Dynamo and Energy hatch recipes.
  * The old recipe still works, so your patterns should not break.
* Fix Pump Tooltips Overreporting Transfer Rate by 4x ([#1488](https://github.com/Nomi-CEu/Nomi-CEu/pull/1488)) - @IntegerLimit ([`70f42af`](https://github.com/Nomi-CEu/Nomi-CEu/commit/70f42af21061916bcccb1e9e8da9b230d873a4c9))
* Fix Airtight Seal on GT Armors ([#1486](https://github.com/Nomi-CEu/Nomi-CEu/pull/1486)) - @nomi-ceu-management[bot], @IntegerLimit ([`986d8a7`](https://github.com/Nomi-CEu/Nomi-CEu/commit/986d8a76484639a132de2a6a7beccb6415c62d5c))
  * Airtight Seal was allowed to be applied, but... it didn't do anything... Now fixed!
* Fix Infinite Durability Glitch with Farming Station and Dark Backhoe ([#1486](https://github.com/Nomi-CEu/Nomi-CEu/pull/1486)) - @nomi-ceu-management[bot], @IntegerLimit ([`986d8a7`](https://github.com/Nomi-CEu/Nomi-CEu/commit/986d8a76484639a132de2a6a7beccb6415c62d5c))
* Fix Various TOP Issues ([#1486](https://github.com/Nomi-CEu/Nomi-CEu/pull/1486)) - @nomi-ceu-management[bot], @IntegerLimit ([`986d8a7`](https://github.com/Nomi-CEu/Nomi-CEu/commit/986d8a76484639a132de2a6a7beccb6415c62d5c))
  * Fix TOP fluid tank display outline colors being wrong in some cases (e.g. Titanium Tetrachloride)
  * Fix TOP AE2 custom name display sometimes overrunning the TOP box
* Fix Misc JEI Bugs ([#1485](https://github.com/Nomi-CEu/Nomi-CEu/pull/1485)) - @v3ect0rgames ([`2a43b11`](https://github.com/Nomi-CEu/Nomi-CEu/commit/2a43b11d3ed140b7314a59acfacc17f7fe5c110e))
  * Fixes Keypad Enter not working to give up focus on search bars
  * Fixes a small memory leak

### Normal Mode:
* Fix Piston Recipes not Accepting Rubber Wood ([#1493](https://github.com/Nomi-CEu/Nomi-CEu/pull/1493)) - @IntegerLimit ([`5d4a1af`](https://github.com/Nomi-CEu/Nomi-CEu/commit/5d4a1afe7fc1d78b917d20e16693e7c01db3c7eb))

## General Changes:
### Other:
* Add Tooltips for View Cell ([#1500](https://github.com/Nomi-CEu/Nomi-CEu/pull/1500)) - @IntegerLimit ([`940339d`](https://github.com/Nomi-CEu/Nomi-CEu/commit/940339d62a3a418b3930e84c8572f716863036bb))

## Addon Support Changes:
* Various Flux Networks Adjustments ([#1495](https://github.com/Nomi-CEu/Nomi-CEu/pull/1495)) - @MasterKogha ([`91051dc`](https://github.com/Nomi-CEu/Nomi-CEu/commit/91051dc9f9309e3b4f33766eeb7a0f89dccad80e))
  * Adds recipes to Flux Networks' built-in energy storage options, which can help improve network stability
  * Hides unused items Flux, Flux Core, Flux Block, and their recipes from JEI
  * Tweaked recipes for Flux Point and Flux Plug to improve consistency, but **existing recipes have not been removed**, so your patterns will not break
  * Added tooltips for Flux Networks' energy storages, noting their ability to improve network stability

## Quest Book Changes:
### Both Modes:
* Add Dependency Between Liquid Ender Air and EV Machine Hulls ([#1499](https://github.com/Nomi-CEu/Nomi-CEu/pull/1499)) - @IntegerLimit ([`4243cb9`](https://github.com/Nomi-CEu/Nomi-CEu/commit/4243cb9b562d690b181045105230a61c3417d86e))
* Add HSS-G Coils Quest to Mid Game ([#1499](https://github.com/Nomi-CEu/Nomi-CEu/pull/1499)) - @IntegerLimit ([`4243cb9`](https://github.com/Nomi-CEu/Nomi-CEu/commit/4243cb9b562d690b181045105230a61c3417d86e))
* Add Note for Disabled In-World P2P Type Change ([#1499](https://github.com/Nomi-CEu/Nomi-CEu/pull/1499)) - @IntegerLimit ([`4243cb9`](https://github.com/Nomi-CEu/Nomi-CEu/commit/4243cb9b562d690b181045105230a61c3417d86e))
* Add Quest for Network Tool & Network Visualiser Tool ([#1499](https://github.com/Nomi-CEu/Nomi-CEu/pull/1499)) - @IntegerLimit ([`4243cb9`](https://github.com/Nomi-CEu/Nomi-CEu/commit/4243cb9b562d690b181045105230a61c3417d86e))
* Enriched Naquadah: Nomi Reactors -> Naquadah Reactors ([#1499](https://github.com/Nomi-CEu/Nomi-CEu/pull/1499)) - @IntegerLimit ([`4243cb9`](https://github.com/Nomi-CEu/Nomi-CEu/commit/4243cb9b562d690b181045105230a61c3417d86e))
* Fix 64k Fluid Storage Reporting it as the 'Largest' ([#1499](https://github.com/Nomi-CEu/Nomi-CEu/pull/1499)) - @IntegerLimit ([`4243cb9`](https://github.com/Nomi-CEu/Nomi-CEu/commit/4243cb9b562d690b181045105230a61c3417d86e))
* Gregicality Multiblocks: Large Assembler -> Large Assembling Factory ([#1499](https://github.com/Nomi-CEu/Nomi-CEu/pull/1499)) - @IntegerLimit ([`4243cb9`](https://github.com/Nomi-CEu/Nomi-CEu/commit/4243cb9b562d690b181045105230a61c3417d86e))
* Make Internal Ethanol Logic Quest Slient Completion ([#1499]()) - @IntegerLimit ([`4243cb9`](https://github.com/Nomi-CEu/Nomi-CEu/commit/4243cb9b562d690b181045105230a61c3417d86e))

### Hard Mode:
* Fix Icon for Signalum Quest ([#1499]()) - @IntegerLimit ([`4243cb9`](https://github.com/Nomi-CEu/Nomi-CEu/commit/4243cb9b562d690b181045105230a61c3417d86e))

## Mod Changes:
### Mod Updates:
* Had Enough Items: *v4.29.13 ⇥ v4.29.14* - @v3ect0rgames ([`2a43b11`](https://github.com/Nomi-CEu/Nomi-CEu/commit/2a43b11d3ed140b7314a59acfacc17f7fe5c110e))
* Nomi Labs: *v0.17.10 ⇥ v0.17.14* - @nomi-ceu-management[bot], @IntegerLimit ([`986d8a7`](https://github.com/Nomi-CEu/Nomi-CEu/commit/986d8a76484639a132de2a6a7beccb6415c62d5c), [`212df61`](https://github.com/Nomi-CEu/Nomi-CEu/commit/212df6108e328cb9f05ecd4336e6186935a9d8ed), [`31f268d`](https://github.com/Nomi-CEu/Nomi-CEu/commit/31f268dcf918fa840304a05396441e355f37642c), ...)


**Full Changelog**: [`1.7.6...1.7.7`](https://github.com/Nomi-CEu/Nomi-CEu/compare/1.7.6...1.7.7)
