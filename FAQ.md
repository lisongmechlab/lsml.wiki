1.  Q: The "max sustained DPS" number is much higher than Smurfy's. What gives?

    A: Smurfy calculates their sustained DPS assuming that you fire all weapons as often as you can. LSML assumes that the pilot will fire the weapons that give the highest damage per heat first and then fire any remaining weapons if and only if there is headroom in the heat to do that. The effect is that if you add a Gauss Rifle in Smurfy then add a PPC, your sustained DPS will drop because the PPC will increase the total heat generated. For LSML doing the same exercise increases your sustained DPS as you'll only fire the PPC when you can do that without overheating.

2.  Q: I can't start the program on Windows 8. Is Windows 8 supported?
    
    A: Windows 8 is supported but a bug in the Java VM causes a registry write to fail because of insufficient permissions. The solution is to start the program as Administrator the first time, or if you don't want to do that, you can edit the registry manually. Please see this page for more info: [Windows 8 Problems](Windows-8-problems). **UPDATE: This has been resolved.**

3.  Q: Where are the program settings stored?
    
    A: Depends on your OS. On Linux/Mac: `~/.lsml.xml`. On Windows 7: `C:\Users\%USERNAME%\AppData\Roaming\lsml_settings.xml`. On other Windows versions in similar locations.