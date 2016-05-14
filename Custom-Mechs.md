It is technically possible to add custom 'Mechs but involves some work, these procedures are untested and unsupported.

There are three approaches you can take:

1) This method is probably the easiest to get to work, basically you edit the game files and splice your mech into the game data and make LSML parse that. 

a) Make a copy of your MWO install
b) Look under "Game/mechs/" copy one of the pak files that best matches the 'Mech you want to make. The name of the pack must match the name of your mech chassis.
c) Open it up (it's a renamed zip) and edit the MDF and XML files to taste. Make sure to make up new, unique IDs for all the fields you find that look something like an ID. 
d) Next open up "Game\GameData.pak\Libs\Items\Mechs\Mechs.xml" and add references to your the mech you created earlier and add it back to the PAK. 
e) Then open up "Game\GameData.pak\Libs\MechLoadout\" and create stock loadouts based on the chassis you based your pak file on and add it to the PAK. A stock loadout is required for LSML to parse the 'Mech.
f)  Last step, open LSML and go to settings and point the game install directory to the copy of the MWO install you just made. Restart LSML and if you did everything right, you should have fooled LSML to have your custom 'Mech available. 

2) Open the game data file available under %appdata%  (just type it like that into windows explorer's addressbar). Find and edit the lsml_datacache.xml file to add a new mech. Caution this is very difficult and you need to get all the cross references correct in the very large XML file. If anything is off with the file when LSML parses it, the file will be discarded and LSML will parse your game files anew. Again make sure that you have a stock loadout available.

3) Like 2 but instead of adding a new mech, choose one suitable mech and change the numbers on it to match the hardpoints etc you want. Be sure that the stock loadout that is stored there is still valid.