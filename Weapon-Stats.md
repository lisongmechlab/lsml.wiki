LSML computes many different statistics and a fairly large amount of jargon is used to make the information fit on the screen. This page aims to list all the acronyms used in LSML as well as make remarks about how some of the stats are calculated.

# Acronyms
* Dmg = Damage
* CD = Cool Down
* eFP = expected Firing Period (See: [Cooldowns vs Firing Period](Cooldowns))
* rFP = raw Firing Period
* (e/r)RoF = Rate of Fire (RoF = 1 / (e/r)FP)
* (e/r)DPS = (expected/raw) Damage Per Second 
* DPH = Damage Per Heat
* DPT = Damage Per Ton
* DPST = Damager Per Second Per Ton
* HPS = Heat Per Second
* Rng = Range
* GH = Ghost Heat
* TtC = Time to Cool
* TtO = Time to Overheat

# Calculation of DPS
LSML uses firing period internally (See [Cooldowns vs Firing Period](Cooldowns)). On the weapon reference page on the main menu LSML reports both the rFP, eFP and rDPS and eDPS respectively. In general you should focus on the eDPS and eFP values as these are what you should expect to actually get in-game. They include double fire, weapon jams etc simulating as closely as possible what you should get on average over many games. The rDPS and rFP values are what you might get if you're lucky with jams.

**Unless otherwise stated all DPS values reported in the UI are effective DPS!**

## Sustained DPS
LSML computes sustained DPS differently to other tools. Instead of adding the DPS of all weapons together and multiplying by your heat efficiency to get an estimate, LSML computes the most effective combination of weapons to use and uses those to achieve as high sustained DPS as possible. The individual contribution of each weapon to the damage total can be seen in graphs on the `Weapon lab` view on your loadout.

## Range
Whenever LSML reports an alpha, burs or DPS number for a loadout, it's always given at a specified range. For individual weapons this is always at the optimal range of the weapon. For loadouts, LSML will calculate the optimal range and report values at this range, unless you select a specific range from the drop-down. At all times the range is shown next to the damage value in parenthesis. 

## Weapon spread
In order to correctly compute the expected weapon damage at a specific range for weapons with spread (LB-X, SRM, etc), LSML assumes that you're shooting at a circular target with a radius of 6 m. This equates to approximately the [front profile of a CN-9 Centurion](http://mwomercs.com/forums/topic/168452-size-of-battlemechsmeters-or-bananas/page__view__findpost__p__3655220), in other words as long as your target is about the size of a CN-9 front profile or larger and you aim true, the damage numbers should be accurate.

## Ghost Heat, Chassis quirks, etc
The effects of weapon modules, quirks, pilot efficiencies, targeting computers, map heat, ghost heat etc. is taken into account when computing heat build up to give you the most accurate statistics possible.