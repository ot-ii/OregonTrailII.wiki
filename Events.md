# Oregon Trail II: Events

## How to read this

- **When**: the trail events are rolled once per travel day, in this order: the weather, the illnesses, then the rest. Resting days only roll illnesses, morale and fishing.
- **Where**: "anywhere" events can happen on any landmark or stretch; the others need the place's own event list (read from the map data). Nothing happens while rafting.
- **Distance**: "at most X%" caps that day's travel; the lowest cap of the day wins.
- **Waiting again**: a choice that waits again repeats for up to 8 days, and only while there is plenty of food (more than 20 lb for each person), its morale applies each day.
- **Breakdown**: a chance per choice, halved when you carry grease and halved again with turpentine. A breakdown is a broken wheel, axle or tongue, or a tipped wagon (25% each). 2% of the time a draft animal is hurt too.
- **Accident**: someone gets cuts (45%), a sprain (22%), a broken bone (23%) or a concussion (10%).
- **Morale** is the wagon train's (-50 to 100). "(-2 after a breakdown)" is the value when the choice's breakdown happens.
- Items a choice needs are checked, not used up (spare parts are used by the choice itself).
- The **bold** choice loses the least (parts, animals, supplies, people, injuries), then gains the most, then costs the least time, then has the best morale.

## Weather and the Trail

### Blizzard

- **When**: every travel day whose precipitation falls as snow with a snowfall over 50 (6 x the precipitation); re-arms Fallen Timbers and Fallen Rocks
- **Where**: anywhere on the trail
- **Effects**: that day someone goes missing 0.5% of the time (normally 0.01%) and an animal is about 33 times as likely to wander off; frostbite rolls start at 0.5% (normally 0.1%)
- **Diary**: "We got caught in a blizzard. I reckon we'll [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue as usual | at most 50% of the day's distance | breakdown 0.15% | +1 (-2 after a breakdown) |  |
| Slow down | at most 33% of the day's distance | breakdown 0.1% | +2 (-2 after a breakdown) |  |
| **Wait for conditions to improve** | rests 1 day | none | +1 with plenty of food, else -1 |  |

### Snowbound

- **When**: every travel day by the snow on the ground: over 150: 5%, over 200: 30%, over 250: 50%, over 300: certain; +5 points when the animals are straining
- **Where**: anywhere on the trail
- **Effects**: it lasts while the snow is more than half as deep as when it struck and at least 150, and the choice repeats by itself each day (waiting: up to 8 days, with plenty of food); that day someone goes missing 0.5% of the time (normally 0.01%) and an animal is about 33 times as likely to wander off; frostbite rolls start at 1% and freezing at 0.5%
- **Diary**: "The wagon train has become snowbound. We're going to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Try to continue as usual | at most 33% of the day's distance | breakdown 0.15% | +1 (-2 after a breakdown) |  |
| Double-team and continue | at most 16% of the day's distance | breakdown 0.1% | +2 (-2 after a breakdown) |  |
| **Wait for conditions to improve** | rests 1 day at a time while the snow lasts | none | +1 with plenty of food, else -1 (each day) |  |

### Severe Thunderstorm

- **When**: travel days with rain from April 1 to October 15: about 40% with more than 2 rain, 65% with more than 5, a quarter of that when the high is under 75°F; certain on the North Platte on June 9-11, 1849; from May 15 to August 31 one storm in ten is a Hailstorm instead; re-arms Fallen Timbers and Fallen Rocks
- **Where**: anywhere on the trail
- **Effects**: that day someone goes missing 0.2% of the time and an animal is about 33 times as likely to wander off; lightning kills a draft animal (hitched or spare) and leaves 100-300 lb of meat
- **Diary**: "A mighty severe thunderstorm came up. We’re going to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue as usual | at most 50% of the day's distance | breakdown 0.15%; lightning 0.2% | +1 (-2 after a breakdown) |  |
| Slow down | at most 33% of the day's distance | breakdown 0.1%; lightning 0.1% | +2 (-2 after a breakdown) |  |
| **Wait for conditions to improve** | rests 1 day | lightning 0.05% | +1 with plenty of food, else -1 |  |

### Hailstorm

- **When**: one Severe Thunderstorm in ten from May 15 to August 31; re-arms Fallen Timbers and Fallen Rocks
- **Where**: anywhere on the trail
- **Effects**: as a Severe Thunderstorm; lightning 0.1% whatever the choice
- **Diary**: "A severe hailstorm struck today. I reckon we'll [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue as usual | at most 50% of the day's distance | breakdown 0.15%; lightning 0.1% | +1 (-2 after a breakdown) |  |
| Slow down | at most 33% of the day's distance | breakdown 0.1%; lightning 0.1% | +1 (-2 after a breakdown) |  |
| **Wait for conditions to improve** | rests 1 day | lightning 0.1% | +1 with plenty of food, else -1 |  |

