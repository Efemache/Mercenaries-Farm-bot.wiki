# log.config

MFB use the Zone.log file (filled by Hearthstone during battle) to find your mercenaries on board.
To be filled, you need to add a configuration in the "log.config" file.

1. Go to %LocalAppData%/Blizzard/Hearthstone (Paste that path in the run dialog - Win+R to open)

2. if ```log.config``` : 
* exists, add these lines in your log.config (probably C:\Users\YOURUSER\AppData\Local\Blizzard\Hearthstone\log.config) : 
```
[Zone]
LogLevel=1
FilePrinting=true
ConsolePrinting=false
ScreenPrinting=false
```

* doesn't exist, you need to create. Copy [this file](https://github.com/Efemache/Mercenaries-Farm-bot/blob/dev2/tools/log.config) in this directory
3. Restart Hearthstone