# Built-in talent preset sources

Endgame reviewed November 28, 2026. All 27 Icy Veins Forever spec guides supply 45 builds across nine classes. The library includes 42 PvE and three World/PvP allocations. Feral has separate hybrid, bear tank, and cat damage presets. Beast Mastery, Marksmanship, and Elemental have World/PvP variants.

The refresh changes Balance Druid, Holy Paladin, Enhancement Shaman's solo and dungeon variant, and Affliction Warlock. Fury Warrior follows the updated point order with the same final ranks. Protection Warrior has separate raid and dungeon options. Each exported 51-point order was checked against the ranks displayed in its guide and against the spell IDs and rank limits in the nine current standalone calculators.

Leveling was reviewed November 16, 2026. The Balance Druid leveling preset was refreshed November 28 from its own 51-point export after the Balance tree revamp. The 27 leveling guides and 27 spec guides account for 72 total presets. The revised Balance exports use calculator revision `71139-3690ff24`. Other endgame calculator links use revisions 70755, 70888, 70938, and 70959. Installed-client verification remains pending.

Only game spell IDs, ordered point selections, source URLs and original short Suite labels/hints are shipped. No guide prose, artwork, scripts or calculator implementation is bundled. Leveling pages display a level-dependent prefix, so spell mappings were read from all calculator inputs and the complete 51-point schedule from the calculator link, rather than copying the currently visible ranks. PvE allocations were read at full size.

Each preset resolves every spell to one current node and entry, checks rank limits and validates the entire order against the tree requirements. Missing or ambiguous current identities reject the entire reference. If a build's spell IDs and ranks resolve but its requirements cannot be verified, the preview stays read-only. Leveling uses the guide's published point order. An endgame export can be reordered to satisfy prerequisites while preserving every final rank. Real talent purchases remain native and manual.

December 4 validation used build 71139 trait tables and hotfix-aware client data. All 72 presets passed with the addon's real resolver and validation rules. Fifteen endgame presets needed their point order reconstructed. The user confirmed all six Priest previews in game. [Zephras build 71139 data, CC BY 4.0](https://zephras.com/data/forever/enUS/talents/1.60.1.71139.json) · [In-game test results](testing.md#talent-preset-validation--december-4-2026)

On December 4, the audit compared spell IDs, final ranks, and point order from the live calculators on all 54 Icy Veins pages. The development build now includes all 27 leveling schedules and 47 endgame allocations. The five revised builds retain their preset IDs. The two new variants have new IDs.