### Heavy Fog

- **When**: a dry day after 2 dry days with a low of 25-50°F: 15%
- **Where**: anywhere on the trail
- **Effects**: that day an animal is about 33 times as likely to wander off
- **Diary**: "The fog is as thick as pea soup. I reckon we'll [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue as usual | at most 75% of the day's distance | breakdown 0.15% | +1 (-2 after a breakdown) |  |
| Slow down | at most 50% of the day's distance | breakdown 0.1% | +2 (-2 after a breakdown) |  |
| **Wait for conditions to improve** | rests 1 day | none | +1 with plenty of food, else -1 |  |

### Duststorm

- **When**: no snow and a trail that is not muddy: on sand or desert with no rain for 4 days 10%, elsewhere 1% when drier than normal with no rain for 8 days; +10% on dusty stretches
- **Where**: 177 trail stretches
- **Effects**: that day someone goes missing 0.5% of the time (normally 0.01%) and an animal is about 33 times as likely to wander off
- **Diary**: "The wagon train got caught in duststorm, and I decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue as usual | at most 50% of the day's distance; +25 health strain | breakdown 0.15% | +1 (-2 after a breakdown) |  |
| Slow down | at most 33% of the day's distance | breakdown 0.1% | +2 (-2 after a breakdown) |  |
| **Wait for conditions to improve** | rests 1 day | none | +1 with plenty of food, else -1 |  |

### Locusts

- **When**: no snow, June 15 to October 15, not on desert or sand: 0.05% a day
- **Where**: anywhere on the trail
- **Diary**: "The wagon train got caught in a huge swarm of grasshoppers. I decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue as usual | at most 50% of the day's distance | breakdown 0.15% | +1 (-2 after a breakdown) |  |
| Slow down | at most 33% of the day's distance | breakdown 0.1% | +2 (-2 after a breakdown) |  |
| **Wait for conditions to improve** | rests 1 day; half the time it waits another day (up to 8, with plenty of food) | none | +1 with plenty of food, else -1 (each day) |  |

### Extreme Heat

- **When**: a high over 95°F: certain
- **Where**: anywhere on the trail
- **Effects**: the choice repeats by itself each day while the high stays at 95°F or more
- **Diary**: "It's mighty hot today. We’re going to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| **Continue as usual** | +35 health strain | none | 0 |  |
| Slow down | at most 50% of the day's distance; +20 health strain | none | 0 |  |
| Wait for conditions to improve | rests 1 day | none | 0 |  |

### Extreme Cold

- **When**: a low under 10°F: certain
- **Where**: anywhere on the trail
- **Effects**: the choice repeats by itself each day while the low stays at 10°F or less
- **Diary**: "It is mighty cold today. We’re going to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| **Continue as usual** | +35 health strain | none | 0 |  |
| Slow down | at most 50% of the day's distance; +20 health strain | none | 0 |  |
| Wait for conditions to improve | rests 1 day | none | 0 |  |

### Thick Dust From Other Wagons

- **When**: at most every 10 days, no snow and a trail that is not muddy: on desert or sand with no rain for 6 days 40%, elsewhere (not mountains) with no rain for 11 days 10%
- **Where**: anywhere on the trail, while animals are hitched
- **Diary**: "The dust from other wagons has gotten bad.  We decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| **Continue as usual** | while it stays dry: at most 75% of the day's distance and +25 health strain, repeating each day | none | -1 (each dry day) |  |
| Slow down | at most 50% of the day's distance | none | -1 |  |
| Wait for conditions to improve | rests 1 day | none | 0 with plenty of food, else -1 |  |

### Bad Mosquitoes

