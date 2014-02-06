**Q: LSML stopped working after the patch, what do I do? **
A: Please keep calm and wait a few hours, most likely I already know about it and I'm working feverishly to get a patch out. Just sit tight.

**Q: I accidentally selected the public test install and now LSML won't start!**
A: Just remove the settings file and try again, it is located  here: `C:\Users\%USERNAME%\AppData\Roaming\lsml_settings.xml` on Windows 7 (Vista/XP should be somewhere similar), and here: `~/.lsml.xml` on Linux.

**Q: The "max sustained DPS" number is much higher than Smurfy's. What gives?**  
A: Smurfy calculates their sustained DPS assuming that you fire all weapons as often as you can. LSML assumes that the pilot will fire the weapons that give the highest damage per heat first and then fire any remaining weapons if and only if there is headroom in the heat to do that. The effect is that if you add a Gauss Rifle in Smurfy then add a PPC, your sustained DPS will drop because the PPC will increase the total heat generated. For LSML doing the same exercise increases your sustained DPS as you'll only fire the PPC when you can do that without overheating.

**Q: How do I save my 'mech?**  
A: Upon closing a 'mech the program will ask if you want to add it to your garage. Answer yes if you want to keep the loadout. All mechs in your garage are automatically saved when you close the program or when you click "Garage->Save".

**Q: Will you make an android phone/table port?**  
A: Yes, it’s planned but still a ways off.

**Q: Will you make an iPhone port?**  
A: No unfortunately I don’t own an iPhone and I’m not about to sell a kidney to get one…

**Q: I found a bug! What do I do nau?**  
A: Please follow the steps here: [Reporting Issues](Reporting-Issues). Posting it in the issue tracker assures that I see the bug and that it will get prioritised and assigned to a future release.

**Q: The program fails to start with a message about “up to date game files”!**  
A: Make sure you haven’t extracted any of the .pak files into the game install. It can sometimes lock onto outdated versions of the data files that have been extracted. If this happened after patching MWO it is likely that you need to update LSML. Usually I'll have a fix up within a few hours.

**Q: I don’t want to keep updating a piece of software every second tuesday… Other than MWO...**  
A: You don’t have to! It’ll parse your game install directly. As soon as you’ve patched, LSML is up to date with the latest changes (bar format changes to the game files in which case you need to patch :3).

**Q: I can't start the program on Windows 8. Is Windows 8 supported?**  
A: Windows 8 is supported but a bug in the Java VM causes a registry write to fail because of insufficient permissions. The solution is to start the program as Administrator the first time, or if you don't want to do that, you can edit the registry manually. Please see this page for more info: [Windows 8 Problems](Windows-8-problems). **UPDATE: This has been resolved.**

**Q: Where are the program settings stored?**    
A: Depends on your OS. On Linux/Mac: `~/.lsml.xml`. On Windows 7: `C:\Users\%USERNAME%\AppData\Roaming\lsml_settings.xml`. On other Windows versions in similar locations.

**Q: Can I donate to you?**  
A: I'm not accepting monetary donations. I develop LSML in my free time with help from others; monetary donations cause all kinds of icky questions as how to split money between contributors and filling out tax forms etc. If you want to help me to make LSML a kick-tushy program, you can do that by telling your friends about it or asking me if there is something you can do to help. If you just plain want to say "Thank you" you can always send me a post card with a happy face on it or if you really want to give me something, you can buy something of my [amazon wishlist](http://www.amazon.co.uk/registry/wishlist/14Y088T861ZQ8/ref=cm_sw_r_tw_ws_okdzsb0R0CAKR).