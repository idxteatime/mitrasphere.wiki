## Some terms

In case you are not familiar with some of the terms/abbreviations/acronyms that players often use, here are some you may want to know as a guardian:

- tanks: refers to guardians
- pdef/mdef: physical defense/magic defense
- miti: mitigation - refers to the pdef/mdef buffs provided by your shields
- aggro/hate: refers to the metric by which bosses decide who to target their (single-target) attacks
- back: refers to the back lane or moving to the back lane
- TB: tankbuster - a single-target attack that will do heavy damage or outright kill you without enough buffs/debuffs/backing
- RB: raidbuster - a strong party-wide attack
- cleave: an attack that only hits one lane - at least one person (usually you) needs to be in the lane to take the hit, otherwise it hits everyone; most cleaves hit the front lane but some do hit the back lane
- DK: refers to activating your Dragon Kin on an attack
- ST: single-target

weapons are also often abbreviated - see the weapons section for some of these


## Priorities

Your priorities in a fight are, in order:

1. Do not let the cleric die
2. Stay alive
3. Maintain aggro
4. Maintain buffs


## Weapons

### Core rainbows

In priority order:

- Cursed Fang (cursed): primary AOE aggro, see [Cursed/Clod](#cursedclod) for explanation
- Mitra Knight’s Spada (mitra): 30% pdef buff on party, extended by stone
- Folia Guard (folia): 30% mdef buff on party, extended by stone
- Draak Shield (draak): additional 30% (50% on DK) pdef buff on party for 7.9s, for blocking 1-2 strong AOE attacks
- Träne Schild (trane): additional 30% (50% on DK) mdef buff on party for 7.9s, for blocking 1-2 strong AOE attacks

### Required non-rainbows

Should only be replaced by a rainbow weapon that works as well or better:

- Steel Falchion (steel/falc) - 50% pdef and mdef buff on self
- Bronze Spatha (bronze/spatha) - 800% aggro multiplier on all attacks
- Stone Plate (stone/plate) - 10% (20% with DK) pdef and mdef buff on party, extends mitra/folia
- Abyss Gladius (abyss) - 20% pdef buff on party, poor man's mitra if no mitra
- Blume Schild (blume) - 20% mdef buff on party, poor man's folia if no folia


### Other important components

Non-rainbows listed, replace with rainbows that have the same effects:

- Holy Lance (lance/spear) - extends steel, does guardian damage to build aggro
- Holy Spine (spine)/Wood Semence (germ): 20% increased healing received
- Lebelle (bell)/Mythril Cutlass (cutlass): AOE damage for maintaining AOE aggro; bell can also extend bronze
- Crystal Clod (clod): single target version of cursed, see [Cursed/Clod](#cursedclod)

### Cursed/Clod

Cursed Fang and its single-target non-rainbow counterpart Crystal Clod do not work exactly as they are described. Many folks have attempted to discern the exact mechanics of their aggro-stealing effect, but no one has yet to get all the numbers to add up in a sensible way.

We know the following for sure:

- on use (regardless of misses), you immediately gain aggro
- the amount of hate received is the highest hate value on your team other than yourself
- there is some cumulative aspect to the hate gain, rather than just an overwrite as the description says

There are two prevailing theories on the cumulative aspect:
- on use, you steal the highest hate value, and everyone else's hate is reset to 0
- on use, the highest hate value is added to your current hate value

Both explanations more or less support the observed effect: as you continue to use cursed/clod as the fight goes on, you can hold aggro for longer and longer before you need to use it again; if you use it when the enemy is below 50% health, you will keep aggro the rest of the fight.

Regardless of the exact mechanics, cursed/clod is extremely valuable as an aggro weapon because it scales with your teammate's damage/healing - no matter how strong your DPS/healers are, you are guaranteed to maintain aggro after a certain point in the fight. In particular, while ST aggro is relatively easy to maintain with bronze and guardian damage weapons, AOE shields are very rare, and guardian damage AOE shields are even rarer, making AOE aggro very difficult when playing with strong DPS. This makes Cursed Fang the one rainbow you definitely want to have.

Here is my guidance for using cursed/clod

### General weapon grid template

1. mitra/folia
1. mitra/folia or flex if only one type of damage
1. steel
1. stone
1. bronze or flex if relying on cursed/clod for aggro
1. st aggro (clod/lance/guardian damage shield)
1. aoe aggro (cursed/mythril/bell/aoe large damage shield) or flex if only one enemy
1. back/healing item (frutta/wood semence/angel mirror/tamtam) or flex if no back needed


## Armor/Accessories/Support

Since new items are constantly being added, it is hard to maintain a recommendation list of specific items to use; rather, it is easier to think of it in terms of choosing items that maximize pdef, mdef, and HP. Generally you want to maximize pdef first, then HP second, because:

- most single-target attacks are physical
- most guardian damage weapons scale off of pdef
- a large HP pool can somewhat make up for lower mdef
- most guardian gear, i.e. gear whose skills provide something useful to guardians, have high pdef and HP


## EX Gear

in EX fights where everyone’s power is restricted to a certain value, your stats are calculated based on the percentage distribution of each stat at level 1 proportional to the sum of all level 1 stats (with HP being reduced to 66%) of each of your items. This makes it very difficult to know what your stats will be in EX fights, since you cannot simply calculate it based on your total stats if some of your items are leveled past 1.

If you are able to read/translate Japanese, https://kotori-piyo.site/item-database lets you look up and sort all items (most of which are JP-only) by its percentage distribution value as both main equipment and support equipment, so this is the most reliable way to figure out what items are best to use for EX.

For everyone else, here are some recommendations at the time of this writing:

- Your main equipment should largely stay the same, as bonuses from skills and synths still apply; exception would be if you have rainbows that are worse stats-wise because you can’t max limit-break them, but have skills that are significantly better (e.g. lordly vs. mitra)
- Weapon support: a 1-star Wooden Stake has a 33.3% pdef distribution value, which is better than almost all weapons in the game (highest currently is 35.5%), and can be easily farmed in main story stages (and you thought those stakes were all trash)
- Armor support: most guardian rainbow armors have high pdef distribution, but if you aren’t swimming in them, the next best choice is 2-star knight set, or 2-star paladin set which sacrifices HP for more mdef
- Accessory support: guardian cups have the highest pdef distribution by far, but otherwise similar story as armor - use 2-star knight or paladin accessories

Because of the ease of farming the 1/2-star equipment, it is highly recommended that you save a full support set of each element, so that you can maximize your elemental resistance.

## Rotations

People will say guardian is an easy class because all we do is sit in front and soak damage. This is in fact true, so you really have no excuse to mess up the one job you have: maintain a consistent rotation to keep up miti and aggro. The hard part is doing so while adapting to mechanics that require you to change things up, and refresh buffs on your swordsman who just revived for the 5th time this fight.

Most buffs you are responsible for last for 25 seconds. Given that weapons have a 4-5 second use time, and usually less than 25 and greater than 12 seconds cooldown, your rotation should be either 4 or 5 weapons (at the moment there is no practical rotation using six 4-second-use weapons). Making sure no rotation ever exceeds 5 attacks is the most important part of maintaining consistency in your fights.

You will usually start fights with an “opener” - a series of attacks that set up buffs to be extended by your core rotation. The order of your opener should be determined by the type and timing of the boss’s first attack - if they attack quickly, you need to prioritize aggro, then either self or party miti depending on the type of attack, or you may need to prioritize AOE aggro in stages that have multiple enemies. It can also be influenced by the strength of your party, as the first part of the fight is when your aggro is most unstable. You may need to weave in high-damage attacks right before boss attacks to try and grab aggro from your DPS in time.

If you are missing mitra/folia, you will need to use your first DK on stone to establish the 20% party miti. Otherwise, your DK should be focused on your high-damage attacks, to build up and maintain a solid lead on aggro. Alternatively, you could save them for self-healing if you feel like you’re in a pinch and the healer is too busy trying to revive the swordsman for the 8th time.

Once you are into your core rotation, your focus is on when to break rotation to do things like back on TBs/boss mechanics, heal yourself, and reapply buffs on revived teammates. Because harder fights require constant flexibility, a 4-weapon core rotation is generally preferred to leave plenty of extra padding in your 25 second window. Try not to queue too many actions so that you can quickly adapt when you need to, and always know exactly where you are in your rotation so that you never lose buffs after breaking rotation.

Here are some examples of openers and core rotations (swap for rainbows where appropriate):

- [opener] bronze - steel - mitra - folia - lance: a standard opener that sets up all the buffs you need; the healing from mitra/folia provides some aggro but time lance to grab aggro before a big attack
- [opener] bronze - lance - steel - mitra - folia: for when a boss has a very fast ST first attack; better that you take it without all your miti up than a DPS
- [opener] bronze - cutlass - mitra - folia - steel: for fights with multiple enemies to prioritize AOE aggro and party buffs
- [opener] bronze - lance - mitra - folia - spine - steel: a very greedy 6-item opener that sets up everything you want; note that bronze will expire towards the end, but not a big deal if it’s just for those few seconds before being refreshed
- [core] bronze - stone - spine - lance: standard core rotation that extends all buffs
- [core] bronze - stone - spine - cutlass - lance: a 5-rotation for fights that don’t require a lot of adapting; skip cutlass to adapt when needed
- [core] bell - stone - cutlass - lance: an AOE-oriented rotation with bell extending bronze

Some notes:

- Order for core rotation doesn’t matter aside from making sure it lines up with your opener to not let things expire. Pick an order you’ll remember and stick to it.
- While I include spine in many rotations here, it is the least necessary of all the items - feel free to replace it with whatever else you have that’s on a 16 second cooldown or less.
- Keeping your grid organized is underrated - when panic sets in, the visuals of your grid and the weapon cooldowns help a lot more than you think in getting your rotation back. Put your core rotation in an easy pattern (down the row or in a circle) and your single-use items on the outside.
- Don’t listen to people that tell you to stop attacking when poisoned - who knows how long you have to wait, and how long it will take to put buffs back. Either believe in your healer and tough it out, or bring a klingel.
- Generally, boss attack animation lengths line up with your weapon timers, so try to plan ahead - e.g. Hildegard’s “Attack Stance - Wintry Wind” has two animations before the hit, so you have enough time for 1-2 attacks before you need to use your back item.
- If your rotation breaks badly or you ended up waiting too long on a boss mechanic and you’re not sure if your buffs expired, be on the safe side and just refresh them - e.g. do steel - mitra - folia then jump back into your core rotation.