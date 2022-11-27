What's available on the [Public Test](https://github.com/Saaappi/HelpMePlay/tree/public-test) branch:

## New

### Gossip
* Added gossips for the _Dragonflight_ introduction quests (Alliance only).

## Removed

## Updates, Changes, and Fixes

### Chromie Time
* _Shadowlands_ is now an option. ([#18](https://github.com/Saaappi/HelpMePlay/issues/18))

### Gossip
* The player will now need to use the "Battle for Azeroth" toggle under **Quests** in the Options to either do or skip the BFA introduction experience, similar to The Maw. ([#25](https://github.com/Saaappi/HelpMePlay/issues/25))

### Junker
* The Junker subsystem should no longer attempt to scan tooltips when it's disabled. ([#24](https://github.com/Saaappi/HelpMePlay/issues/24))
* Fixed an issue that caused the Junker subsystem to throw an error when hovering on items. ([#24](https://github.com/Saaappi/HelpMePlay/issues/24))

### Quest Mobs
* Updated the min and max values of the X and Y offsets.

     **Author's Note**: _The new values are -30 and 30, respectively (up from -20 and 20)._

### Quest Rewards
* Fixed an issue that caused the automation to halt when only Artifact Relics were rewarded.
* Fixed an issue that prevented rewards from being chosen by sell price. ([#17](https://github.com/Saaappi/HelpMePlay/issues/17))

### Transmog
* Updated a few API calls to the Container API to address deprecations since 10.0.2. ([#28](https://github.com/Saaappi/HelpMePlay/issues/28))

### UI
* Fixed a UI taint issue.

     **Author's Note**: _As a result of this fix, the addon will no longer automatically clear quest popups. (e.g. [The Warden's Signet](https://www.wowhead.com/quest=38711/the-wardens-signet))_

### README
* Updated the README with instructions on using custom icons for the **Quest Mobs** feature.