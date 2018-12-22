LSML shows a lot of statistically derived values and for most weapons these are straight forward. However for the Ultra AC/5 and LB 10-X AC and Machine Gun there are a few caveats. 

## Ultra AC/5
The UAC/5 can fire twice in a cool down period. But each such double-shot runs the chance of jamming the gun for a time. The maximum and sustained DPS values shown for the UAC/5 are statistically expected values when using double firing on every shot (i.e. button down firing).

However, the Burst DPS value will show how much damage you can expect the UAC/5 to put out in a specific time interval, and if the interval is low then the burst will be higher than the max expected DPS. 

### The Math
We calculate the statistical rate of fire like this:

````
Define:
P_jam := probability that weapon will jam when double fired.
CD    := cool down, or more specifically, time between shots 
        (including fast fire if applicable).
JT    := jammed time, if the weapon jams, it is unavailable for this time.

Assume the user tries to double fire 'k' times. The amount of time 
it will take is: 
    T = k*P_jam*(CD + JT) + k*(1 - P_jam)*CD

And the number of rounds fired is:

    F = k*P_jam + k*(1 - P_jam)*2

ROF = T / F = ... = (P_jam*JT + CD) / (2 - P_jam)
````

## Machine Gun
Functions the same as LB 10-X (below).

## LB 10-X AC
The LB 10-X AC fires bullets in a cone. Although each bullet has a very long range, the effective range of the weapon is much shorter due to the spread.

In LSML all damage statistics are conditioned on range and the damage values for LB 10-X AC will take the spread into account in the damage. Because of this, the alpha/DPS/burst values may differ from other tools that do not take the spread into account.

You can easily see the falloff on range by adding a LB 10-X AC to a loadout with an engine and opening the damage graph.

### The Math
The data files contains a _spread value_ which has no documented meaning. After much research we have come to the conclusion that the spread value is the standard deviation on the spread in degrees of a normal distribution with mean 0. By assuming a target area as a circular area with radius 6 meters we can statistically calculate how many bullets will hit this target area and derive the damage.

As a reference, an atlas is reported around 16 meters tall and judging from for example [this image](http://www.dealspwn.com/writer/wordpress/wp-content/uploads/2012/06/mwo-atlas-540x284.jpg) then the ratio of height to width is ~1.3 so that would make the atlas about 12 meters wide, or you could inscribe a circle of radius 6 meters in the torso area.

So the damage is calculated for that size, when shooting at a smaller target the actual damage will of course be lower.

````
maxAngle = arctan(targetRadius, range) * 180 / pi
angle ~ N(0, spread)
P_hit = P( -maxAngle <= angle; angle <= +maxAngle)

X = (angle - 0) / spread  ~ N(0,1)
-> P_hit = CDF(maxAngle/spread) - CDF(-maxAngle/spread)
-> P_hit = 2*CDF(maxangle/spread) - 1

Where CDF is the Cummulative Distribution Function for 
standard normal distribution: N(0,1).
````

## Rotary AC
The RAC has two wind up/down mechanics, one for the bullets them selves and one for the "jam bar". It also has a spread which is computed the same way as other ballistic bullet spreads.

When you first hold down the trigger, the weapon starts to ramp up. Once ramp up completes bullets are fired and the jam bar starts ramping up immediately. Once the jam bar ramps up fully, each round has a chance to jam the weapon. If the weapon did not yet jam, and the player releases the trigger, then there is a grace period before the ramp down begins during which the user can start shooting immediately without a ramp up. As soon as the grace period expires the ramp down begins. If the user pulls the trigger during the ramp down, then a partial ramp up is needed based on a linear fraction of how "ramped down" the weapon is. Also when the user releases the trigger, the jam bar starts a ramp down which is not necessarily the same length as the firing ramp down (unclear if this ramp down is affected by the grace period). If the weapon jams while the user is firing then the weapon will immediately start ramping down in addition to being unavailable for firing and ramp-up for the jam duration. 

Attributes (RAC/2):

````
rampUpTime="0.75" 
rampDownTime="2.0" 
jamRampUpTime="8.0" 
jamRampDownTime="10.0" 
RampDownDelay="0.3" 
JammingChance="0.037" 
JammedTime="10"
````

Before we can analyse the expected rate of fire we need to decide on which strategy to use for dealing with jam probability. 

### Strategy: Never Jam
The strategy is to never jam by waiting out the full jam ramp down until and then firing until the jam bar fills up. 
This means that one firing cycle is: `rampUpTime + jamRampUpTime + jamRampDownTime` and `RoF*jamRampUpTime` bullets will be fired. This assumes `jamRampDownTime` >= `rampDownTime`.

Giving an effective rate of fire of: `RoF * jamRampUpTime / (rampUpTime + jamRampUpTime + jamRampDownTime)`

### Strategy: Never Jam Pulsed
This strategy is similar to "Never Jam" but assuming that `jamRampDownTime` starts when the player releases the trigger and ticks down during the firing ramp down grace period. That means for each `RampDownDelay` seconds you cool down, you can shoot for `RampDownDelay * jamRampUpTime / jamRampDownTime` seconds. I.e. every 

The above then gives an effective expected rate of fire of `RoF * jamRampUpTime / jamRampDownTime` which is strictly better than "Never Jam" under the assumption that jam ramp down starts the second you let go of the trigger and you use a fire control system to perfectly pulse the trigger with the correct period and duty cycle. Not practical for "purely human" players. 