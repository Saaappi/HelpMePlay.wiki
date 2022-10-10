What's available on the [Public Test](https://github.com/Saaappi/HelpMePlay/tree/public-test) branch:

### New
* Added a button to the Soulbind frame. Clicking this button will allow HelpMePlay to assign a soulbind and its conduits.

     **Author's Note**: _If the button is greyed out, then your class or specialization is unsupported. Support for classes will be rolled out over multiple releases._


* Added a new option to the Quests section, allowing the player to opt in or out of The Maw.

### Fixed
* The addon should no longer accept all 4 zone quests from Tal-Inara in Oribos.
* Chromie's favor has been restored! The automation should once again choose the player's desired Chromie Time option.
* Fixed an issue that prevented the Garrison Architect and Mission table automations from working properly.
* Fixed an issue that allowed blacklisted items to be vendored by Junker.

### Backend
* Backend improvements to the Dialog automation.

     **Author's Note**: _Dialogs added by players won't automatically convert to the new format. As such, the database holding all player-submitted dialogs will be wiped upon upgrading to this release_.

* Backend improvements to the Merchant automation.
* Restored the functionality for the addon to ignore quests on its own.