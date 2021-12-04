# News & Changes

## What I'm working on ?
* find and fix bugs because I need clean code to go further
* ~~alpha images, necessary step to support :~~ ✓ 2021/11/30
    * multi-language (avoid to retake all screenshots/images)
    * "task completed" image detection after a battle
* ~~a tool to help people find the threshold for images matches (screenshot vs objectImages)~~ ✓
* ~~a little trick to win more EXP in battle~~ ✓ 2021/11/30 (WaitForEXP in settings.ini)
* set "threshold" by image and outside the main.py (so everybody can touch it if necessary) [in progress]
* ~~better "lost" detection to go back to levels (if you win coins after a loose, the bot wait)~~ ✓ 2021/12/04

## last "main" version 

02/12/2021 : new version ([0.3.0](https://github.com/Efemache/Mercenaries-Farm-bot/pull/17)) with lot of improvements

01/12/2021 : update to support Hearthstone 22.0 patch

## previous "main" version 

* new image pushed (missing from the previous commit)
* the bot detects following screen to start at any point :
    * Hearthstone game menu (with 'Hearthstone', 'Mercenaries', ...)
    * Mercenaries menu
    * Travel point (to select "The Barrens", etc...)
    * Level selection 
    * Mercenaries group selection
    * On the road / Encounter, if the "Play" button is available (didn't try with others buttons like "Visit", "Pick Up", ...).

The bot can't resume a battle, but I would like it to be able to, so maybe in a next release.