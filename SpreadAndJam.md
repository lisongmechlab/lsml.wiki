LSML shows a lot of statistically derived values and for most weapons these are straight forward. However for the Ultra AC/5 and LB 10-X AC and Machine Gun there are a few caveats. 

## Ultra AC/5
The UAC/5 can fire twice in a cool down period. But each such double-shot runs the chance of jamming the gun for a time. The maximum and sustained DPS values shown for the UAC/5 are statistically expected values when using double firing on every shot (i.e. button down firing).

However, the Burst DPS value will show how much damage you can expect the UAC/5 to put out in a specific time interval, and if the interval is low then the burst will be higher than the max expected DPS. 

### The Math
We calculate the statistical cool down between shots for weapons capable of double fire.

````
Define:
P_jam := probability that weapon will jam when double fired.
CD    := cool down, or more specifically, time between shots.
JT    := jammed time, if the weapon jams, it is unavailable for this time.

The expected cool down during double fire is then:

ECD = (1 - P_jam) * CD / 2 + P_jam * JT

In other words we have a (1 - P_jam) chance to not jam which means we 
have fired two rounds during one cool down so effectively the cool down
has been halved when this happens. When it jams (P_jam) it takes JT 
seconds to cool down and recover from the jam.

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