- **When**: at most every 8 days, no snow, June-September, no freezing days so far: 3% a day
- **Where**: 99 landmarks (Scott Spring, Alcove Spring, Plum Creek, Midway Station, O’Fallon’s Bluffs, Ash Hollow, Courthouse and Jail Rocks, Chimney Rock, Scotts Bluff, Robidoux Pass, Robidoux Pass Trading Post, Mitchell Pass, Fort William, Fort John, Fort Laramie, Register Cliff, Ayers Natural Bridge, Mormon Ferry Trading Post, Emigrant Gap, Willow Springs, Independence Rock, Devil’s Gate, Split Rock, Three Crossings, Three Crossings Trading Post, Ice Spring Slough, Lander Trading Post, Lander Cutoff, South Pass, Pacific Springs, Dry Sandy, Dry Sandy Trading Post, “Parting of the Ways”, Church Butte, Name Rock, Blacks Fork Bend, Fort Bridger, Fort Bridger Ruins, New Fort Bridger, Grave Spring, West End of the Sublette Cutoff, Smith’s Trading Post, Smith’s Trading Post Site, Soda Springs, Sheep Rock, Hudspeth Cutoff at Sheep Rock, West End of the Lander Cutoff, Fort Hall, American Falls, California Trail Junction, Caldron Linn, Kanaka Rapids, Thousand Springs, Upper Salmon Falls, Three Islands, Hot Springs, Register Rock, Bonneville Point, Fort Boise, Fort Boise Site, East Cow Hollow, Walnut Creek Bridge, Big Muddy Station, Guittard’s Station, Marysville, Kansas, Mormon Island, Deep Ravines, Sandy Bluffs, Cedar Bluffs, Castle Bluffs, Ancient Bluffs, Chimney Rock Vista, Thompson Pass, Haystack Butte, Branley Pass, Emigrant Spring, The Needles, Echo Canyon, Pratt’s Pass, Hogsback Summit, East Canyon, Big Mountain Pass, Little Mountain, Last Creek Canyon, Emigration Canyon Quarantine Station, Donner Hill, Buckskin Mountain, Little Malad Spring, West End of the Hudspeth Cutoff, City of Rocks, Salt Lake Cutoff Junction, Bruneau Sand Dunes, Castle Butte, Givens Hot Springs, Blue Springs, Rattlesnake Pass, Cedar Springs, Raft River, Start of Segment FH) and 137 trail stretches
- **Effects**: malaria is three times as likely (0.15% a day) for the next 7 days
- **Diary**: "The mosquitoes have become quite troublesome. We hope to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| **Continue** | - | none | -1 |  |
| Rest here awhile | rests (the rest dialog) | none | -1 |  |

### Fallen Timbers

- **When**: 0.5% a day while armed (at the start and after every storm or blizzard); disarms when it happens
- **Where**: 5 landmarks (Barlow Pass, Summit Meadows, Summit Valley, Clear Lake, Lower Klamath Lake) and 35 trail stretches
- **Diary**: "We came upon some timbers that fell on the trail and decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue over the obstruction | half the time at most 25% of the day's distance; otherwise it fails: rests 1 day and the menu comes back without this choice | breakdown 20% (30% when it fails) | +2 (-2 after a breakdown); when it fails -1 (-3) |  |
| Try to clear the path | with an ax, hatchet, pick ax or saw 40%, +40% with more than 50 people in the train: at most 25% of the day's distance; otherwise rests 1 day and the menu comes back without this choice | an accident 10% (5% with more than 50 people), none without a tool | +2 when it works; -1 after an accident | no tool and 50 people or fewer: it always fails |
| Try to find another path | 25% (50% with Tracking): at most 25% of the day's distance; otherwise rests 1 day and the menu comes back without this choice | breakdown 5% | +2 (0 after a breakdown); when it fails -1 (-3) |  |
| **Wait for conditions to improve** | each day 15% another group clears it; otherwise rests 1 day and waits again (up to 8 days, with plenty of food) | none | -3 (each day) |  |

### Fallen Rocks

- **When**: while armed (at the start and after every storm or blizzard): 33% a day, about 50% on rockfall stretches; disarms when it happens
- **Where**: 12 landmarks (The Narrows, Burnt River Canyon, Doe Canyon, Four Mile Canyon, Echo Canyon, Pratt’s Pass, Last Creek Canyon, Hastings Pass, Silver Zone Pass, Pequop Mountains, Truckee Canyons, Carson Pass) and 44 trail stretches
- **Diary**: "Our path was blocked by fallen rocks on the trail. We decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue over the obstruction | half the time at most 25% of the day's distance; otherwise it fails: rests 1 day and the menu comes back without this choice | breakdown 20% (30% when it fails) | +2 (-2 after a breakdown); when it fails -1 (-3) |  |
| Try to clear the path | with a pick ax or shovel 40%, +40% with more than 50 people in the train: at most 25% of the day's distance; otherwise rests 1 day and the menu comes back without this choice | an accident 10% (5% with more than 50 people), none without a tool | +2 when it works; -1 after an accident | no tool and 50 people or fewer: it always fails |
| Try to find another path | 25% (50% with Tracking): at most 25% of the day's distance; otherwise rests 1 day and the menu comes back without this choice | breakdown 5% | +2 (0 after a breakdown); when it fails -1 (-3) |  |
| **Wait for conditions to improve** | each day 15% another group clears it; otherwise rests 1 day and waits again (up to 8 days, with plenty of food) | none | -3 (each day) |  |

### Flooded Trail

- **When**: no snow on the ground; rain over the last 4 days above 30: 25%, above 20: 10%, above 10: 2%
- **Where**: anywhere on the trail
- **Diary**: "We came upon a portion of the trail that was flooded, and had to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Try to ford through the water | at most 25% of the day's distance | the wagon tips 10% (5% with Riverwork): loses about 10% of what water spoils and 5% of the rest, someone drowns 29% of the time; otherwise stuck in the mud 10% (5%) | +1; -1 when it tips |  |
| Try to find another path | 25% (50% with Tracking): at most 25% of the day's distance; otherwise rests 1 day and the menu comes back without this choice | breakdown 5% | +2 (0 after a breakdown); when it fails -1 (-3) |  |
| **Wait for conditions to improve** | while it rained in the last 4 days, rests 1 day and waits again (up to 8 days, with plenty of food) | none | +1 with plenty of food, else -1 (each day) |  |

