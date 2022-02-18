# News & Changes

## What I'm working on ?
* find and fix bugs because I need clean code to go further
* multi-language (avoid to retake all screenshots/images) [in progress]
* "task completed" image detection after a battle
* ~~a tool to help people find the threshold for images matches (screenshot vs objectImages)~~ ✓
* ~~a little trick to win more EXP in battle~~ ✓ 2021/11/30 (WaitForEXP in settings.ini)
* ~~set "threshold" by image and outside the main.py (so everybody can touch it if necessary)~~ ✓
* ~~better "lost" detection to go back to levels (if you win coins after a loose, the bot wait)~~ ✓ 2021/12/04

## last "main" version 

02/12/2021 : new version ([0.3.0](https://github.com/Efemache/Mercenaries-Farm-bot/pull/17)) with lot of improvements

01/12/2021 : update to support Hearthstone 22.0 patch

## "dev" branch version

18/02/2022 : 
* the bot works with Hearthstone 22.4 patch
* new mercenaries added in conf files (Xuen, Niuzao and Yu'lon) / previous mercenaries was allready present in a previous update (22.4 patch was already working)
* new feature : in settings.ini you can use "quitBeforeBossFight" to retire from a bounty just before the boss battle. It will give a consolation rewards of random coins instead of the preset ones for a specific adventure (that you eventually already have)
* new feature : neutral minion can attack if there are in conf/combo.ini (line Void Consumer or Water Elemental). If you have one who doesn't attack, you only have to add it in this file
* bot can get out from a level selection if it doesn't detect the level it's looking for (even if there is several pages)
* Blackrock Mountain (in Normal mode) support added
* can configure attacks for each mercenary (in conf/combo.ini)
* [BUG] a bug exists with the bomb/spud (when it leave the side of your board) => mercs on your board are not well detected for one turn