# Configuration 
## how-to choose travelpoint/bounty/level ?

You need to configure your [conf/user/settings.ini](https://github.com/Efemache/Mercenaries-Farm-bot/wiki/Settings#settingsini)


## how-to configure mercenaries attacks ?

You need to edit your [conf/user/combo.ini](https://github.com/Efemache/Mercenaries-Farm-bot/wiki/Settings#comboini)

## how-to change the group's name (default: Botwork) ?

Create your own screenshot (in-game, on "Choose a Party" screen) and put it in MFB directory :
`conf/user/buttons/group_name.png`

# Starting the bot
## AHK Not Installed
It's not a problem. AHK was used in previous versions and we keep it for our firsts users.

For new Windows users, MFB installs win32gui.


## error message "'pip' is not recognized as an internal or external command, operable program or batch file."

During Python installation, you need to select "Add Python [...] to PATH" as you can see below.
![Python Add PATH](https://user-images.githubusercontent.com/56414438/159332697-ed9249b2-ee82-442f-9c58-6bd72da4244f.png)

It's better to disable the long path limitation too.

## error : Settings file is missing section 'BotSettings'

Copy the
`conf/user/settings.sample.ini` into 
`conf/user/settings.ini`


Read the [settings wiki page](https://github.com/Efemache/Mercenaries-Farm-bot/wiki/Settings#settingsini) to configure user parameters and don’t forget to set the mandatory settings.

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

# After Battle
## The bot doesn’t choose a Treasure
Your logs probably look like this:
```
05-05-2022 12:23:44 [INFO    ] image_utils : Found UI_elements/win.png ( 0.85 ) 956 419
05-05-2022 12:23:44 [DEBUG   ] log_board : Closing logfile: [...]/Program Files (x86)/Hearthstone/Logs/Zone.log
05-05-2022 12:23:44 [DEBUG   ] encounter : [ SETH - END]
05-05-2022 12:23:44 [INFO    ] main : Loop
05-05-2022 12:23:46 [INFO    ] image_utils : Looked for buttons/join_button.png ( 0.85 )
```
It happens (on purpose) when you launch the bot at the beginning of an already started battle.

It’s a needed feature if you don’t want the bot to choose itself a path (on encounter map) after a battle.

# Features
## Season Pass / Reward Track
Yes, this feature is already available; the bot can wait to maximize XP earning.

Read info in [settings.ini](https://github.com/Efemache/Mercenaries-Farm-bot/wiki/Settings#botsettings-section)


# Dev 
## How-to participate
1) Fork the repo on GitHub and create a branch based on `dev2` branch
2) Push to your own repo on Github (in your new branch)
3) Make a "Pull Request" in `dev2` => you'll find easily how-to do it on your repo (Github shows you a diff with the original repo and propose to make a PR)
4) I read and accept your code (in `dev2`)
5) After some testing (with others code), and when the bot is stable enough, I push to `main`