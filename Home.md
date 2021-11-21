Welcome to the wiki!

The bot is not ready for intensive use but it works with limited support :
* 1920x1080
* Language : only English (because there is some screenshots with Hearhtstone English text)
* Travel point : The Barrens & Felwood (Normal & Heroic)

What I stopped to support : 
* group creation
Why ? I don't have time to test it and I think, for user it's easier to create a group in Hearthstone than modify a setting.ini to put some heroes number. So this feature take time to maintain and bring too few to user.

What I'd like to implement (Bug / Feature / Improvement) : 

[ Bugs to solve ]
- encounter : there is some bugs
- encounter : wait when a completed task is shown
- battle : there is some bugs when trying to find an enemy


[ New features ]
- battle : detect & attack taunt
- battle : detect Heroes (actually it doesn't, it does it only for three and it's like hard coded. A lot of code are necessary to change it)
- battle : better attacks selection (try to support all heroes) (need to use conf files, for each hero, instead of hard code)
- battle : better AI
- battle : avoid "legendary" battle because, most of the time, the bot will lost some heroes
- encounter : avoid "upgrades" (sometimes it helps the final Boss)
- support : multi-language support (only need to load image in memory, add a "LANG=" in settings, and load image from "/files/<LANG>/....png" if it exists or "files/all/...png" if it don't) (better to use a lot of images without text)
- support : multi-resolution. Potentially possible in memory to resize images (to avoid images in 3 resolutions)
- version : alert user if a new bot version exists
- version : alert user if a new Hearthstone version exists and we're not sure the bot will work with

[ Improvement ]
- group (*) : stop to use "page" in settings.ini => only need to check the UI to detect if the page is for Protector, Fighter or Caster (* low priority)
- code : continue to make the code easier to read and add comments
