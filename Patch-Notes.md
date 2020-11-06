## Darkworld Patch Notes

[r6](#r6)


### r6

##### Runes update

Things from my todo list/planning notepad

MONSTER TRAITS

appear in region 3+

- Dire - only through moon perks, gives ~20% increased stats and rewards with motes
- Poisoned - deals 3% of their damage per second, ignoring armor
- Monstrous - +15% attack cooldown, 10% damage and +25% health per level
- Quick - +25% evasion per level, -20% attack cooldown
- Deadly - 2x crit chance, 5% damage and crit damage
- Shielded - gains 100% of their armor as a shield every 7 seconds.
- Beserk - 20% hit chance, 10% regen, 8% chance of followthrough

Alchemy Lab

End of each day, consumes resources to create resources a tier +1
available after exploring 1 tile in the next region

- Lv 1    - consumes 1 of each to produce 0.05 resources of tier +1    1:20 ratio
- Lv 2    - consumes 5 of each to produce 0.3 resources of tier +1    ~1:16 ratio
- Lv 3    - consumes 13 of each to produce 0.9 resources of tier +1   ~1:14 ratio
- Lv 4    - consumes 33 of each to produce 3 resources of tier +1     ~1:11 ratio
- Lv 5    - consumes 77 of each to produce 8 of each +1               ~1:9 ratio

Challenges

5x completions per challenge.

- A Matter of Years - reach world 2 in 9-7-5-3-1 years, gives 15% moonlight
- Forge - reach world 2, gear costs increased 10x, +10x each completion. gear costs reduced by 7.5%
- Giant Lands - world size reduced to 7x5, explore amount increased 25x, all creatures have monstrous 2, reach end of world 1. Each completion adds a region and increases monstrous trait by 2. increases explore speed by 25%
- Talentless - you don't get talents, reach world 2+, gives +1 talent per completion, and slightly reduces xp needed for talents
- Lazy Townsfolk - villagers won't work, reach world 2+, gives 10% building production per completion
- Friendship - Upgrades cost a level of friendship per upgrade. Buildings costs friendship to building/upgrade. Reach gate 4+ gives +10% friendship and friendship levels up faster
- Mega monsters - Monsters start with 4 traits, gains 1 every completion, reach gate 4+. Each completion monsters give +5% shade, plus 1% per trait.


RUNES

Runes can be found randomly after exploring an area, and will pop a notification on the gear tab when found.
Runes give unique bonuses and have a level based on where they were found. Two identical runes can be levelled up to the next tier with a chunk of motes.
Potentially give the ability to reforge a rune or create a new rune with motes?
Each rune represents a single phonetic sound and gives a flat bonus to a single area.
Placing runes in a row with the correct sockets creates runewords which give bonuses based on the average level of all runes.

rune names: !Sok, !Tak, !El, !Rath, !Vel, !Tyr, !Kor, !Eld, !Eid, !Ryn, !Ber, !Ley, Est, Lem, Urd, Lah, Quil, Zel, Run


runes:
-     Tak - +5 strength per level                     common
-     Est - +5 dex per level                          common
-     Lem - +5 agi per level                          common
-     Urd - +5 end per level                          common
-     Lah - +5 defense per level                      common
-     Quil - +5 recovery per level                    common
-     Zel - +5 accuracy per level                     common
-     Tyr - 3% min/max weapon damage per level        uncommon
-     Vel - 4% evasion per level                      uncommon
-     El  - 4% hit per level                          uncommon
-     Ley - 4% health regen per level                 uncommon
-     Kor - 5% gear armor per level                   uncommon
-     Sok - 5% crit dmg per level                     uncommon
-     Ber - 3% health per level                       uncommon
-     Eid - 15% explore speed per level               uncommon
-     Ryn - 1% crit chance per level                  rare
-     Eld - +1 to dropped loot per level              rare
-     Rath - +10 shade per kill per level              rare
-     Run - 5% faster base attack speed per level     rare

- Common drop points: 50
- Uncommon drop points: 30
- Rare drop points: 20


BUGS:
- CHECK   -rune buttons appearing when not having runes unlocked
- CHECK   -floating mote buttons
- CHECK   -exploring town in region 2 does not make town button appear
- CHECK   -double minus on gear display
- CHECK   -shade costs need reset on rebirth
- CHECK   -explore talent tooltip
- CHECK   -markets don't show moonlight perk bonus
- CHECK   -fix resource tier view on rebirth
- CHECK   -enemy health should be set to 0 on death
- CHECK   -moonlight should display in whole numbers
- CHECK   -invasion tiles lerp between black instead of actual color
- CHECK   -stat tooltips appearing behind stats
- CHECK   -buildings don't take into account hardened villagers when built after upgrading
- CHECK   -region 3 doesn't have traits
- CHECK   -trait health increases max health but doesn't change current health

THINGS TO ADD:
- CHECK   -QoL: add upgrade hotkey (U)
- CHECK   -QoL: change sighting to instant and add a notification to Region tab
- CHECK   -balance: docks should give 100/125/150% bonus to adjacent producers
- CHECK   -balance: buff hit/eva talents from 2%->4%
- CHECK   -balance: lower gold increase from monster level
- CHECK   -balance: Giant lands challenge: 1 trait per level -> 3 trait per level
- CHECK   -balance: lower crit damage slightly, increase armor across the board
- CHECK   -balance: items gain 25% of their base stats per level, increasing by 25% every 5 levels
- CHECK   -balance: can build houses next to docks
- CHECK   -balance: increase power of base talents
- CHECK   -perk: reduce rune upgrade/recycling costs by 5% diminishing
- CHECK   -perk: friendship on exploration
- CHECK   -perk: start each region with x resources
- CHECK   -perk: +5% yield to x resource, linked behind stat points
-         str -> metal
-         dex -> leather
-         agi -> fiber
-         end -> stone
-         rec -> wood
-         def -> crystal
-         acc -> +gold per kill
- CHECK   -perk: 1 increased base shade per monster level
- CHECK   -perk: increase gear scaling by 1% of base stats per level
- CHECK   -gear: gear rebalance (slightly weaker overall, scales with str/def), added T4 gear