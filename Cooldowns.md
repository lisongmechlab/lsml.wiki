# Cooldowns VS Firing Period

The term cooldown is widely used as the delay between when you can use a weapon. But this is incorrect in MWO, in MWO cooldown is the actual time that a weapon needs to cycle AFTER it's firing animation completes.

For example (2021-08-25): An `ER LARGE LASER` has a cooldown of 4 seconds and a beam duration of 1.1 seconds. When fired, the beam is active for 1.1 seconds, then there are 4 seconds of cooldown, meaning that the *firing period* of the weapon is 5.1 seconds. 

In order to avoid this confusion, LSML avoids the term cooldown and uses firing period instead since version 2.0.12, the actual math haven't changed, LSML has always used the firing period to calculate DPS etc to give you the most accurate reflection of damage output. The firing period is the correct value to use in the denominator when calculating statistics like DPS.