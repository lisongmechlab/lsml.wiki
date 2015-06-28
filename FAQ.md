**Q: LSML stopped working after the patch, what do I do?**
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
A: Yes you can. Please use Flattr: https://flattr.com/thing/2612780/Li-Song-Mechlab Unfortunately I cannot accept donations through PayPal as they have a tendency to freeze accounts that accept donations that are not a registered non-profit organization or a charitable cause. And no matter how I twist and turn it, I'm not a charitable cause...

**Q: Why is my firewall asking to allow LSML to connect to the internet?**
A: Most likely you're seeing the Java Update Checker trying to connect to the internet not LSML. LSML will only ever communicate over the internet to download from, or upload builds to http://mwo.smurfy-net.de on your explicit request. However, LSML will open a listening port on localhost (127.0.0.1) to be able to open LSML links in the current window (as opposed to opening a new window each time). This port cannot be used to receive or transmit data to the internet. But if you have your tinfoil cap on, you can disallow LSML to bind a port in your firewall and LSML will function as normal but you need to manually import links (Mech->Import on the menubar).