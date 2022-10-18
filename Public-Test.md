What's available on the [Public Test](https://github.com/Saaappi/HelpMePlay/tree/public-test) branch:

### New
* Added a button to the Soulbind frame. Clicking this button will allow HelpMePlay to assign a soulbind and its conduits.

     **Author's Note**: _If the button is greyed out, then your class or specialization is unsupported. Support for classes will be rolled out over multiple releases._


* Added a new option to the Quests section, allowing the player to opt in or out of The Maw.
* Added a new option to the Features section, **Ready Checks**, allowing the addon to automatically reply to ready checks.
* Added a new option to the Features section, **Flight Paths**, allowing the addon to automatically take flight paths conditionally.

     **Author's Note**: _Not all flight paths will be supported. These will be added over the next couple releases._

### Changed
* Renamed the Dialog option to Gossip.

### Fixed
* Fixed an issue that caused the addon to accept all 4 zone quests from Tal-Inara in Oribos.
* Fixed an issue that caused the addon not to select the desired Chromie Time expansion.
* Fixed an issue that prevented the Garrison Architect and Mission Table automations from working properly.
* Fixed an issue that allowed blacklisted items to be vendored by Junker.
* Fixed an issue that caused the addon not to equip unknown items to learn their transmog.
* Fixed an issue that prevented the addon from selecting a covenant on a boosted character.
* Fixed an issue that allowed _The MOTHERLODE!!: Raw Deal_ to be accepted.

### Backend
* Backend improvements to the Gossip automation.

     **Author's Note**: _Gossips added by players won't automatically convert to the new format. As such, the database holding all player-submitted gossips will be wiped upon upgrading to this release_.

* Backend improvements to the Merchant automation.
* Updated icons in the Options menu.