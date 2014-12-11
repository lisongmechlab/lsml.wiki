Li Song Mechlab (LSML) is an EFT-inspired, open source (GPL v3) tool for making it easier to configure your 'mechs in PGI's MechWarrior Online.

The target audience for LSML is intermediate to advanced pilots who already have a rudimentary understanding of the game mechanics.

In Li Song Mechlab you can configure and share your 'mechs, try different loadouts, see how many tons of ammo you can fit and see how many seconds of continuous fire that will give you, balance your weapons for most efficient heat management with damage graphs and much more.

**The main design goals for LSML are:**

* Give you the numbers and help you need.
* Hide the stuff you don't need to see.
* Easy and fast to use.
* Portable (Windows, Linux, Android port coming later)

## Notable features
Some of the unique features of LSML include:

### Quirks
All the quirks of the mech, equipped modules and equipment as well as efficiencies are always used when calculating the stats of the mech. Hover the mouse over the "Quirks Summary" in the top right of your loadout to see what quirks are being applied.

### Statistical U-AC/LB-X Damage
LSML applies a statistical simulation to calculate the expected DPS and burst damage that Ultra-AC type weapons will do when double fired. It will also calculate how the spread of LB-X type weapons affects the DPS and alpha strike.

### Environmental Heat
Ever wondered how that laser boat will fare on Terra Therma? Just select it from the environment drop-down on the loadout to see for your self! All stats will be updated with the heat levels from the environment.

### Proper Sustained DPS
Existing mechlabs show the naive sustained DPS assuming all weapons are fired equally often. LSML will calculate the highest possible sustained DPS at all ranges by assuming the pilot will fire the most heat-effective weapons without triggering ghost heat. This results in a much more accurate and often higher sustained DPS.

### Critical Hit Simulation
By keeping the mouse pointer over items that are equipped on the loadout, LSML will display a tooltip that contains information about how likely that item is to be destroyed by critical hits after armor is stripped. Use this to buffer your equipment optimally.

### Combat Seconds
The ammo summary will group weapons by ammo type and tell you how long you can continuously fire each type of weapon until you run out of ammo. Use this to balance ammo between weapons so that you can stay at maximal efficiency until the end.

### Smart-Place
Some times an item can be placed only by moving other items around, LSML makes this process easy with "Smart-Place". When an item is half-grayed out it means that it might fit if stuff is juggled around. Double clicking such an item will attempt to do that for you automatically. So when building mechs, you can just double click everything you want from the equipment panel; worry about the exact placement when you have decided what will be on there in the first place.

### Automatic Armor Distribution (AAD)
Drag the top slider in the "Automatic Armor Distribution" Panel to add armor in 0.5 ton quantities to your mech. The armor will be automatically distributed to cover your vital components and those components containing equipment. The armor will be automatically updated as you add and move equipment about. It will always strive to achieve the number of armor points that is on the slider. So if you manually add armor to the legs, some other component will loose armor to keep the same weight.

Dragging the lower slider will adjust the ratio of armor on the front and back.

Once you are happy with the loadout, you can manually fine tune the armor values.

If you don't want AAD to touch the armor on a component, simply set the armor on that component manually and AAD will leave it be. If you change your mind you can right click on the right of the "Armor" or "Front" or "Back" text at the top of the component and select "Allow automatic adjustment". Or you can click "Reset manually set armor" to reset all components to allow automatic armor. 

Together with Smart-Place, AAD makes building a new loadout a breeze!

## Screenshots

Your mechs are arranged into a garage on the left, the clan and innersphere folders let you create new loadouts for those mechs. The weapons/items is available on the equipment tab. The "Mechs" and "Weapons" tabs are references to help you decide what mechs and weapons to bring.
![](http://i.imgur.com/XGotRLs.png)

The equipment panel only shows equipment that is applicable to your mech and its hard points. If an item is partially grey, it means that it is not possible to directly add the item, but it might be possible to add it if you shuffle some things around. By double clicking one such item, smart place will attempt to shuffle your equipment around for you in an attempt to get the wanted item to fit.
![](http://i.imgur.com/vdToMTg.png)

The "Max Sustained DPS" graph show how to achieve the highest possible sustained DPS for a given range. The height of each weapon's "slice" in the graph is how much DPS is contributed from that weapon type.

In this example we can see that at ranges 0-100m the pilot should engage with the SLAS and AC/20 (no surprise there). The fact that the ER-LLAS is not shown at all at ranges 0-100m means that using the ER-LLAS is suboptimal for sustained DPS at this range; however it may be useful in certain situations like when you need a larger alpha to hopefully kill an opponent. Beyond about 200m you should not fire the SLAS any more, heavily rely on the AC/20 and fill in with the LLAS when you are cool enough and can't fire the AC/20 due to cool-down. As you start to approach the maximum range of the AC/20 the ER LLAS will be the bulk of your DPS.
![](http://i.imgur.com/onW2QFj.png)

The damage graph will also show how the spread from LB-type ACs will affect your DPS, assuming a target roughly the size of an atlas side torso. The small tip at 350m is where the projectiles loose damage due to long range, the rest of the fall-off is due to projectiles not striking the intended target:
![](http://i.imgur.com/Jcm1QJx.png)