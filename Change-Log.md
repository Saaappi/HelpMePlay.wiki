# 2.0.7

## 19 Dec 2022
### Added
* Implemented **Mistweaver Monk** talents.
* Implemented **Windwalker Monk** talents.
* Implemented **Assassination Rogue** talents.
* Implemented **Outlaw Rogue** talents.
* Implemented **Subtlety Rogue** talents.
* Table file for Priest talents.
     * **Discipline** implemented.
     * **Holy** implemented.
     * **Shadow** implemented.
* Table file for Shaman talents.
     * **Elemental** implemented.
     * **Enhancement** implemented.
     * **Restoration** implemented.
* Table file for Warlock talents.
     * **Affliction** implemented.
     * **Demonology** implemented.
     * **Destruction** implemented.

## 18 Dec 2022
### Added
* Table file for Death Knight talents.
     * **Blood** implemented.
     * **Frost** implemented.
     * **Unholy** implemented.
* Table file for Evoker talents.
     * **Devastation** implemented.
     * **Preservation** implemented.
* Table file for Hunter talents.
     * **Beast Mastery** implemented.
     * **Marksmanship** implemented.
     * **Survival** implemented.
* Table file for Mage talents.
     * **Arcane** implemented.
     * **Fire** implemented.
     * **Frost** implemented.
* Table file for Monk talents.
     * **Brewmaster** implemented.
* Table file for Rogue talents.
### Removed
* The festive text was pulled from the options menu. It didn't feel like it fit in with the theme of the addon.

## 17 Dec 2022
### Added
* Table file for Demon Hunter talents.
     * **Havoc** implemented.
     * **Vengeance** implemented.
* Table file for Druid talents.
     * **Balance** implemented.
     * **Feral** implemented.
     * **Guardian** implemented.
     * **Restoration** implemented.
* Table file for Paladin talents.
     * **Holy** implemented.
     * **Protection** implemented.
     * **Retribution** implemented.
### Updated
* The `traits` command now outputs player talent information in both alphabetical order and Lua tabular format.

## 16 Dec 2022
### Added
* Players can now enable a button in the Dragonriding interface to use to learn all possible traits for their Dragonriding skill.
### Updated
* A talent point check now exists on the Learn button in the talent UI. Nothing should happen if the player doesn't have any unspent talent points.
* The `traits` command will now create an editbox with the node ID, entry ID, and spell's name in numerical order (by node ID).
* The Dragonriding "Learn" button now pushes a popup for confirmation before taking action.
### Removed
* The Covenants/Soulbinds table and all corresponding automation.

## 15 Dec 2022
### Updated
* The MAX_PLAYER_LEVEL constant is now 70 (up from 60).
* A level check to the AddQuestWatch call made on QUEST_ACCEPTED.
* Merged several smaller table files into one called `MainDB`.
### Fixed
* The gossip automation should now work in The Black Empire during the quest chain in Thaldraszus.
### Removed
* The Cyphers of the First Ones automation has been decommissioned.
* The Bridled Shadehounds in The Maw are no longer supported under the Vehicle automation.
* The `IconDB` table file since its tables weren't in use.

## 14 Dec 2022
### Updated
* Renamed the `dialog` command to `gossip`.
     * The README now reflects this change.
### Fixed
* The `gossip` (previously `dialog`) command should now be able to add new gossips by their provided index. (e.g. `/hmp gossip 1` should add the first gossip in the list)

## 13 Dec 2022
### Added
* Zone selection automation is now supported for the Dragon Isles.
* Missing gossips in The Waking Shores.
### Updated
* The zone names for **Battle for Azeroth** and **Shadowlands** now rely on an API call for their name instead of a localized string. This will make the names recognizable on all clients.
* The `quest.obj.complete` and `quest.obj.notComplete` gossip conditions can now support multiple quests and objectives.
     * These conditions can also now be paired with other quest-related gossip conditions.
### Removed
* The `hidden` flag on the festive text in the options has been removed.

## 12 Dec 2022
### Updated
* The **Battle for Azeroth** expansion intro toggle is now a faction-specific toggle. (This means the toggle will need to be checked or left unchecked on each faction.)
* The tooltip for the **Battle for Azeroth** expansion intro toggle now reflects the new faction-specific behavior.
### Removed
* Removed the Shadowlands Wormhole from the Gossip automation.

## 10 Dec 2022
### Added
* Gossips in Valdrakken.

## 9 Dec 2022
### Added
* **Show Quest Count** option to display the number of quests out of ~25~ 35 in the player's quest log.
* Gossips in Thaldraszus.
* Gossips in Valdrakken.
### Updated
* The talent button now reads "Learn", instead of being a green up arrow from the Garrison UI.
* Shifted the talent button's position in the talent frame.
* Increased the quest log cap text to 35 (up from 25).
### Fixed
* Fixed a problem with the **Show Quest Count** logic that caused the number of quests to stack when a player either accepted, completed, or abandoned quests.
* Fixed the Transmog button not learning unknown appearances. The problem was what was once harvesting an item link was now returning something else. (closes [#35](https://github.com/Saaappi/HelpMePlay/issues/35))

## 8 Dec 2022
### Added
* Gossips in The Azure Span.

## 7 Dec 2022
### Added
* Gossips in The Azure Span.
### Updated
* The Merchant automation is now capable of purchasing the exact quantity of a quest item from merchants.

## 4 Dec 2022
### Added
* Gossips in The Azure Span.

## 3 Dec 2022
### Added
* Finalized the gossips in the Ohn'ahran Plains.
### Fixed
* The shorthand notation for the `ignore` command. (e.g. `/hmp ignore npc`)

## 2 Dec 2022
### Added
* Finalized the gossips in The Waking Shores.
* Gossips in the Ohn'ahran Plains.
### Updated
* The output for gossips while playing in Developer Mode to show the gossip text in the chat frame instead of the index. (The indices weren't aligning with the gossips in the UI frame.)

## 1 Dec 2022
### Added
* Gossips in The Waking Shores.

## 30 Nov 2022
### Added
* The `trait` command, which is used to dump talent information for the current class and spec. (Accessible only in Developer Mode.)
* Support for auto-learning talents.
### Removed
* The War Resource database. (This was a QoL feature that isn't necessary.)

## 28 Nov 2022
### Updated
* Increased the max level for War Mode automation to 60 (up from 50).
* Increased the addon version to 2.0.7 (up from 2.0.6).