| Icy Veins guide | December 4 update |
| --- | --- |
| [Fury Warrior leveling](https://www.icy-veins.com/wow-forever/fury-warrior-leveling) | Updated the 51-point schedule. |
| [Shadow Priest leveling](https://www.icy-veins.com/wow-forever/shadow-priest-leveling) | Updated the 51-point No Respec Path. The separate level-40 respec route requires two allocations and is outside the current planner's continuous schedule. |
| [Subtlety Rogue leveling](https://www.icy-veins.com/wow-forever/subtlety-rogue-leveling) | Updated the 51-point schedule. |
| [Survival Hunter leveling](https://www.icy-veins.com/wow-forever/survival-hunter-leveling) | Updated the 51-point schedule. |
| [Holy Paladin talents](https://www.icy-veins.com/wow-forever/holy-paladin-healer-pve-spec-builds-talents) | Updated the Light's Vigil allocation. |
| [Combat Rogue talents](https://www.icy-veins.com/wow-forever/combat-rogue-melee-dps-pve-spec-builds-talents#venom-combat) | Added Combat Venom PvE alongside the Strike and Dagger builds. |
| [Survival Hunter talents](https://www.icy-veins.com/wow-forever/survival-hunter-melee-dps-pve-spec-builds-talents#melee-weaving-hunter-build) | Added Survival Melee Weaving PvE alongside the three existing builds. |

The build 71139 fixture validates all 74 presets. Sixteen endgame exports use a reconstructed point order with the same final ranks. In-game confirmation covers the earlier Priest loading fix. The new allocations still need a native smoke test.

Existing per-class default specs remain the legacy reference when old character guide state has no preset ID. New guides and passive references retain the specific source/variant ID; removed or foreign IDs do not fall back to another spec. The source links below are also available in-game, offline, in each preview.

The Leveling Builds category contains the 27 point-by-point leveling schedules. The Endgame Builds category contains the 47 complete level-60 allocations, including PvE and World/PvP alternatives. Previews retain individual spec names and return to their matching category.

| Class | Spec | Leveling guide | Spec talent guide | Full-build variants |
| --- | --- | --- | --- | ---: |
| Druid | Balance | [Leveling](https://www.icy-veins.com/wow-forever/balance-druid-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/balance-druid-ranged-dps-pve-spec-builds-talents) | 1 |
| Druid | Feral | [Leveling](https://www.icy-veins.com/wow-forever/feral-druid-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/feral-druid-melee-dps-and-tank-pve-spec-builds-talents) | 3 |
| Druid | Restoration | [Leveling](https://www.icy-veins.com/wow-forever/restoration-druid-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/restoration-druid-healer-pve-spec-builds-talents) | 1 |
| Hunter | Beast Mastery | [Leveling](https://www.icy-veins.com/wow-forever/beast-mastery-hunter-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/beast-mastery-hunter-ranged-dps-pve-spec-builds-talents) | 2 |
| Hunter | Marksmanship | [Leveling](https://www.icy-veins.com/wow-forever/marksmanship-hunter-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/marksmanship-hunter-ranged-dps-pve-spec-builds-talents) | 3 |
| Hunter | Survival | [Leveling](https://www.icy-veins.com/wow-forever/survival-hunter-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/survival-hunter-melee-dps-pve-spec-builds-talents) | 4 |
| Mage | Arcane | [Leveling](https://www.icy-veins.com/wow-forever/arcane-mage-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/arcane-mage-ranged-dps-pve-spec-builds-talents) | 1 |
| Mage | Fire | [Leveling](https://www.icy-veins.com/wow-forever/fire-mage-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/fire-mage-ranged-dps-pve-spec-builds-talents) | 2 |
| Mage | Frost | [Leveling](https://www.icy-veins.com/wow-forever/frost-mage-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/frost-mage-ranged-dps-pve-spec-builds-talents) | 4 |
| Paladin | Holy | [Leveling](https://www.icy-veins.com/wow-forever/holy-paladin-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/holy-paladin-healer-pve-spec-builds-talents) | 1 |
| Paladin | Protection | [Leveling](https://www.icy-veins.com/wow-forever/protection-paladin-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/protection-paladin-tank-pve-spec-builds-talents) | 2 |
| Paladin | Retribution | [Leveling](https://www.icy-veins.com/wow-forever/retribution-paladin-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/retribution-paladin-melee-dps-pve-spec-builds-talents) | 2 |
| Priest | Discipline | [Leveling](https://www.icy-veins.com/wow-forever/discipline-priest-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/discipline-priest-healer-pve-spec-builds-talents) | 1 |
| Priest | Holy | [Leveling](https://www.icy-veins.com/wow-forever/holy-priest-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/holy-priest-healer-pve-spec-builds-talents) | 1 |
| Priest | Shadow | [Leveling](https://www.icy-veins.com/wow-forever/shadow-priest-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/shadow-priest-ranged-dps-pve-spec-builds-talents) | 1 |
| Rogue | Assassination | [Leveling](https://www.icy-veins.com/wow-forever/assassination-rogue-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/assassination-rogue-melee-dps-pve-spec-builds-talents) | 1 |
| Rogue | Combat | [Leveling](https://www.icy-veins.com/wow-forever/combat-rogue-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/combat-rogue-melee-dps-pve-spec-builds-talents) | 3 |
| Rogue | Subtlety | [Leveling](https://www.icy-veins.com/wow-forever/subtlety-rogue-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/subtlety-rogue-melee-dps-pve-spec-builds-talents) | 1 |
| Shaman | Elemental | [Leveling](https://www.icy-veins.com/wow-forever/elemental-shaman-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/elemental-shaman-ranged-dps-pve-spec-builds-talents) | 3 |
| Shaman | Enhancement | [Leveling](https://www.icy-veins.com/wow-forever/enhancement-shaman-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/enhancement-shaman-melee-dps-pve-spec-builds-talents) | 2 |
| Shaman | Restoration | [Leveling](https://www.icy-veins.com/wow-forever/restoration-shaman-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/restoration-shaman-healer-pve-spec-builds-talents) | 1 |
| Warlock | Affliction | [Leveling](https://www.icy-veins.com/wow-forever/affliction-warlock-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/affliction-warlock-ranged-dps-pve-spec-builds-talents) | 1 |
| Warlock | Demonology | [Leveling](https://www.icy-veins.com/wow-forever/demonology-warlock-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/demonology-warlock-ranged-dps-pve-spec-builds-talents) | 1 |
| Warlock | Destruction | [Leveling](https://www.icy-veins.com/wow-forever/destruction-warlock-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/destruction-warlock-ranged-dps-pve-spec-builds-talents) | 1 |
| Warrior | Arms | [Leveling](https://www.icy-veins.com/wow-forever/arms-warrior-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/arms-warrior-melee-dps-pve-spec-builds-talents) | 1 |
| Warrior | Fury | [Leveling](https://www.icy-veins.com/wow-forever/fury-warrior-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/fury-warrior-melee-dps-pve-spec-builds-talents) | 1 |
| Warrior | Protection | [Leveling](https://www.icy-veins.com/wow-forever/protection-warrior-leveling) | [Spec builds](https://www.icy-veins.com/wow-forever/protection-warrior-tank-pve-spec-builds-talents) | 2 |

The research caches `.cache/talent-presets-20261116/provenance.json` and `.cache/talent-endgame-20261128/facts.txt` record the inspected spell maps and exported orders. The addon ships the factual selections and source links in `TalentPlannerStarterData.lua`.
