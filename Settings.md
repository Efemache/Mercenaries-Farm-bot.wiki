# settings.ini (conf/user/settings.ini)

## creation
Copy `conf/user/settings.sample.ini` to `conf/user/settings.ini`

⚠️ Set, at least, `GameDir` to your Heartstone installation directory.

## usage
`#` is used to disable a line. Delete `#` at the beginning of a line to enable the option.

You need to have **only one** `location`, `level`, `mode`, ...


## [BotSettings] section
```monitor``` : ```1``` if you have only one monitor or if you want to use your first monitor. Change this number to use another monitor.

```Monitor Resolution``` : ```1920x1080``` is the only resolution supported for now

~~```bot_speed``` : if you change it, some bot actions will be slower/faster~~ (disabled since july 25, 2022 because it wasn't really working)

```MouseSpeed``` : you can change the mouse speed. Don't put a low value like ```0```

```location``` : use the name of the Travel point (```The Barrens```, ```Felwood```, ```Blackrock```, ...)

```mode``` : ```Normal``` or ```Heroic```

```level``` : put the level you want to start in the selected Bounty. When there is several levels with the same difficulty level (like ```30```), you can check in the "file/1920x1080/levels" directory to find the right image for your level and use its name as a level like : ```30b``` or ```30c``` etc...

```GameDir``` : (⚠️ Mandatory) set your Hearthstone installation directory because the bot will check for a logfile in Heartstone\Logs directory to find which mercenaries are on your board during a battle. For Windows users, it should be something like this ```C:\Program Files (x86)\Hearthstone```

```WaitForEXP``` : the bot will wait "WaitForEXP" seconds during a battle. The battle will take longer (if not ```0```) and will give your more XP for the Hearthstone reward track

`quitBeforeBossFight`:  (`False` by default) (⚠️ don't set `stopAtBossFight` and `quitBeforeBossFight` to `True` together) 
Set it to `True` if you want to quit the bounty just before the final boss. When you always select the same level bounty, there is a good chance that it doesn't bring you coins that you will use (because your mercenaries are already maxed). Sometimes you prefer to quit the bounty because your coins rewards will be random and not for a specific mercenary.

`stopAtBossFight`: (`False` by default) (⚠️ don't set `stopAtBossFight` and `quitBeforeBossFight` to `True` together) 
Set it to `True` if you want the bot to stop before the final boss (so, you can do it yourself for example). 

`stopAtStranger` : `True` if you want the bot to stop when it finds Mysterious Stranger letting you decide which task to pick. Default : ```False```

`preferprotector`: (`False` by default)
Set it to `True` will make the bot prioritize Protector (red) battle when it has a choice beetween 2 battles.

`preferfighter`: (`False` by default)
Set it to `True` will make the bot prioritize Fighter (green) battle when it has a choice beetween 2 battles.

`prefercaster`: (`False` by default)
Set it to `True` will make the bot prioritize Caster (blue) battle when it has a choice beetween 2 battles.

`notificationURL`: use the URL you want to notify when the bot stops. For example, use [ifttt](https://ifttt.com/) to create the webhook notification. 
When the bot stops it will send the POST HTTP request to the webhook URL with the message body.

# log.config

MFB uses `Zone.log` file (filled by Hearthstone during battle) to find your mercenaries on board.

Let's open or create log.config file with the correct info. Its default location is:
* Win 7-10 / WINE: ```USER\AppData\Local\Blizzard\Hearthstone\```  (Paste ```%LocalAppData%/Blizzard/Hearthstone``` in the run dialog - Win+R to open)
* Win XP / WINE: ```USER\Local Settings\Application Data\Blizzard\Hearthstone\```
* Mac: ```~/Library/Preferences/Blizzard/Hearthstone/```

To be filled, you need to add these lines in your log.config : 
```
[Zone]
LogLevel=1
FilePrinting=true
ConsolePrinting=false
ScreenPrinting=false
```

If this file doesn't exist : 
1. Go to its default location (as explained above)
2. Copy [this file](https://github.com/Efemache/Mercenaries-Farm-bot/blob/main/tools/log.config) in the previous directory
3. Restart Hearthstone



# combo.ini
This file is used to configure mercenaries' attacks. You need to edit it (with notepad for example).

`#` is used to disable a line. Delete `#` at the beginning of a line to enable the mercenary.

Each battle round is seperated by a `,`.

`1` means "use the first ability"

`2` means "use the second ability"

`3` means "use the third ability"

`0` means "don't attack"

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
- will use first ability on the fifth round
- etc...

Leeroy Jenkins is "disabled" (or "not configured") so the bot will use his first ability every time.

## Choose One ability
To choose the card after a "Choose One" ability, use `:chooseone=2` to select the second card. Here, find an example: 
```
Balinda Stonehearth=1,3:chooseone=2,2
```
On the second turn, Balinda will use the third (`3`) ability, which is a "choose one" ability, requiring to make a choice between 2 cards. In this example above, Balinda will choose the second card (`:chooseone=2`).

On third turn , Balinda will use the second (`2`) ability (`,` is the separator).
On fourth turn, the bot start from the beginning (start of the line), so Balinda will use the first (`1`) ability

Example of mercenaries supporting it : `Balinda, Cho, Long'Xin, Malfurion, Murky, Rexxar, Scabbs, Kazakus`