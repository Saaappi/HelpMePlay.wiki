What's available on the [Public Test](https://github.com/Saaappi/HelpMePlay/tree/public-test) branch:

## New

### Acknowledgments
* Added an **Acknowledgments** section to the options menu.

     **Author's Note**: _Players who provide valuable feedback and show an interest in the improvement of the addon may just find themselves here one day._

### Flight Paths
* Added a taxi route between Brill, Tirisfal Glades and Forsaken High Command, Silverpine Forest for players between levels 10 and 11.

### Gossip
* Added support for Nazgrim in Orgrimmar.

     **Author's Note**: _Horde players can now use automation to opt in or out of The Maw._
* Added support for the quest NPCs during The Maw introduction.
* Added support for the quest NPCs during the Demon Hunter starting experience.
* Added support for the quest NPCs during the Evoker starting experience.

### Quest Mobs
* Added a position dropdown so the player can select where the icon should be drawn to the nameplate.
* Added two sliders, one for the icon's X-Offset and the other for the Y-Offset.

### Threads of Fate
* Added support for Fatescribe Roh-Tahl for players at level 60.

### UI
* Added a tooltip to the **Open Issue** button in the options menu.
* Changed the holiday flavor text and added special item tooltips in the options menu.

## Removed

### UI
* Removed the **Calculate** button from the Professions frame.

     **Author's Note**: _Blizzard removed a few critical functions and now the button won't work._

## Updates, Changes, and Fixes

### Flight Paths
* Fixed an issue that prevented the addon from taking the flight path to Thunder Totem while on "The High Chieftain".

### Garrisons
* Fixed an issue with Garrison automation that caused it not to plot the Barracks.

### Gossip
* Re-enabled the gossip automation on all remaining maps for both factions.

### Junker
* Fixed an issue that caused an error to be thrown when hovering over items.

     **Author's Note**: _This is in response to changes made by Blizzard for tooltips._
* Fixed an issue after the Nov. 15th patch that caused Junker to sell only 1 item per transaction.

### Quest Mobs
* Players can now choose between the Default icon or their own icon.

     **Author's Note**: _For those of you that enjoy Dadgar, choose Custom then enter **quest_khadgar** in the text field. You can also prefix the icon name with a **#** to use the name of an Atlas instead._

### Quest Rewards
* Item Level

     * Only rewards of the same category as what the player has equipped will now be considered for selection. (e.g. A crossbow would be selected over a staff for a hunter with a bow equipped.)
     * Rings and trinkets that fill an empty slot will now take precedence over other upgrades.

### UI
* Fixed an issue with the dungeon queue button tooltip not showing correctly.
* Fixed an issue that prevented the Transmog button from showing when ElvUI is loaded. ([#15](https://github.com/Saaappi/HelpMePlay/issues/15))
* Tidied and resorted the keybinds.

### Zone Selection
* Fixed an issue that caused the value of this option to reset every time the player logged into a character of the opposing faction.

     **Author's Note**: _The addon will now remember that you want Tiragarde Sound when playing an alliance character and Nazmir when playing a horde character._
