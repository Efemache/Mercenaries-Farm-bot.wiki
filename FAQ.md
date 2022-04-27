# Configuration 
## how-to choose travelpoint/bounty/level ?

You need to configure your [conf/user/settings.ini](https://github.com/Efemache/Mercenaries-Farm-bot/wiki/Settings#settingsini)


## how to configure mercenaries attacks ?

You need to edit your [conf/user/combo.ini](https://github.com/Efemache/Mercenaries-Farm-bot/wiki/Settings#comboini)

# Starting the bot
## error message "'pip' is not recognized as an internal or external command, operable program or batch file."

During Python installation, you need to select "Add Python [...] to PATH" as you can see below.
![Python Add PATH](https://user-images.githubusercontent.com/56414438/159332697-ed9249b2-ee82-442f-9c58-6bd72da4244f.png)

It's better to disable the long path limitation too.

## the bot doesn't click on "mercenary" menu (or on "Play" button or on bounty or level or ...)
Only English lang (in Hearthstone) is supported 

The bot uses image (in files/1920x1080/) to find where to click in Hearthstone window. The sizes of your screen need to be quite similar.

If there is too much differences, the bot won't find where to click. That's why you need to have : 
- a 1920x1080 screen resolution AND a fullscreen Hearthstone in 1920x1080 resolution
or
- a higher monitor resolution AND Hearthstone windowed mode in 1920x1080 resolution


# During Battle
## Mercenaries don't attack
Zone.log (Heartsthone log file) is probably not filled during battle.

Read [these instructions](https://github.com/Efemache/Mercenaries-Farm-bot/wiki/Settings#logconfig) to solve the problem

# Dev 
## How-to participate
Fork the "dev2" branch.

It's better to tell me what you're going to do (so I don't push too much code, at first, if you're doing a lot of modifications).

Send me a pull request / merge resquest on "dev2" branch. After merging it with probably some other new code and some tests, I'll merge it in "main" branch.