# Configuration 
## settings.ini
"#" is used to disable a line. Delete "#" at the beginning of a line to enable the option.

You need to have only one "location", "level", "mode", ...

You'll find [here](https://github.com/Efemache/Mercenaries-Farm-bot/wiki/Settings) the necessary information to configure [settings.ini](https://github.com/Efemache/Mercenaries-Farm-bot/wiki/Settings)


## how to configure mercenaries attacks (conf/combo.ini)
conf/combo.ini file is used to configure mercenaries' attacks. You need to edit it (with notepad for example).

";" is used to disable a line. Delete ";" at the beginning of a line to enable the mercenary.

Each battle round is seperated by a ','.

"1" means "use the first ability"

"2" means "use the second ability"

"3" means "use the third ability"

"0" means "don't attack"

At the end of the line, the bot will go back at the beginning ("first round" ability then "second", ...).


For example : 

```
Deathwing=0,1,3
;Leeroy Jenkins=3
```
Deathwing :  
- won't attack on the first round
- will use first ability on the second round
- third ability on third round
- won't attack on fourth round
- etc...

Leeroy Jenkins is "disabled" (or "not configured") so the bot will use his first ability every time.

# Starting the bot
## error message "'pip' is not recognized as an internal or external command, operable program or batch file."

During Python installation, you need to select "Add Python [...] to PATH" as you can see below.
![Python Add PATH](https://user-images.githubusercontent.com/56414438/159332697-ed9249b2-ee82-442f-9c58-6bd72da4244f.png)

It's better to disable the long path limitation too.

## the bot doesn't click on "mercenary" menu (or on "Play" button or on bounty or level or ...)
Only English lang (in Hearthstone) is supported 

The bot uses image (in files/1920x1080/) to find where to click in Hearthstone window. The sizes of your screen need to be quite similar.

If there is too much differences, the bot won't find where to click. That's why you need to have : 
- a 1920 screen resolution
- Hearthstone in a 1920 resolution
- Hearthstone in windowed mode
- let your taskbar visible

It's related to the first person who took screenshots for the bot; he did it with a 1920 screen resolution but with HS in windowed mode, so it's not a true 1920x1080. You need to have a Hearthstone window size similar to screenshot size used for the bot.

# During Battle
## Mercenaries don't attack
Zone.log (Heartsthone log file) is probably not filled during battle.

Add these lines in your log.config (C:\Users\YOURUSER\AppData\Local\Blizzard\Hearthstone\log.config) : 

```
[Zone]
LogLevel=1
FilePrinting=true
ConsolePrinting=false
ScreenPrinting=false
```

If this file doesn't exist : 
1. Go to %LocalAppData%/Blizzard/Hearthstone (Paste that path in the run dialog - Win+R to open)
2. Copy [this file](https://github.com/Efemache/Mercenaries-Farm-bot/blob/dev2/tools/log.config) in this directory
3. Restart Hearthstone

# Dev 
## How-to participate
Fork the "dev2" branch.

It's better to tell me what you're going to do (so I don't push too much code, at first, if you're doing a lot of modifications).

Send me a pull request / merge resquest on "dev2" branch. After testing it and merging - with eventually new code - I'll merge it in "main" branch.