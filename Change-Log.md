# 2.0.8

## 8 Jan 2023
### Updated
* Migrated the talent system automation logic (Box of Many Things/Titanic Research) to a button next to the frame. (closes [#54](https://github.com/Saaappi/HelpMePlay/issues/54))
     * _**Author's Note**: This change is to match the way Dragonriding automation functions currently._
* The item check for equipping quest rewards over heirlooms now considers the effective item level.
     * _**Author's Note**: Rather than ignore slots simply because an heirloom is in the slot, the system is now more intelligent, and will replace heirloom items the player has outgrown. This logic is now also considered when selecting a reward. In other words, if a quest reward is in an heirloom slot it will now be considered if the player has outgrown the effective item level._
### Fixed
* Corrected the option referenced when determining whether to execute the Titanic Research automation.

## 7 Jan 2023
### Added
* Added the ability for the addon to equip loot from enemies.
     * _**Author's Note**: Players can choose whether or not to ignore the soulbind check._
### Updated
* Player talent automation should now print the talents learned without spamming the player's chat box.
     * _Added the talent icon to the output._
### Fixed
* Quest reward automation, both selection and equip, should now be functioning as intended.
* Fixed an issue with the Player Choice automation tripping an error in the Path of Ascension. (closes [#53](https://github.com/Saaappi/HelpMePlay/issues/53))
* Fixed an issue that caused the addon to run the BFA intro even if the player opted out.

## 5 Jan 2023
### Added
* Added a popup to each of the toggles for the UI buttons (e.g. Transmog) that offer to reload the UI for the player.
### Fixed
* Fixed a taint issue with the player talent system that would cause action buttons to break in combat.
* Fixed Anima Power automation since it was outdated by API changes. (closes [#48](https://github.com/Saaappi/HelpMePlay/issues/48))

## 30 Dec 2022
### Added
* New gossip to Bathoras in The Waking Shores, should the player decide to sprint ahead of the two orc NPCs.
* Lithragosa, in The Waking Shores, to the gossip automation. Automation will only be processed while the player is on the _[Dragon Glyphs and You](https://www.wowhead.com/quest=68798/)_ quest.
### Fixed
* Both ring, trinket, and weapon slots should be considered when deciding where to equip an item.
* Weapon quest rewards should now be chosen correctly.

## 29 Dec 2022
### Fixed
* Heirloom items are no longer replaced if the player is lower than level 60.

## 28 Dec 2022
### Fixed
* When Junker is initialized, it should now use HelpMePlayDB instead of HelpMePlayOptionsDB (the legacy options table.) (closes [#45](https://github.com/Saaappi/HelpMePlay/issues/45))

## 27 Dec 2022
### Updated
* Quest rewards taken when **Item Level** is the selected choice are now added to Junker automatically if Junker is enabled.
     * _**Author's Note**: This also applies when **Sell Price** is the selected option. This will conserve a small amount of disk space and reduce the overall size of the saved variables file when the player has opted out of the Junker subsystem._
### Removed
* Waypoint data that didn't pertain to leveling (e.g. Argent Tournament dailies).
### Fixed
* "Lateral upgrades", or items of the same item level the player has equipped, should no longer be auto equipped when chosen as a quest reward.
* Corrected an issue that caused the addon to misidentify quest rewards, classifying them as incorrect inventory types.
     * _**Author's Note**: For example, a staff would be interpreted as a bow. This caused the addon to select a staff in place of a bow for Beast Mastery/Marksmanship Hunters._

## 26 Dec 2022
### Updated
* Players will no longer listen to Veritistrasz's story and will instead opt to tell him he's busy.
### Fixed
* Setting a custom icon for quest mobs should now work as intended.
     * _**Author's Note**: This isn't broke in 2.0.7, but it's broke on a current iteration of the public-test branch that's in the testosphere._
* The **Show Quest Count** feature should no longer cause an error when it's disabled.
* Chromie in The Black Empire (during the Thaldraszus campaign) gossip should now be selected automatically.

## 23 Dec 2022
### Fixed
* Iyali's gossips should now be handled properly.

## 22 Dec 2022
### Updated
* The options menu has been reorganized. (closes [#37](https://github.com/Saaappi/HelpMePlay/issues/37))
* The **Show Quest Count** feature is no longer accessible while Kaliel's Tracker is enabled. (closes [#42](https://github.com/Saaappi/HelpMePlay/issues/42))
     * _This author is overriding the default frame name of the World Map. Bad bad bad._
### Removed
* Item quality is no longer taken into consideration for quest reward upgrades.
     * _This shouldn't be a problem for heirlooms since upgraded heirlooms should always be ahead of quest reward item level._
### Fixed
* Subtlety Rogue should now be able to use the talent automation without error.

## 21 Dec 2022
### Added
* When targeting players, there's a 50% chance you'll wave at them! (This is disabled by default.)
### Fixed
* Players below level 70 should now qualify for the full item level quest reward automation. (This includes the auto-equip functionality.) (closes [#36](https://github.com/Saaappi/HelpMePlay/issues/36))

## 20 Dec 2022
### Fixed
* The player should no longer be stuck in a gossip loop with Noriko the All-Remembering during (or after) the [_For The Love of Others_](https://www.wowhead.com/quest=66503) quest in The Azure Span. (_reported by Kraken Latte in Discord_)
* The merchant automation should more reliably purchase all 7 Frigidfish for the [_Can We Keep It?_](https://www.wowhead.com/quest=66223/) quest in The Azure Span. (closes [#41](https://github.com/Saaappi/HelpMePlay/issues/41))