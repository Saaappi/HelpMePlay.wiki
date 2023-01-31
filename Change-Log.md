# 2.0.10

## 30 Jan 2023
### Fixed
* Upgrades for empty inventory slots should now be equipped.
* HelpMePlay should no longer attempt to equip bags.

## 29 Jan 2023
### Added
* Added a new section to the options called `Sounds`.
     * _Players can submit sound kit IDs to the addon, reload, and then those sounds are muted._
### Updated
* Weapon quest rewards are no longer chosen automatically.
     * _If the player wants to swap from Single-Minded Fury to Titan's Grip as a Fury Warrior, that wouldn't be possible given the nature of the existing automation. Rather than redesign the system, I've decided to leave weapon decisions in the hands of the player. All other reward types will continue to be handled normally._
* Gossip automation can now be paused by holding the SHIFT key.

## 28 Jan 2023
### Added
* Re-added talent support for healer specializations.
### Updated
* Massive overhaul to the player talent system such that export strings from third-party sites (e.g. Wowhead) can now be parsed directly.
     * _This drastically reduces the amount of time it takes for me to keep these talent trees updated after a patch release._
* Updated remaining class leveling talents for Patch 10.0.5.

## 27 Jan 2023
### Added
* Added a new rarity option to Junker called `Preserve Transmog`.
     * _If selected, Junker won't sell dressable items to a merchant. This rarity option isn't a "smart" option, meaning it will refuse to sell a dressable item even if you know the appearance._
     * _This setting and `Soulbound Mode` are mutually exclusive. If Preserve Transmog is selected in the Rarity menu, then Soulbound Mode is disabled (if enabled). If Soulbound Mode is checked, then the Rarity option is set to Poor._
     * _Preserve Transmog will behave as if the player has chosen Poor as their Rarity filter._
### Updated
* Updated Windwalker Monk leveling talents for Patch 10.0.5.

## 26 Jan 2023
### Added
* HelpMePlay will now automatically dismount the player when targeting Kee-La on Exile's Reach.
     * _This should only affect the player when targeting the version of Kee-La to meditate for the quest. If mounted, the player won't get quest credit._
### Updated
* Re-enabled the talent automation system.
* Updated Arcane Mage leveling talents for Patch 10.0.5.
* Updated Shadow Priest leveling talents for Patch 10.0.5.
* Updated Subtlety Rogue leveling talents for Patch 10.0.5.