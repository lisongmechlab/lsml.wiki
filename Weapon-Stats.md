LSML computes many different statistics and a fairly large amount of jargon is used to make the information fit on the screen. This page aims to list all the acronyms used in LSML as well as make remarks about how some of the stats are calculated.

## Acronyms
* Dmg = Damage
* CD = Cool Down
* RoF = Rate of Fire (RoF = 1 / CD)
* DPS = Damage Per Second
* DPH = Damage Per Heat
* DPT = Damage Per Ton
* DPST = Damager Per Second Per Ton
* HPS = Heat Per Second
* Rng = Range
* GH = Ghost Heat
* TtC = Time to Cool
* TtO = Time to Overheat

## Calculation of Damage Statistics
In LSML all damage statistics are conditioned on range. This means that whenever LSML reports a damage number it is always at a specific range, for individual weapons this is always at the optimal range. For loadouts, if no range is specified LSML will calculate the optimal range and report values at this range (the range is shown next to the damage value). 

**LSML will take spread of weapons into account** (LB-type weapons, SRMs and Machineguns) when calculating stats over range. The spread is calculated assuming your trying to hit a target with a radius of 6 meters. Scale in MWO is a bit out of whack but a CN-9 is about 16 m tall according to [this post](http://mwomercs.com/forums/topic/168452-size-of-battlemechsmeters-or-bananas/page__view__findpost__p__3655220). So 6 m radius (12 m diameter) should mean that if you shoot at the center of mass of a medium ish 'Mech you should statistically get around the damage reported by LSML.

**LSML will also assume you are double firing all weapons capable of it.** LSML does this by calculating the average time between shots when double tapping by statistically modelling the weapon based on the jam chance and jam time given in the data files. This is why the CD values of Ultra AC type weapons doesn't agree with what you see in game or in Smurfy.

**LSML will take into account the effects of weapon modules, quirks, pilot efficiencies, targeting computers, map heat, ghost heat** etc. to give you the most accurate statistics possible.