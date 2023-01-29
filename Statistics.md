The aim of LSML is to make you perform better in game by giving you qualitative information that you can base your piloting around. This means that LSML will deviate from status quo, and the in-game Mechlab where warranted to provide you with better information or more ergonomic 'Mech building.

# LSML Calculation Model

## Expected vs Raw Damage
LSML sometimes qualifies damage numbers with "expected" (e) or "raw" (r). Expected damage is the statistically expected average damage over many games/attempts/performances, this includes weapon jams, double fire, spin-up, etc. Raw metrics do not include jam probability and double fire. See for example eDPS and rDPS in the Weapons Table.

In general you should focus on the expected damage numbers as these give you the most realistic view of the expected performance. Unless otherwise stated, all values in LSML are reported as expected values. The "raw" values represent what you might get if you get lucky.

## Range
Whenever LSML reports a damage number for a loadout, it's always given at a specified range. For individual weapons this is always at the optimal range of the weapon. For loadouts, LSML will calculate the optimal range and report values at this range, unless you select a specific range from the drop-down. At all times the range is shown next to the damage value in parenthesis. 

## Weapon spread
In order to correctly compute the expected weapon damage at a specific range for weapons with spread (LB-X, SRM, etc), LSML assumes that you're shooting at a circular target with a radius of 6 m. This equates to approximately the [front profile of a CN-9 Centurion](http://mwomercs.com/forums/topic/168452-size-of-battlemechsmeters-or-bananas/page__view__findpost__p__3655220), in other words as long as your target is about the size of a CN-9 front profile or larger and you aim true, the damage numbers should be accurate.

## Quirks & Modifiers
MWO has many items, modules and skills that affect the loadout. Not to mention that the chassis may have quirks as well. All of these item modifiers and quirks will affect all stats on the loadout. 

## Ultra-AC Type Weapons
Most conventional mechlabs show the same DPS for the U-AC/5 and AC/5 although they do differ is the former is double fired. LSML assumes that players equip U-AC type weapons with the intent of double firing them. As such all DPS and burst damage numbers are calculated as the statistical average DPS and burst when double firing, accounting for the jam chance.

## RAC Type Weapons
When computing burst damage LSML assumes that the weapon is spun up with perfect timing prior to starting the burst. After that it's assumed that the player holds down the trigger until the burst ends. LSLM computes the statistically expected average DPS, including jam time, jam free time after a jam, weapon ramp up after a jam, etc.

## Critical Hits
When the armour is stripped of an component, the equipment in that component may be destroyed by critical hits. If you hover the mouse cursor over an equipped item on a loadout, then a tooltip will show some statistical information about the item in relation to critical hits.

* Critical Hit %
 * The probability that any shot on the component will deal damage to this item. If the weapon dealing the damage has a higher damage than the item's HP, then the item will be destroyed and become unusable and possible explode (ammo + gauss rifle) causing damage to you.
* Destroyed
 * This is the probability that this item will survive until the component containing it is destroyed. This is calculated assuming that the shooter is using a weapon that does 10 damage (typical item HP) per shot. The more internal HP the component has, the more shots it can take before being destroyed and the more likely any item in there is to be destroyed before the component is completely destroyed.
* HP
 * The HP of the item, will be 10 for most items.
* SIE-HP
 * Assuming that the component is being shot with a weapon that deals damage in small individual chunks (lasers, machine guns, LB-X, IS AC/2, Clan AC/2-5 and to some extent LRM/SRM/SSRM). This is how much damage on average must be dealt to the component before this item is destroyed. If the SIE-HP is higher than the components health, it means that when assaulted by these types of weapons, the item is likely to survive and be usable until the component is completely blown off. For the curious, SIE-HP means: "Statistically, Infinitesimal, Effective-HP". 

# Info Panel Explanation

## Heat Management
LSML takes the effects of map heat into account in all calculations if you select a map. This doesn't include local heat effects, such as standing in lava, only the ambient heat.

## Alpha Strike Damage & Heat
This metric models the amount of damage that an alpha strike can do, i.e. fire everything at once, one time. This means that weapons such as RAC and MG have a very low impact on alpha strike because they are only counted as having fired one round. Gauss does contribute to alpha despite the charge up time.

The alpha strike heat generation includes the Ghost Heat generated from firing everything at once and is displayed both as percent of total heat capacity and weapon heat and ghost generated.

LSML assumes that the alphas strike is performed with engine at full throttle.

In essence this metric can be used to answer the questions: "Will I overheat if I do an alpha strike" or "approximately how many alpha strikes can I do before overheating". The latter would be approximate because there's some amount of cooling happening during the cooldown between alphas.

Please note that this metric actually includes the effects of weapons like lasers and LRM launchers that gradually produce heat during their firing animation which is simultaneously cooled by the 'Mech's heat sinks. This is why it's possible to see a heat generation of 0% for some weapon combinations that would show as a larger percentage in other tools. This is by design and is what you'd also see in game.

## Burst Damage & Heat
The burst damage metric simulates the pilot firing all weapons in an optimal pattern, for the specified duration. It takes into account weapon jamming probability, jam clear time, spread (assuming a target the size of an Atlas side torso), range fall-off, etc to compute the expected (average over many attempts) damage done. In particular this means shooting all weapons as often as possible and staggering weapons that would otherwise trigger ghost heat by 0.5 seconds. It also assumes that the pilot was prepared for the burst and has spun up any RAC type weapons in advance with perfect timing.

Because of the simulation nature, the reported damage is more accurate than DPS*TIME and cannot be compared with simple damage estimates.

For example a weapon does 10 damage with 5 seconds between shots, a burst time of 4.9 seconds gives 10 damage, and a burst time of 5.1 gives 20 damage.

Note that because of the simulated nature, fast fire quirks etc might not impact the burst damage if it doesn't mean another shot can be taken in the time window. For example if you only have 5 seconds to shoot and the weapons take 10 seconds to reload, you're only going to be able to shoot once. If a cool down quirk reduces the cool down to 7 seconds, you can still only shoot once in a 5 second window. So, even though your DPS has gone up by a factor of 30%, the burst damage for a 5 second window hasn't changed.

The heat is calculated as part of the simulation and is also an expected value over many attempts and includes the impact on heat from weapon jams etc. The total heat produced for the duration is shown as a percentage of total heat cap, as well as the time needed to dissipate all the heat: The reset time.

These metrics are more useful than alpha strike if you're designing a 'Mech with RACs and MGs as it will show you the outcome of being on target for the duration. It's also more useful than alpha strike for X-boats where you stagger groups of weapons that would otherwise generate ghost heat by 0.5 seconds.

## Damage Per Second

### Sustained DPS
This metric assumes a heat saturated engagement. Long fights, hot maps etc where you're up against the heat cap constantly. It assumes that you will prioritize the most heat effective weapons first (damage per heat, DPH) and fire them in a way to not trigger ghost heat (staggered firing).

### Maximum DPS
The maximum possible DPS if heat is not a concern (starting cold, using cool-shots, standing in water, etc).
