# settings.ini

## usage
"#" is used to disable a line. Delete "#" at the beginning of a line to enable the option.

You need to have only one "location", "level", "mode", ...

You'll find [here](https://github.com/Efemache/Mercenaries-Farm-bot/wiki/Settings) the necessary information to configure [settings.ini](https://github.com/Efemache/Mercenaries-Farm-bot/wiki/Settings)

## [BotSettings] section
```monitor``` : 1 if you have only one monitor or if you want to use your first monitor

```Monitor Resolution``` : 1920x1080 is the only resolution supported for now (with Hearthstone in windowed mode)

```bot_speed``` : you can change it but it won't change a lot since I stopped to use this after a lot of code rework

```MouseSpeed``` : you can change the mouse speed. Don't put a low value like 0

```location``` : use the name of the Travel point ("The Barrens", "Felwood", ...)

```mode``` : "Normal" or "Heroic"

```level``` : put the level you want to start in the selected Bounty. When there is several levels with the same "name" (like "level 30"), you can check in the "file/1920x1080/levels" directory to find the right image for your level and use its name as a level like : 30b or 30c etc...

```GameDir``` : (⚠️ Mandatory) set your Hearthstone directory because the bot will check for a logfile in Heartstone\Logs directory to find which mercenaries are on your board during a battle

```WaitForEXP``` : the bot will wait "WaitForEXP" seconds during a battle (each turn). The battle will take longer (if not 0) and will give your more EXP for the Hearthstone reward track

```quitBeforeBossFight``` : "True" if you want to retire from the bounty just before the final boss (or False if you don't want). When you use the same level, there is a good chance that this bounty doesn't bring you coins that you will use (because your mercenaries are already maxed). So, instead, sometimes you prefer to quit the bounty because your coins rewards will be random and not for a specifi mercenary.

```stopAtStranger``` : "True" if you want the bot to stop when it finds Mysterious Stranger letting you decide which task to pick





# log.config

MFB uses Zone.log file (filled by Hearthstone during battle) to find your mercenaries on board.

To be filled, you need to add these lines in your log.config (probably ```C:\Users\YOURUSER\AppData\Local\Blizzard\Hearthstone\log.config```) : 

```
[Zone]
LogLevel=1
FilePrinting=true
ConsolePrinting=false
ScreenPrinting=false
```

If this file doesn't exist : 
1. Go to ```%LocalAppData%/Blizzard/Hearthstone``` (Paste that path in the run dialog - Win+R to open)
2. Copy [this file](https://github.com/Efemache/Mercenaries-Farm-bot/blob/dev2/tools/log.config) in this directory
3. Restart Hearthstone


## Linux users 

For me, ```log.config``` is here :

```drive_c/users/<your user>/Local Settings/Application Data/Blizzard/Hearthstone```





# combo.ini
This file is used to configure mercenaries' attacks. You need to edit it (with notepad for example).

"#" is used to disable a line. Delete "#" at the beginning of a line to enable the mercenary.

Each battle round is seperated by a ','.

"1" means "use the first ability"

"2" means "use the second ability"

"3" means "use the third ability"

"0" means "don't attack"

At the end of the line, the bot will go back at the beginning ("first round" ability then "second", ...).


For example : 

```
Deathwing=0,1,3
#Leeroy Jenkins=3
```
Deathwing :  
- won't attack on the first round
- will use first ability on the second round
- third ability on third round
- won't attack on fourth round
- etc...

Leeroy Jenkins is "disabled" (or "not configured") so the bot will use his first ability every time.