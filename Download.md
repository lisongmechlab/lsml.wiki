## Latest version:
[v1.3.1 (64bit)](https://docs.google.com/file/d/0BwGs_CEbrerBdi05UkdYNjRRRUU) (2014-01-26)

[v1.3.1 (32bit)](https://docs.google.com/file/d/0BwGs_CEbrerBOFZqbGJnZ3A2R2c) (2014-01-26)

Donate? The short answer is help me instead, or tell your friends! :) If you really want to give me something, read the long answer is in the [FAQ](FAQ) on how to do that. 

## Archived versions:
[Here](http://goo.gl/JjDke8)

### Changes in 1.3.1 (2014-01-26):
* Fixed crash issues on windows versions prior to 7.

### Changes in 1.3.0 (2014-01-12):
* Trampoline links, you can now share LSML builds using HTTP links so they will work in teamspeak, forums etc.
* Undo support in the garage and mech loadout.
* Max sustained DPS will now not assume all weapons are in range (SLAS and LRMs will not stack etc).
* In relation to the above, you are now able to choose the range to calculate DPS for or select "optimal".
* Ghost heat is calculated for an alpha strike and showing in the heat panel of your loadout.
* Better crash/issue reporting, when an exception is not caught an error will be shown to the user with instructions to email it to the devs.
* You can now pin LSML to the windows 7/8 taskbar.
* DPS and heat metrics now can take your fast fire efficiency into account.
* Weapons are now sorted in a more reasonable manner.
* Minor color tweaks.
* Fixing more dialog boxes appearing in the wrong place.
* The heat sinks number will turn red if you have less than 10 to signify you can't launch the mech.
* The graph legends for DPS graph have been moved to a better location inside the graph area.
* Rewrote the weapon summary table to fix a few display bugs.
* Fixed a few null-pointer exception bugs.

### Changes in 1.2.1 (2013-12-03):
* Fixed startup on crash after latest patch.

### Changes in 1.2.0 (2013-10-31):
* You can now see the number of missile tubes for each missile hardpoint!
* UI Changes! Moving to a tabbed interface.
* We now show stats for all weapons in the "Weapons" tab! More to come!
* The mech selector has been moved to a tab and updated to show AMS+ECM as well as missile tube counts. The hardpoint summary was also broken up into mount location.
* A preferences dialog has been added where you can change font size. More preferences coming later.
* The weapon summary table shows the total damage potential for a weapon with the loaded amount of ammo.
* A bug has been fixed where after a while LSML would start opening new mechs outside of the view.
* LSML will now work on Linux and other Unix systems if you have the game files mounted.
* AMS is now shown in the weapon summary.
* AMS is now NOT counted towards your alpha strike (Ooops sorry!)
* Item tooltips now correctly show even when you don't have a loadout open.
* Max sustained DPS no longer shows <?> in some cases.
* Dialog boxes will appear in the right places for people with dual screen setups (always appeared on main monitor).

### Changes in 1.1.0 (2013-10-14):
* Loadout panel has been compacted to make LSML usable on lower resolution screens.
* Performance optimizations have been done. There are still some issues left though.
* The "misc" category has been moved up in the left hand site list.
* A manifest has been added to let windows know we are UAC aware but don't need permissions.
* The loadout panel will show how many tonnes and slots each upgrade takes.
* Removing an engine will also automatically remove all heat sinks in it.
* Dragging items will now show a preview while dragging.
* A "clone" option has been added to the right click menu on your garage and the "loadout" menu of your 'Mech window. Use it for building an alternative loadout based on an existing one.
* Pressing cancel at a "save-to-garage" dialog while closing the program will now not close the program.
* You can type in armor values directly.
* Changed the installer to install as a native 64 bit application as it is java and 32/64 depends on your JVM.
* The installer will properly remember your install path from this version onwards (was previously bugged).

### Changes in 1.0.2 (2013-10-06):
* Fixing redraw issue with mechs packing machine gun ammo (issue #146)
* Future installers will remember custom install diretory of LSML (issue #144)
* Fixed a typo in the splash screen (issue #136)
* Fixed line feeds in installer's license (issue #111)

### Changes in 1.0.1 (2013-10-03):
* Fixes issues with finding game files. It will first ask you if you wish to search manually (only if your game isn't in the standard installation, otherwise it finds it instantly). If you decide to search automatically, it will now not find every other Cry Engine based game.
* Will now properly load old garages that had an Ilya Muromets in them. PGI changed the name of the mech in the XML files (to a much more consistent name).