### Quicksand Ahead!

- **When**: no snow: certain on quicksand stretches; elsewhere 50% when wetter than normal or with more than 10 rain over the last 4 days
- **Where**: 3 landmarks (South Platte River, Sweetwater River, Dry Sandy) and 5 trail stretches
- **Effects**: the choice repeats by itself each day on a stretch that lists quicksand
- **Diary**: "Found some quicksand ahead. I decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue as usual | - | an animal is caught (Animal Caught in Quicksand) 10%, 5% with Farming | 0 |  |
| Slow down | at most 50% of the day's distance | an animal is caught 3%, 2% with Farming | 0 |  |
| Put weakest animal up front | at most 75% of the day's distance | an animal is caught 3%, 2% with Farming | 0 |  |
| **Wait for conditions to improve** | rests 1 day and waits again (up to 8 days, with plenty of food) | none | 0 |  |

### Prairie Fire

- **When**: at most every 14 days, no snow, May 16 to October 31, drier than normal with no rain for 8 days: 5% a day
- **Where**: 59 trail stretches
- **Diary**: "A prairie fire spread across the trail today. It seemed best to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue as usual | - | a wagon catches fire 10%; someone is burned 20% | +1; -3 when a wagon catches fire |  |
| Slow down | at most 50% of the day's distance | a wagon catches fire 5%; someone is burned 10% | +1; -3 when a wagon catches fire |  |
| **Wait for conditions to improve** | rests 1 day | a wagon catches fire 0.5% | 0 with plenty of food, else -1 |  |

## Wagon and Supplies

### Broken Wagon Wheel

- **When**: each travel day: b per 1000, where b = 1 + (days since a blacksmith) / 30, +1 on a trail stretch (not rafting), +5 or more when the wagon is full or overloaded; doubled for a Conestoga
- **Where**: anywhere on the trail, while animals are hitched
- **Diary**: "Broke a wagon wheel today. We will [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| **Try to repair it** | rests 1 day; 10% it is repaired, +40% with Blacksmithing, +40% with Carpentry, +5% each for an anvil, hammer, nails and saw; otherwise a spare is used, or with none the menu comes back without this choice | uses a spare when the repair fails | +1 when repaired, else 0 |  |
| Replace it from supplies | rests 1 day; uses a spare | uses a spare | 0 | needs spare wagon wheel |
| Trade for a replacement | rests 1 day; opens trading for the part and uses it; without one the menu comes back | costs the trade | 0 |  |

### Broken Wagon Axle

- **When**: each travel day: b per 2000 (b as for a broken wheel); also a quarter of breakdowns
- **Where**: anywhere on the trail, while animals are hitched
- **Diary**: "Broke a wagon axle today. We will have to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| **Try to repair it** | rests 1 day; 10% it is repaired, +40% with Blacksmithing, +40% with Carpentry, +5% each for an anvil, hammer, nails and saw; otherwise a spare is used, or with none the menu comes back without this choice | uses a spare when the repair fails | +1 when repaired, else 0 |  |
| Replace it from supplies | rests 1 day; uses a spare | uses a spare | 0 | needs spare wagon axle |
| Trade for a replacement | rests 1 day; opens trading for the part and uses it; without one the menu comes back | costs the trade | 0 |  |

### Broken Wagon Tongue

- **When**: each travel day: b per 2000 (b as for a broken wheel); also a quarter of breakdowns
- **Where**: anywhere on the trail, while animals are hitched
- **Diary**: "The wagon tongue broke. We will [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| **Try to repair it** | rests 1 day; 10% it is repaired, +40% with Blacksmithing, +40% with Carpentry, +5% each for an anvil, hammer, nails and saw; otherwise a spare is used, or with none the menu comes back without this choice | uses a spare when the repair fails | +1 when repaired, else 0 |  |
| Replace it from supplies | rests 1 day; uses a spare | uses a spare | 0 | needs spare wagon tongue |
| Trade for a replacement | rests 1 day; opens trading for the part and uses it; without one the menu comes back | costs the trade | 0 |  |

### Broken Yoke

- **When**: only with oxen: each travel day b per 1000 (b as for a broken wheel, without the Conestoga doubling)
- **Where**: anywhere on the trail, while animals are hitched
- **Diary**: "The ox yoke broke, and I decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| **Try to repair it** | rests 1 day; 10% it is repaired, +40% with Blacksmithing, +40% with Carpentry, +5% each for an anvil, hammer, nails and saw; otherwise a spare is used, or with none the menu comes back without this choice | uses a spare when the repair fails | +1 when repaired, else 0 |  |
| Replace it from supplies | rests 1 day; uses a spare | uses a spare | 0 | needs spare ox yoke |
| Trade for a replacement | rests 1 day; opens trading for the part and uses it; without one the menu comes back | costs the trade | 0 |  |

