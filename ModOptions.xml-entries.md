This page attempts to list some of the options from ModOptions and explain a bit about what their effect is.

## War-related

- **baseNumKillsBeforeWarVictory** should be the minimum number of reinforcements (the number shown on the top of the screen) in a war. A gang with no territory and no gang strength upgrades should be able to employ an amount close to this when doing a light attack.

- **extraKillsPerTurfValue** adds its value to the number of reinforcements for every level of the war zone.

**BaseNumKillsBeforeWarVictory** and **extraKillsPerTurfValue** affect both the attackers and defenders - for the attackers, the "Turf value" is actually the attack strength: massive, light etc. Some other variables, like general gang strength also affect reinforcements, but their impact is minor.

- **numSpawnsReservedForCarsDuringWars** reserves, during wars, a part of the spawnedMemberLimit for spawning cars. The bigger this value, the greater the amount of cars you'll see in a war. Setting this to a value too close or greater than the spawnedMemberLimit value can make the war "slow", with cars laying around and few or no members fighting on foot.

- **emptyZoneDuringWar**, when true, attempts to stop civilian peds and cars from spawning during wars (currently, sometimes they end up spawning anyway).

## Members

- **ticksBetweenGangMemberAIUpdates** controls how often gang members "think" (bigger value = less often). Increasing this value may have a positive impact on performance, but may make them "dumber".

- **spawnedMemberLimit** defines the maximum number of members from all gangs coexisting at any time.

## AI Gangs

- **ticksBetweenGangAIUpdates** controls how often enemy gangs "think" (one Gang AI tick) about what they should do next, be it upgrading their zones or members or taking over another zone (bigger value = less often). Increasing this value makes the AI evolve more slowly and attack less often, but it doesn't affect the speed at which they receive money from their zones (that is controlled by ticksBetweenTurfRewards).

- **minGangAITicksBetweenBattlesWithSameGang** exists to prevent one gang from attacking the player's zones repeatedly. It forces that Ai Gang to run a number of AI ticks (see ticksBetweenGangAIUpdates) greater or equal to this value before being able to attack the player's zones again. Reducing the value of ticksBetweenGangAIUpdates and not increasing this value accordingly, or reducing it, will reduce its effect, allowing the same gang to start a war against the player more often.

## Gang Money

- **rewardMultiplierPerZone**, when not 0, makes the total reward from owning territories increase in a non-linear way; for example, if you own two territories and rewardMultiplierPerZone is 0.2 (that's 20%), the reward for each zone will be around 140% of the base value. The formula, without considering turf value, is: 
> `([base turf reward] * ([base reward per zone] * (100% + ([rewardMultiplierPerZone] * [number of zones owned by the gang]))))`

- **extraProfitForAIGangsFactor** multiplies the reward money from wars for the AI gangs: for example, if the AI wins a war and extraProfitForAIGangsFactor is 1.5, it gets the reward the player's gang would receive, but multiplied by 1.5. Setting this to a value smaller than 1 should make them receive less than the player from wars. This entry currently does not affect the rewards from territories.

- **ticksBetweenTurfRewards** defines how often all gangs should get the money from the zones they own. This affects all gangs.