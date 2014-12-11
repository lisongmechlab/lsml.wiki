One of the goals of LSML is to provide you with the numbers that you need. To this end LSML does a lot of statistical modeling for various aspects of the game. Some of which will be described here.

## Quirks & Modifiers
MWO has many items, modules and skills that affect the loadout. Not to mention that the chassis may have quirks as well. All of these item modifiers and quirks will affect all stats on the loadout. 

## Ultra-AC Type Weapons
Most conventional mechlabs show the same DPS for the U-AC/5 and AC/5 although they do differ is the former is double fired. LSML assumes that players equip U-AC type weapons with the intent of double firing them. As such all DPS and burst damage numbers are calculated as the statistical average DPS and burst.

## LB-X Type Weapons
The LB-X type weapons have long range on paper but due to the spread of the projectiles the effective range in practice is much shorter. LSML assumes that the target is roughly the size of an atlas upper body and calculates the statistical average damage the LB-X type weapons will do due to spread.

## Sustained DPS
The sustained DPS value is a bit higher than on for example Smurfy's. Other mechlabs typically calculate the sustained DPS assuming that the pilot fires everything they've got all the time. This is rarely the case for a skilled pilot. So LSML assumes that the pilot will always prioritize the most heat effective weapons for the current range and is able to fire their weapons in a fashion that does not cause ghost heat.

## Critical Hits
When the armor is stripped of an component, the equipment in that component may be destroyed by critical hits. If you hold the mouse cursor over an equipped item on a loadout, then a tooltip will show some statistical facts about the item in relation to critical hits.

* Critical Hit %
 * The probability that any shot on the component will deal damage to this item. If the weapon dealing the damage has a higher damage than the item's HP, then the item will be destroyed and become unusable and possible explode (ammo + gauss rifle) causing damage to you.
* Destroyed
 * This is the probability that this item will survive until the component housing it is destroyed. This is calculated assuming that the shooter is using a weapon that does 10 damage (typical item HP) per shot. The more internal HP the component has, the more shots it can take before being destroyed and the more likely any item in there is to be destroyed before the component is completely destroyed.
* HP
 * The HP of the item, will be 10 for most items.
* SIE-HP
 * Assuming that the component is being shot with a weapon that deals damage in small individual chunks (lasers, machine guns, LB-X, IS AC/2, Clan AC/2-5 and to some extent LRM/SRM/SSRM). This is how much damage on average must be dealt to the component before this item is destroyed. If the SIE-HP is higher than the components health, it means that when assaulted by these types of weapons, the item is likely to survive and be usable until the component is completely blown off. For the curious, SIE-HP means: "Statistically, Infinitesimal, Effective-HP". 