### Fire in a Wagon

- **When**: 0.01% a day; and from prairie fires
- **Where**: anywhere on the trail
- **Diary**: "A fire in our wagon cost us [p1]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| **Try to put out the fire** | 98%: loses about 12-37% of each item; otherwise a wagon and half of everything (with more than one draft animal) or everything | someone is burned 20% | -1; -2 when the fire wins |  |
| Wait for fire to die down | 2%: loses about 25-50% of each item; otherwise a wagon and half of everything (with more than one draft animal) or everything | none | -3; -4 when the fire wins |  |

### Theft From a Wagon

- **When**: 0.01% a day; 1% at a landmark; 5% while strangers are about; takes about 2-15% of each item
- **Where**: anywhere on the trail
- **Diary**: "A thief stole [p1] from our wagon. I decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue | the supplies stay lost | none | -1 |  |
| **Search for the thief** | 10% the supplies are recovered | none | +3 when found, else -2 |  |

### Tipped Wagon

- **When**: on rough stretches 0.1% a day at the 10-hour pace, 0.2% at the exhausting pace (loses about 1-20% of each item); a quarter of breakdowns (about 10%); a failed hill (more the steeper); a river crossing gone wrong
- **Where**: anywhere on the trail, while animals are hitched
- **Effects**: someone is hurt (Internal Injuries) 5% of the time, whatever the choice
- **Diary**: "We tipped the wagon and lost [p1]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Get the wagon upright | rests half a day with rope or a chain, else 1 day | an accident 5%; Internal Injuries 5% | -1, -2 without rope or chain; -1 more at the 10-hour pace, -2 more at the exhausting pace; -1 more unless there is an accident |  |

### Wagon Stuck in the Mud

- **When**: 1% a day in the mountains or on a muddy trail; 10% of fords through a flooded trail (5% with Riverwork); a river crossing gone wrong
- **Where**: anywhere on the trail, while animals are hitched
- **Diary**: "The wagon got stuck in the mud. Had to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| **Double-team the animals** | rests 1 day; it stays stuck (the menu comes back without this choice) unless the team pulls easily | none | 0 |  |
| Lighten the load | opens the Lighten the Load dialog | you choose what to leave | 0 |  |

### Wagon Stuck in Deep Sand

- **When**: no snow, on sand: 2% a day
- **Where**: anywhere on the trail, while animals are hitched
- **Diary**: "Our wagon got stuck in the sand and we had to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| **Double-team the animals** | rests 1 day; it stays stuck (the menu comes back without this choice) unless the team pulls easily | none | 0 |  |
| Lighten the load | opens the Lighten the Load dialog | you choose what to leave | 0 |  |

### Abandoned Wagon

- **When**: per day: 1% in May-July, 1.5% in August-October, 0.5% otherwise
- **Where**: anywhere on the trail, while animals are hitched
- **Diary**: "We found an abandoned wagon. We decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Ignore it | - | none | 0 |  |
| **Search it for something useful** | finds up to 4 things (from a list of 79 trail finds, at most 1-10 of each) | none | 0; -1 when it finds nothing |  |

## Animals

### Missing Livestock

- **When**: at most one animal event a day; per 10000: 100 x the animal's storm risk with a storm or fog, 25 x its wander risk at a landmark or with strangers about, else 3 x its storm risk; a tenth with Farming, half with a harness or bridle
- **Where**: anywhere on the trail, while animals are hitched
- **Diary**: "We're missing one of the [p1], and we decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue | the animal stays lost | none | -1, -2 when the team can no longer pull well |  |
| **Organize a search party** | rests 1 day; finds it 50% (65% with Farming, 80% with Tracking) | an accident 5%; someone goes missing 1% | 0, -1 after an accident; not found -1 (-2); -2 more when someone goes missing |  |
| Wait for it to return | rests (the rest dialog); it returns 5% on the first day, then 0.05% a day | none | 0 when it returns; else -1, -2 after more than 2 days |  |

### Missing Livestock (2-5 animals)

- **When**: when no Missing Livestock (one animal) happened: a fifth of its chance; 2-5 animals
- **Where**: anywhere on the trail, while animals are hitched
- **Diary**: "We're missing some of the [p1], so I decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue | the animals stay lost | none | -1, -2 when the team can no longer pull well |  |
| **Organize a search party** | rests 1 day; finds them 50% (65% with Farming, 80% with Tracking) | an accident 5%; someone goes missing 1% | 0, -1 after an accident; not found -1 (-2); -2 more when someone goes missing |  |
| Wait for them to return | rests (the rest dialog); they return 5% on the first day, then 0.05% a day | none | 0 when they return; else -1, -2 after more than 2 days |  |

