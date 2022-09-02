The aim of LSML is to make you perform better in game by giving you qualitative information that you can base your play around. This means that LSML will deviate from status quo, and the in-game Mechlab where warranted to provide you with better information or more ergonomic mech building (I'm looking at you PGI!).

# Damage Metrics
LSML provides three types of damage metrics which are all conditioned on range: Alpha Strike, Burst and DPS.

## Alpha Strike
This metric models the amount of damage you're expected to be able to do in a surprise situation. I.e. you have a very short time to react and apply damage on target. This is useful for, among others, "pop-tarting", "hill-humping", and "turning around the corner face first into an atlas". In particular RAC type weapons do not affect alpha strike by a lot because of their spin-up time. Gauss is included as the charge time is short, and lasers are included because a player is expected to successfully apply at least a large fraction of the burn on the target before disengaging.

## Alpha Heat %
This metric models the highest percentage of the mech's heat capacity that would be filled during an alpha strike. It is assumed that the alphas strike is performed with engine at full throttle. In essence this metric can be used to answer the questions: "Will I overheat if I do an alpha strike" or "approximately how many alpha strikes can I do before overheating". The latter would be approximate because there's some amount of cooling happening during the cooldown between alphas.

Please note that this is not as simple as taking the heat values of all weapons, adding them up and dividing by the heat capacity. Doing that would be incorrect for lasers for example as they produce heat continuously during the burn and the mech sinks heat during that time as well. For example it's completely possible that a laser only alpha strike produces an alpha heat of 0% if enough heat sinks are present. This may seem counter intuitive at first but it is correct. It answers both questions above as: "No", and "infinite".

## Burst Damage
This metric models the amount of expected damage in a predefined time window, assuming you are prepared and entering into a short skirmish. It ignores ghost heat and assumes that you have primed any RAC type weapons by spinning up the gun with perfect timing before engaging. The damage is modelled by simulation, so if for example a weapon does 10 damage with 5 seconds between shots, a burst time of 4.9 seconds gives 10 damage, and a burst time of 5.1 gives 20 damage.

Note that because of the simulated nature, fast fire quirks etc might not impact the burst damage if it doesn't mean another shot can be taken in the time window. For example if you only have 5 seconds to shoot and the weapons take 10 seconds to reload, you're only going to be able to shoot once. If a cool down module reduces the cool down to 7 seconds, you can still only shoot once in a 5 second window. So, even though your DPS has gone up by a factor of 30% the burst damage for a 5 second window hasn't changed, but if the window size would have been longer, say 8 seconds, then the burst damage would have been affected.

## Sustained DPS
This metric assumes a heat saturated engagement. Long fights, hot maps etc where you're up against the heat cap constantly. It assumes that you will prioritize the most heat effective weapons first (damage per heat, DPH) and fire them in a way to not trigger ghost heat (staggered firing).

## Maximum DPS
The maximum possible DPS if heat is not a concern (starting cold, using cool-shots, standing in water, etc).

# Expected vs Raw Damage
LSML sometimes qualifies damage numbers with "expected" (e) or "raw" (r). Expected damage is the statistically expected average damage over many games, this includes weapon jams, double fire, spin-up, etc. Raw metrics do not include jam probability and double fire. See for example eDPS and rDPS in the mechlab.

In general you should focus on the expected damage numbers as these give you the most realistic view of the expected performance. Unless otherwise stated, all values in LSML are reported as expected values. The "raw" values represent what you might get if you get lucky.

# Range
Whenever LSML reports a damage number for a loadout, it's always given at a specified range. For individual weapons this is always at the optimal range of the weapon. For loadouts, LSML will calculate the optimal range and report values at this range, unless you select a specific range from the drop-down. At all times the range is shown next to the damage value in parenthesis. 

# Weapon spread
In order to correctly compute the expected weapon damage at a specific range for weapons with spread (LB-X, SRM, etc), LSML assumes that you're shooting at a circular target with a radius of 6 m. This equates to approximately the [front profile of a CN-9 Centurion](http://mwomercs.com/forums/topic/168452-size-of-battlemechsmeters-or-bananas/page__view__findpost__p__3655220), in other words as long as your target is about the size of a CN-9 front profile or larger and you aim true, the damage numbers should be accurate.

# Quirks & Modifiers
MWO has many items, modules and skills that affect the loadout. Not to mention that the chassis may have quirks as well. All of these item modifiers and quirks will affect all stats on the loadout. 

# Ultra-AC Type Weapons
Most conventional mechlabs show the same DPS for the U-AC/5 and AC/5 although they do differ is the former is double fired. LSML assumes that players equip U-AC type weapons with the intent of double firing them. As such all DPS and burst damage numbers are calculated as the statistical average DPS and burst when double firing, accounting for the jam chance.

# RAC Type Weapons
When computing burst damage LSML assumes that the weapon is spun up with perfect timing prior to starting the burst. After that it's assumed that the player holds down the trigger until the burst ends. LSLM computes the statistically expected average DPS, including jam time, jam free time after a jam, weapon ramp up after a jam, etc.

# Heat
LSML takes into account heat from the map, and the engine assuming your moving at 100% throttle all the time. Heat from weapons is statistically modelled in a way that is consistent with the damage metrics that the heat accompanies.

# Critical Hits
When the armour is stripped of an component, the equipment in that component may be destroyed by critical hits. If you hold the mouse cursor over an equipped item on a loadout, then a tooltip will show some statistical facts about the item in relation to critical hits.

* Critical Hit %
 * The probability that any shot on the component will deal damage to this item. If the weapon dealing the damage has a higher damage than the item's HP, then the item will be destroyed and become unusable and possible explode (ammo + gauss rifle) causing damage to you.
* Destroyed
 * This is the probability that this item will survive until the component housing it is destroyed. This is calculated assuming that the shooter is using a weapon that does 10 damage (typical item HP) per shot. The more internal HP the component has, the more shots it can take before being destroyed and the more likely any item in there is to be destroyed before the component is completely destroyed.
* HP
 * The HP of the item, will be 10 for most items.
* SIE-HP
 * Assuming that the component is being shot with a weapon that deals damage in small individual chunks (lasers, machine guns, LB-X, IS AC/2, Clan AC/2-5 and to some extent LRM/SRM/SSRM). This is how much damage on average must be dealt to the component before this item is destroyed. If the SIE-HP is higher than the components health, it means that when assaulted by these types of weapons, the item is likely to survive and be usable until the component is completely blown off. For the curious, SIE-HP means: "Statistically, Infinitesimal, Effective-HP". 
