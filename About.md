Li Song Mechlab (LSML) is an EFT-inspired, open source (GPL v3) tool for making it easier to configure your 'Mechs in PGI's MechWarrior Online.

The target audience for LSML is intermediate to advanced pilots who already have a rudimentary understanding of the game mechanics.

In Li Song Mechlab you can configure and share your 'Mechs, try different loadouts, see how many tons of ammo you can fit and see how many seconds of continuous fire that will give you, balance your weapons for most efficient heat management with damage graphs and much more.

**The main design goals for LSML are:**

* Give you the numbers and help you need.
* Hide the stuff you don't need to see.
* Easy and fast to use.
* Portable (Windows, Linux, Android port coming later)

## Notable features
Some of the unique features of LSML include:

### Quirks
All the quirks of the 'Mech, equipped modules and equipment as well as efficiencies are always used when calculating the stats of the 'Mech. Hover the mouse over the "Quirks Summary" in the top right of your loadout to see what quirks are being applied.

### Statistical U-AC/LB-X Damage
LSML applies a statistical simulation to calculate the expected DPS and burst damage that Ultra-AC type weapons will do when double fired. It will also calculate how the spread of LB-X type weapons affects the DPS and alpha strike.

### Environmental Heat
Ever wondered how that laser boat will fare on Terra Therma? Just select it from the environment drop-down on the loadout to see for your self! All stats will be updated with the heat levels from the environment.

### Proper Sustained DPS
Existing 'Mechlabs show the naive sustained DPS assuming all weapons are fired equally often. LSML will calculate the highest possible sustained DPS at all ranges by assuming the pilot will fire the most heat-effective weapons without triggering ghost heat. This results in a much more accurate and often higher sustained DPS.

### Critical Hit Simulation
By keeping the mouse pointer over items that are equipped on the loadout, LSML will display a tool tip that contains information about how likely that item is to be destroyed by critical hits after armour is stripped. Use this to buffer your equipment optimally.

### Combat Seconds
The ammo summary will group weapons by ammo type and tell you how long you can continuously fire each type of weapon until you run out of ammo. Use this to balance ammo between weapons so that you can stay at maximal efficiency until the end.

### Smart-Place
Some times an item can be placed only by moving other items around, LSML makes this process easy with "Smart-Place". When an item is half-greyed out it means that it might fit if stuff is juggled around. Double clicking such an item will attempt to do that for you automatically. So when building 'Mechs, you can just double click everything you want from the equipment panel; worry about the exact placement when you have decided what will be on there in the first place.

### Armour Wizard (Formerly: Automatic Armour Distribution)
Drag the top slider in the "Armour Wizard" Panel to add armour in 0.5 ton quantities to your 'Mech. The armour will be automatically distributed to cover your vital components and those components containing equipment. The armour will be automatically updated as you add and move equipment about. It will always strive to achieve the number of armour points that is on the slider. So if you manually add armour to the legs, some other component will loose armour to keep the same weight.

Dragging the lower slider will adjust the ratio of armour on the front and back.

Once you are happy with the loadout, you can manually fine tune the armour values.

If you don't want Armour Wizard to touch the armour on a component, simply set the armour on that component manually and it will leave it be. If you change your mind you can right click on the right of the shield icon or the armour values on the sides of the spinners and select "Reset manual armour". Or you can click "Reset manually set armour" to reset all components to allow automatic armour. 

Together with Smart-Place, Armour Wizard makes building a new loadout a breeze!