### Injured Livestock

- **When**: when no earlier animal event happened: per 10000, 11 + 10 x (days on the trail / 30), +15 when the team is straining, half with Farming; also 2% of breakdowns, 5% of stampedes, 30% of double-teaming exhausted animals (15% with Farming); a fifth of these are "@ Died" instead
- **Where**: anywhere on the trail, while animals are hitched
- **Effects**: the animal is out of the team when the menu opens
- **Diary**: "Just learned that one of the [p1] was injured. We’re going to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue as usual | the animal is lost | none | 0, -1 when the team can no longer pull well |  |
| Rest here awhile | rests (the rest dialog); 50% the animal goes back in the team, else it becomes a spare | none | +1 with plenty of food, else -1; -2 when it does not heal |  |
| **Slow down** | at most 50% of the day's distance; the animal becomes a spare | none | -1 |  |
| Abandon injured animal | the animal is lost | none | -1, -2 when the team can no longer pull well |  |

### Animal injured stepping in a hole

- **When**: when no earlier animal event happened: 5 x the animal's hole risk per 10000, half with Farming
- **Where**: anywhere on the trail, while animals are hitched
- **Effects**: the animal is out of the team when the menu opens
- **Diary**: "One of our [p1] stepped in a hole, and we are going to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue | the animal is lost | none | 0, -1 when the team can no longer pull well |  |
| Rest here awhile | rests (the rest dialog); the animal becomes a spare | none | -1 |  |
| **Slow down** | at most 50% of the day's distance; the animal becomes a spare | none | -1 |  |
| Abandon injured animal | the animal is lost | none | -3, -4 when the team can no longer pull well |  |
| Butcher the animal for meat | 100-250 lb of meat (200-300 with Cooking) | the animal is lost | -3 with plenty of food, else 0 |  |

### Draft animal Died

- **When**: a fifth of Injured Livestock
- **Where**: anywhere on the trail, while animals are hitched
- **Diary**: "One of our [p1] died as a result of an accident. I decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue | - | none | -1 |  |
| **Butcher the animal for meat** | 100-250 lb of meat (200-300 with Cooking) | none | -3 with plenty of food, else 0 |  |

### Animal Caught In Quicksand

- **When**: from Quicksand Ahead; the animal is lost even where the event cannot show
- **Where**: 3 landmarks (South Platte River, Sweetwater River, Dry Sandy) and 5 trail stretches
- **Diary**: "One of our [p1] got caught in quicksand, and I decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue | the animal is lost | none | -1 |  |
| **Try to rescue the animal** | rests half a day; saves it 25% (75% with rope), +25% with Farming | an accident 5% | -2, -3 when it is lost (no change when there is an accident) |  |

### Animals Exhausted

- **When**: when no earlier animal event happened: per 1000, +1 with spares, +1 on rough, mountain, sand or uphill ground, +5 to +10 without feed (+20 more where there is no grass), more in heat over 95°F or cold under 10°F, more at a faster pace, + days on the trail / 30; half with Farming
- **Where**: anywhere on the trail, while animals are hitched
- **Diary**: "The animals are exhausted and can't continue. I've decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| **Stop and rest awhile** | rests (the rest dialog) | none | 0 with plenty of food, else -1 |  |
| Double-team the animals | rests half a day, then at most 33% of the day's distance | an animal is injured 29%, 14% with Farming | 0 |  |
| Lighten the wagon load | opens the Lighten the Load dialog | you choose what to leave | 0 |  |

### Buffalo Stampede

- **When**: no snow: 0.3% a day
- **Where**: 39 trail stretches
- **Diary**: "A buffalo stampede blocked our way. We decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue | - | an animal is injured 5%; an accident 5%; breakdown 5% | 0; -1 for an injured animal, -3 after an accident, -2 after a breakdown |  |
| **Wait for stampede to pass** | rests 1 day | none | +1 with plenty of food, else -1 |  |
| Go hunting | goes hunting (the stampede hunt) | the hunt's own risks (a gunshot 5%) | +2 | needs a gun |

## Food and Finds

### Wild Fruit

- **When**: not on desert, rough, mountain or sand: 3% a day in August, 1% from June to October 15, doubled with Botany; after a hunt twice that
- **Where**: anywhere on the trail
- **Diary**: "We found some wild fruit and decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Ignore it | - | none | 0 with plenty of food, else -2 |  |
| **Stop and gather fruit** | rests half a day; 2-25 lb of fresh fruit (4-37 with Botany) | none | -1 with plenty of food, else +1 |  |
| Gather while continuing | at most 50% of the day's distance; 2-9 lb (4-13 with Botany) | none | -1 with plenty of food, else +1 |  |

