What's available on the [Public Test](https://github.com/Saaappi/HelpMePlay/tree/public-test) branch:

### Additions
1. Added support for the Transmog button when AdiBags, ArkInventory, or Bagnon is enabled.
1. Added Collapse and Expand buttons in the trade skill UI.

### Changes
1. The **ignore** command will now require the player to supply a subcommand (npc, quest) for use. Players can now supply a quest ID to ignore (e.g. '53437' for _The MOTHERLODE!!: Raw Deal_).

     _Players can still use the ignore command to blacklist an NPC while targeting them. It will require them, however, to supply the 'npc' subcommand. `/hmp ignore npc` while targeting the NPC they wish to ignore._
1. Changed the size and position of the Transmog button when using the default inventory frames.
1. Moved the reagent calculation to a button in the trade skill window.

     _Given the logic was moved to a button, both the Calculate command and keybind have been removed._

### Fixed
1. The Transmog functionality found its roots in the world and should be far more reliable.

     _Blizzard enjoyed returning no information regarding the appearance of items. I believe I've worked in a solution to that problem in this release._
1. Profession reagent calculation should now be more reliable, self-sufficient, and should now support all production professions with appearances to collect.

### Removed
1. Removed the Logging check button under the General tab.

     _As a result, the addon will now output information with no option to disable it. I'll do an eyeball over the code over the next few releases to find any output that isn't necessary, if needed._
1. Removed the Transmog command.
1. Removed the Calculate command and keybind.