MFB uses Zone.log file (filled by Hearthstone during battle) to find your mercenaries on board.

To be filled, you need to add a configuration in the "log.config" file.

Go to ```%LocalAppData%/Blizzard/Hearthstone``` (Paste that path in the run dialog - Win+R to open)

(probably ```C:\Users\YOURUSER\AppData\Local\Blizzard\Hearthstone\```)

# ```log.config``` exists
1. Add these lines in your log.config  : 
```
[Zone]
LogLevel=1
FilePrinting=true
ConsolePrinting=false
ScreenPrinting=false
```

2. Restart Hearthstone

# ```log.config``` doesn't exist

1. Copy [this file](https://github.com/Efemache/Mercenaries-Farm-bot/blob/dev2/tools/log.config) in this directory
2. Restart Hearthstone

# Linux users 

For me, ```log.config``` is here :

```\<Heathstone wine directory\>/drive_c/users/\<user\>/Local Settings/Application Data/Blizzard/Hearthstone```