### Wild Vegetables

- **When**: as Wild Fruit, rolled separately
- **Where**: anywhere on the trail
- **Diary**: "We found some wild vegetables and decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Ignore them | - | none | 0 with plenty of food, else -2 |  |
| **Stop and gather vegetables** | rests half a day; 2-25 lb of fresh vegetables (4-37 with Botany) | none | -1 with plenty of food, else +1 |  |
| Gather while continuing | at most 50% of the day's distance; 2-9 lb (4-13 with Botany) | none | -1 with plenty of food, else +1 |  |

### Caught some fish

- **When**: days not spent travelling, with fishing gear: 15% in March-May, 8% in June-August, 2% in September-October; 2 lb up to three times that chance
- **Where**: 55 landmarks (Blue River, Blue River Bridge, Kansas River, Red Vermillion River, Big Blue River, Green River, Blacks Fork Bend, Fort Bridger, Fort Bridger Ruins, New Fort Bridger, Thomas Fork, Fort Hall, American Falls, Raft River, California Trail Junction, Caldron Linn, Rock Creek, Kanaka Rapids, Thousand Springs, Upper Salmon Falls, Three Islands, Snake River, Final Snake River Crossing, Farewell Bend, Grande Ronde River, Deschutes River, Fort Walla Walla, McDonald Ford of the John Day River, The Dalles, Camp Drum at The Dalles, Camp Dalles, Fifteen Mile Creek, Missouri River, Vermillion River, Mississippi River, Montrose Landing, Des Moines River, Ely’s Ford, Fox River, Locust Creek, Middle Nodaway River, Kanesville Crossing of the Missouri River, New Fork River, Bear River, Weber River, American River, American River Bridge, Bruneau River, Umatilla River, McCord Creek, Fort Vancouver, Malad River, Deep Creek, Klamath River, Emigrant Creek) and 17 trail stretches
- **Diary**: "We were most fortunate to catch some fish today. We are going to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| **Clean them for food** | adds the fish: with salt 8 lb salted per unit of salt, the rest fresh | none | +3 |  |
| Release them | - | none | +2 |  |

## Rivers

### Too Many People at the River

- **When**: arriving at a crossing that lists it: a wait of 0 or more days (each further day 50%)
- **Where**: 4 landmarks (Big Blue River, The Dalles, Camp Drum at The Dalles, Camp Dalles)
- **Effects**: the party rests the waiting days when it arrives
- **Diary**: "We were delayed at [place]. We decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Wait your turn to cross | - | none | 0 |  |

### Delay at Ferry

- **When**: choosing the ferry at a crossing that lists it, with a wait of 1 or more days (each further day 50%)
- **Where**: 11 landmarks (Independence, Westport, New Santa Fe, Lawrence, Topeka, Kansas River, Missouri River, Big Blue River, Mississippi River, Kanesville Crossing of the Missouri River, American River)
- **Diary**: "We were delayed at [place] and decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Wait your turn | rests the waiting days, then crosses | none | 0 |  |
| **Use other means to cross** | back to the crossing's choices | none | 0 |  |

### Swamped Wagon

- **When**: a river crossing gone wrong: loses up to 30% + 2 x the river's swiftness of what water spoils (half of the rest)
- **Where**: river crossings
- **Effects**: someone is hurt (Internal Injuries) 5% of the time
- **Diary**: "We lost [p1] when our wagon became swamped in the river."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Clean up the mess | rests half a day with rope or a chain, else 1 day | an accident 5%; Internal Injuries 5% | -1, -2 without rope or chain; -1 more at the 10-hour pace, -2 more at the exhausting pace; -1 more unless there is an accident |  |

### Wagon fell through ice

- **When**: crossing a frozen river gone wrong: loses up to 30% + 5 x the river's swiftness of what water spoils (half of the rest); someone drowns 29% of the time
- **Where**: frozen river crossings
- **Effects**: someone is hurt (Internal Injuries) 5% of the time
- **Diary**: "Our wagon fell through the ice. We lost [p1]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Clean up the mess | rests half a day with rope or a chain, else 1 day | an accident 5%; Internal Injuries 5% | -1, -2 without rope or chain; -1 more at the 10-hour pace, -2 more at the exhausting pace; -1 more unless there is an accident |  |

### Losses While Rafting

- **When**: supplies lost while rafting down a river
- **Where**: rafting
- **Diary**: "While rafting, we lost [p1]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue | - | none | 0 |  |

## People

### Missing Person

- **When**: per day: 0.01%; 0.5% with a blizzard, duststorm or snowbound; 0.2% with a thunderstorm or hailstorm; and 1% of searches for missing animals
- **Where**: anywhere on the trail
- **Diary**: "[p1] got lost. We decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue | asks to confirm; the person is lost | the person is lost | -20 |  |
| **Organize a search party** | finds them 95% (100% with Tracking) | an accident 5% | +3 when found, else -8; +1 after an accident |  |
| Wait for them to return | rests (the rest dialog); they return 50% on the first day, then 5% a day | none | 0 |  |

