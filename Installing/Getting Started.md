This page should help you install and get started with LSML.

### Downloading
First off, if you have not already done so, head over to http://li-soft.org and download the latest release installer.

### Choosing the right installer
Unless you have a 32bit OS such as Windows Vista 32bit or Windows XP 32bit, you should take the 64bit installer. Linux and Mac users currently have to run from source, please see the [developer pages](Developers). In the future this may change if there is a demand for it or some one willing to package and maintain these releases for me.

### Installing Java
LSML is written in Java and you need to have a Java TM Runtime installed. Don't worry! If it is not installed, you will be prompted to install it. At least version 7 is required. It does not matter if you have a 64bit or 32bit Java Runtime, LSML will run fine on either. That means, you can safely use the 64bit LSML installer with the 32bit Java runtime, or the other way around (no idea why you would do that, but it'll work!).

### First use
LSML parses the game files for up-to-date information about all items in the game. So when you patch your game, LSML is automatically using the latest values. If you do not have a game installed, it will used data parsed from the game at the time the version you're using was released.

On first start, LSML will check the known default install locations for the game, if it finds the game installed there it will just start up without bothering you. If you have installed Mechwarrior Online somewhere else, LSML can offer to search for it (usually quite fast) or allow you to browse for the install directory, or just use the built-in data. Once this is done, LSML will remember your choice in the future.

Once LSML has found and possibly parsed your game files, it will prompt you to create or open a garage. As you probably don't have a garage yet, click "Create" and select a file to save it to. You can read more on the [Garage](Garage) page.

### If it didn't go smoothly...
If for some reason LSML has locked onto the wrong Mechwarrior Online install (like a public test client) you can remove the LSML settings file. Instructions for finding it can be found in the [FAQ](FAQ).

Occasionally PGI changes some things in the data files which requires an LSML update. We do try our best to create a hotfix release within a day or two if this happens so don't panic! :) So, although inconvenient, please check for an update if LSML stops working after a patch.