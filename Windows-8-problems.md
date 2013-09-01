If you're having problems starting LSML on Windows 8 it is most likely due to a registry key not being properly setup. For what we can tell this doesn't affect every one and it seems to be a bug in the Java VM. 

## Solution
There are two ways to solve this, the easy way, and the manual way. 

### Easy way
Right click the executable for LSML and select "Run as Administrator", let the program start. Then close it and run as a regular user. If you don't feel comfortable with running a foreign executable as administrator (I wouldn't) you can fix the registry manually.

### Manual Way
1. Press "windowskey-R" type "regedit" and press enter. Click yes in the UAC prompt about running as Administrator.
2. Navigate to "HKEY_LOCAL_MACHINE/SOFTWARE/JavaSoft/"
3. Right click on "JavaSoft" from the tree view and select "Permissions..." select your user and check the "Full control" check box under "Allow".
4. Check if the key/folder "Prefs" exists under "JavaSoft" (HKEY_LOCAL_MACHINE/SOFTWARE/JavaSoft/Prefs) if not, right click on "JavaSoft" and select "New" -> "Key" and name it "Prefs". 
5. Close the registry and start LSML.

### Technobabbel
The Java language has facilities for storing application preferences in a platform independent way. On windows it uses the registry as a backend. The data stored is written to a specific folder determined by the JVM. We try to write the location of the last opened mech lab file to this application preference to be able to load it automatically next time LSML is started. The key is written to "HKEY_USERS/S-numbers/Software/JavaSoft/Prefs/lisong_mechlab*" by the JVM which intended for user keys and in deed we do have access rights there. It's just that the JVM tries to check the "HKEY_LOCAL_MACHINE/SOFTWARE/JavaSoft/Prefs" key first for some reason and this fails. As far as we can tell, this looks like a JVM bug as we're not writing anything there (verified on a Windows 7 machine).