### Strangers Ahead

- **When**: 2% a day, not at the same place twice in a row
- **Where**: 76 trail stretches
- **Effects**: while they are about, theft is 5% a day and an animal is more likely to wander off
- **Diary**: "Spotted a group of strangers. We decided to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue at a distance | - | none | +1 with plenty of food, else -1 |  |
| **Approach them** | 25% they move away; otherwise you talk with them | none | 0 |  |
| **Wait to see what they do** | 50% they come and talk; otherwise they move on | none | talking: 0 with plenty of food, else +1; moving on: 0 with plenty of food, else -1 |  |

### Independence Day!

- **When**: July 4
- **Where**: anywhere on the trail
- **Diary**: "It is Independence Day and we're going to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| **Celebrate the Fourth!** | a celebration; then the menu comes back without this choice | none | +10 with plenty of food, else +4 |  |
| Continue | - | none | -5 with plenty of food, else -2 |  |

### A member has died.

- **When**: a member of the party dies
- **Where**: anywhere on the trail
- **Diary**: "A very sad day, [p1] We will [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| **Provide a proper burial** | - | none | -7 |  |
| Continue immediately | asks to confirm | none | loses a third of the party's morale |  |

### The leader has died.

- **When**: the leader dies (spared the daily illness and accident rolls while anyone else lives), or the raft is wrecked
- **Where**: anywhere on the trail
- **Effects**: the game is over: only Save diary and End Game
- **Diary**: "A very sad day, I died."

## Morale and Leadership

### You’ve been elected captain!

- **When**: starting a game as an Adventurer
- **Where**: the start of the game
- **Diary**: "I have been elected captain of the wagon train. I am going to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| **Accept position of captain** | you stay an Adventurer | none | 0 |  |
| **Refuse position of captain** | asks to confirm; you become a Greenhorn | none | 0 |  |

### You’ve been hired as Trail Guide

- **When**: starting a game as a Trail Guide
- **Where**: the start of the game
- **Diary**: "The good people of the wagon train hired me as their trail guide."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Good! Let’s continue. | +$500 | none | 0 |  |

### Wagon train morale is low

- **When**: not a Greenhorn (or on a stretch that takes the Greenhorn allowance away): morale under 25; once, until it climbs above 34
- **Where**: anywhere on the trail
- **Diary**: "Morale is very low. We are going to [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| **Continue** | - | none | 0 |  |
| Rest here awhile | rests (the rest dialog) | none | 0 with plenty of food, else -2 |  |

### You’ve been dismissed!

- **When**: after the low-morale warning, an Adventurer: morale under 10, or 5% a day
- **Where**: anywhere on the trail
- **Diary**: "I have been dismissed as captain. I will [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| Continue as a Greenhorn | you become a Greenhorn | none | +3 |  |

### You’ve been re-elected!

- **When**: more than 15 days after being dismissed: 3% a day
- **Where**: anywhere on the trail
- **Diary**: "The people in the wagon train had the good judgement to reelected me as captain. I will [option]."

| Option | Effect | Risk | Morale | Notes |
| ------ | ------ | ---- | ------ | ----- |
| **Accept position of captain** | you become an Adventurer again | none | +40 |  |
| Refuse position of captain | you stay a Greenhorn | none | +20 |  |

### You’ve been fired!

- **When**: after the low-morale warning, a Trail Guide: morale under 10, or 5% a day
- **Where**: anywhere on the trail
- **Effects**: the game is over: only Save diary and End Game
- **Diary**: "The people in the wagon train removed me from my position as trail guide."

## Never Triggered

The game handles these, but nothing posts them (the Crowd Control build can).

- **Sick Livestock**: Continue as usual; Rest here awhile; Continue at a slower pace; Abandon sick animal; Administer a dose of vinegar; Administer grease or lard
- **Indian Party Ahead**: Continue at a distance; Approach them; Wait to see what they do
- **@ Died**: Continue
- **Can’t Get Wagon Up The Hill**: Change method of going uphill; Lighten the load
- **Not Enough Money to Pay Toll**: Offer trade in lieu of toll; Leave and don’t pay
- **Sunday — All Stores Closed**: Wait until tomorrow; Oh - Never mind…
- **Alkali Sickness**: Continue as usual; Rest here awhile; Slow down; Administer a dose of vinegar; Administer flour and water; Administer grease or lard; Administer baking soda
- **Lost Supplies**: Continue; Rest here awhile
- **Wagon train morale is low**: Continue; Rest here awhile
- **The train is splitting here**: Continue
- **Other wagons wish to join you**: Let them join; Don’t let them join
