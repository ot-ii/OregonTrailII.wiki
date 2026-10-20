# Oregon Trail II: Store Items

Every one of the game's 213 catalog items, with what it actually does in the game, read from the reconstructed game code and the item catalog (`OREGONII.DAT` INVIT 2100). Prices and weights are the base catalog values, stores charge their own markups. "No effect" means the item only has trade value and weight (it still counts toward the final score as loose value). Treatment details are in [[Ailments and cures]]. Event details in [[Events]].

## How items work

**Food.** Each day the party needs (living members) * ration units: bare bones 1, meager 2, filling 3. Without any cookware *7/6; with the Cooking skill *5/6. That many units are eaten from each of five groups in turn: **seasoning → other foods (dairy, drinks, sweeteners, preserves) → produce → meat → grain**. Each group that is missing makes the later groups eat more (+25% after seasoning, +33% after other, +50% after produce, *2 after meat, compounding), so a varied larder lasts much longer. Units differ in size: most grain, meat and produce are 4 oz a unit, butter/coffee/honey/syrup/tea/salt/sugar 0.5 oz, spices about 0.03 oz.
- **Spoilage:** perishable food loses a day of shelf life on each day above 45°F, two above 80°F, at zero the whole stack is thrown out and that day food poisoning is more likely. Each batch keeps its own clock. Seasonings, feed, gunpowder and tobacco never spoil.
- **Scurvy and beriberi:** a day on which anti-scurvy food is eaten lowers the scurvy risk by 1, otherwise it rises by 1 (beriberi the same with anti-beriberi food). Illness starts once the risk passes 60–100.
- **Morale:** 20 lb of food or less per person −2 a day, no food −8, no produce −1.
- **Never eaten:** candy, licorice and garlic count as food (for "has food", spoilage and score) but are never actually eaten.

**Clothing.** Having **at least one** clothing item avoids +30 daily health drain and makes colds 50 times rarer, with less grippe, frostbite and freezing. **Winter gear** (blankets, winter coats, scarves, mittens, boots, long underwear, any mix) should number at least one per person: without it colds, grippe, frostbite (+2%) and freezing (+1%) are all more likely, missing a blanket adds +1% frostbite. Every 30 days there is a 50% chance a random clothing item wears out, halved by the Sewing skill and again by a sewing supply.

**Cookware** (the items marked *Cookware*): having any one avoids eating 7/6 as much food. Never used up.

**Treatments.** A treatment option in an illness or injury menu is greyed out unless you carry one of its items, and uses one dose (the number of doses per item is given).

## Food, animals, wagons, guns and clothing

| Item | Price | Weight | Use in game |
|---|---|---|---|
| 6-oz. bottle of allspice | $0.06 | 0.375 lb | Seasoning: eaten daily (210 units a bottle); having seasoning makes the other food last 25% longer. Never spoils. |
| 6-oz. bottle of anise | $0.08 | 0.375 lb | Seasoning (as allspice). |
| pound of bacon | $0.05 | 1 lb | Meat; prevents beriberi. Keeps 150 days. |
| 6-oz. bottle of basil | $0.07 | 0.375 lb | Seasoning (as allspice). |
| 5-lb. tin of biscuits | $0.90 | 5 lb | Grain. Keeps 300 days. |
| blouse | $0.39 | 0.5 lb | Clothing. |
| bonnet | $0.99 | 0.5 lb | Clothing. |
| pair of boots | $2.00 | 5 lb | Clothing and winter gear. **Snakebite *2 with no boots**, *1.5 with fewer pairs than people. |
| box of 20 bullets | $1.79 | 10 lb | Rifle and pistol ammunition: 1 per shot, at most 20 per hunt. |
| pound of butter | $0.25 | 1 lb | Other food. Keeps 60 days. |
| pound of candy | $0.80 | 1 lb | Counts as food but is **never eaten**. Keeps 150 days. |
| 8-oz. can of sardines | $0.20 | 0.5 lb | Other food. Keeps 300 days. |
| dollar | $1.00 | 0 | Cash. |
| pound of celery | $0.04 | 1 lb | Produce (does not prevent scurvy). Keeps 60 days. |
| pound of cheese | $0.32 | 1 lb | Other food. Keeps 100 days. |
| chicken | $2.00 | 2 lb | Lays eggs every day water is available (half to all of your hens); 3% a day one dies. |
| 6-oz. bottle of cinnamon | $0.06 | 0.375 lb | Seasoning. |
| 6-oz. bottle of cloves | $0.06 | 0.375 lb | Seasoning. |
| pound of coffee beans | $0.08 | 1 lb | Other food. Keeps 150 days. |
| Conestoga wagon | $100.00 | 1400 lb | Wagon, carries 5000 lb. **Breaks down twice as often**; −15% on steep hills, −10% fording or floating. |
| 10-lb. sack of cornmeal | $0.90 | 10 lb | Grain. Keeps 100 days. Treatment: Alkali Sickness "flour and water" (**best**). |
| 5-lb. tin of crackers | $1.00 | 5 lb | Grain. Keeps 300 days. |
| dress | $1.49 | 4 lb | Clothing. |
| 10-lb. sack of dried beans | $0.30 | 10 lb | Produce; prevents scurvy. Keeps 250 days. |
| 5-lb. tin of dried bread | $1.10 | 5 lb | Grain. Keeps 250 days. |
| 5-lb. sack of dried fruit | $0.30 | 5 lb | Produce; prevents scurvy. Keeps 250 days. |
| 5-lb. sack of dried vegetables | $0.20 | 5 lb | Produce; prevents scurvy. Keeps 250 days. |
| egg | $0.01 | 2 oz | Meat group; prevents beriberi. Keeps 3 days. Laid by chickens. |
| pound of fish | $0.08 | 1 lb | Meat; prevents beriberi. Keeps 15 days. From fishing. |
| fishing net | $1.39 | 0.5 lb | Lets you catch fish on rest days (all fishing gear works the same). |
| fishing pole | $0.69 | 0.5 lb | Fishing gear (as the net). |
| fishing spear | $0.98 | 1.25 lb | Fishing gear (as the net). |
| 10-lb. sack of flour | $0.20 | 10 lb | Grain. Keeps 100 days. Treatment: Alkali Sickness "flour and water" (**best**). |
| pound of fresh butter | $0.25 | 1 lb | Other food. Keeps 7 days. Made by the butter churn. |
| pound of fresh fruit | $0.07 | 1 lb | Produce; prevents scurvy. Keeps 8 days. From foraging. |
| pound of fresh vegetables | $0.07 | 1 lb | Produce; prevents scurvy. Keeps 8 days. From foraging. |
| 5-lb. sack of garlic | $0.85 | 5 lb | Counts as food but is **never eaten**. Keeps 60 days. |
| 6-oz. bottle of ginger | $0.30 | 0.375 lb | Seasoning. |
| 25-lb. keg of gunpowder | $5.50 | 25 lb | **Needed to hunt at all**: 1 unit per shot (800 per keg). Can light a fire for Freezing when you have no matches. |
| pound of ham | $0.15 | 1 lb | Meat; prevents beriberi. Keeps 150 days. |
| handcart | $20.00 | 100 lb | A wagon with no cargo rating in the data; how it travels is unclear. |
| hat | $0.99 | 0.5 lb | Clothing. |
| bale of hay | $4.98 | 50 lb | Animal feed: on stretches with no grass each animal eats half a bale a day; without feed, animals tire far more often. "Gather hay" at some stops gives about a bale per animal. |
| 16-oz. jar of honey | $0.19 | 1 lb | Other food. Keeps 300 days. |
| horse | $75.00 | 0 | Draft animal: fastest (speed 40) but carries least (280 lb easy, 350 strained), suffers in cold, needs feed, most likely to run off. |
| horse | $125.00 | 0 | Duplicate entry that the game never uses (every "horse" is the $75 one). |
| horse | $175.00 | 0 | Duplicate entry, never used. |
| 8-oz. jar of horseradish | $0.32 | 0.5 lb | Seasoning. |
| 5-lb. slab of lard | $0.30 | 5 lb | Other food. Keeps 150 days. Treatment (as grease): Alkali Sickness **best**, Burns **harmful**. |
| large farmwagon | $75.00 | 1000 lb | Wagon, carries 4000 lb. |
| 1-lb. jar of licorice | $0.16 | 1 lb | Counts as food but is **never eaten**. Keeps 100 days. |
| pair of long underwear | $0.49 | 3 lb | Clothing and winter gear. |
| 16-oz. tin of maple syrup | $0.10 | 1 lb | Other food. Keeps 300 days. |
| pound of meat | $0.06 | 1 lb | Meat; prevents beriberi. Keeps 15 days. From hunting, pigs and dead animals. |
| milk cow | $50.00 | 0 | Gives 1–3 gallons of milk a day per cow (1 after day 100) at the 8-hour pace with water; 2% a day one dies. Not a draft animal. |
| gallon of milk | $0.25 | 8 lb | Other food; prevents beriberi. Keeps 3 days. A butter churn turns it into butter. |
| pair of mittens | $0.58 | 1 lb | Clothing and winter gear. |
| 16-oz. jar of molasses | $0.03 | 1 lb | Other food. Keeps 300 days. |
| mule | $40.00 | 0 | Draft animal: speed 30, carries 320 lb easy (400 strained), handles heat, rarely steps in holes. |
| mule | $80.00 | 0 | Duplicate entry, never used. |
| mule | $120.00 | 0 | Duplicate entry, never used. |
| 6-oz. bottle of mustard | $0.06 | 0.375 lb | Seasoning. |
| 6-oz. bottle of nutmeg | $0.07 | 0.375 lb | Seasoning. |
| 20-lb. sack of oats | $3.99 | 20 lb | Animal feed (as hay): feeds 5 animal-days. |
| 10-lb. sack of onions | $0.90 | 10 lb | Produce; prevents scurvy. Keeps 60 days. |
| ox | $10.00 | 0 | Draft animal: slowest (speed 25) but strongest (600 lb easy, 750 strained), cold-hardy, needs little feed, least likely to run off; tires at a fast pace. Can break a yoke. |
| ox | $20.00 | 0 | Duplicate entry, never used. |
| ox | $30.00 | 0 | Duplicate entry, never used. |
| pair of pants | $0.89 | 1.5 lb | Clothing. |
| pound of pemmican | $0.20 | 1 lb | Meat; prevents beriberi. Keeps 250 days. |
| 8-oz. bottle of pepper | $0.03 | 0.5 lb | Seasoning. |
| petticoat | $1.85 | 1.5 lb | Clothing. |
| 25-lb. keg of pickles | $1.00 | 25 lb | Other food; prevents scurvy. Keeps 300 days. |
| pig | $20.00 | 0 | Butchered automatically for 20–40 lb of meat when you have food but no meat. |
| pistol | $14.99 | 1.25 lb | Hunting weapon (damage 25, uses bullets); lets you choose "Go hunting". |
| 20-lb. sack of potatoes | $0.39 | 20 lb | Produce. Keeps 60 days. |
| 5-lb. tin of preserved potatoes | $0.25 | 5 lb | Produce. Keeps 250 days. |
| 8-oz. jar of preserves | $0.09 | 0.5 lb | Other food. Keeps 300 days. |
| raincoat | $2.89 | 3 lb | Clothing only (no rain effect). |
| 10-lb. sack of rhubarb | $0.69 | 10 lb | Produce (does not prevent scurvy). Keeps 60 days. |
| 20-lb. sack of rice | $0.99 | 20 lb | Grain. Keeps 100 days. |
| rifle | $19.99 | 5.75 lb | Hunting weapon (damage 80, uses bullets); lets you choose "Go hunting". |
| 6-oz. bottle of rosemary | $0.19 | 0.375 lb | Seasoning. |
| 6-oz. bottle of sage | $0.12 | 0.375 lb | Seasoning. |
| 3-lb. box of saleratus | $0.29 | 3 lb | Other food; never spoils. Treatment: Alkali Sickness "baking soda" (**harmful**, 25–50% dysentery a day). |
| 10-lb. sack of salt | $0.49 | 10 lb | Seasoning, and **salts meat and fish** (1 unit per 8 lb) so they keep 100 days instead of 15. Treatment: "fluid and salt" for Dysentery/Food Poisoning (**best**); "rub salt in the wound" (**harmful**). |
| pound of salt pork | $0.10 | 1 lb | Meat; prevents beriberi. Keeps 100 days. |
| pound of salted fish | $0.08 | 1 lb | Meat; prevents beriberi. Keeps 100 days. |
| pound of salted meat | $0.06 | 1 lb | Meat; prevents beriberi. Keeps 100 days. |
| set of clothing | $9.99 | 5 lb | Clothing (counts as one item). |
| shirt | $0.45 | 0.5 lb | Clothing. |
| pair of shoes | $1.00 | 3 lb | Clothing only (not boots). |
| 10-lb. sack of shot | $0.40 | 10 lb | Shotgun ammunition: 1 unit per shot (20 per sack), at most 10 per hunt. |
| shotgun | $19.99 | 7 lb | Hunting weapon (damage 10, but hits anywhere on the animal; uses shot); lets you choose "Go hunting". |
| skirt | $0.89 | 1.5 lb | Clothing. |
| small farmwagon | $60.00 | 800 lb | Wagon, carries 3000 lb. |
| 1-lb. tin of smoked salmon | $0.99 | 1 lb | Meat; prevents beriberi. Keeps 300 days. |
| pair of socks | $0.19 | 0.5 lb | Clothing. |
| 10-lb. sack of sugar | $4.39 | 10 lb | Seasoning (320 units a sack). |
| pound of tea | $0.55 | 1 lb | Other food; never spoils. |
| 30-lb. keg of vinegar | $0.85 | 30 lb | Other food; prevents scurvy. Keeps 300 days. Treatment: Alkali Sickness (**best**), Bad Cold, The Grippe, Diphtheria (weak). |
| gallon of water | $1.00 | 8 lb | Eaten as ordinary food; **does not help with thirst** (only water kegs and canteens do). |
| winter coat | $9.97 | 5 lb | Clothing and winter gear. |
| winter scarf | $0.99 | 0.5 lb | Clothing and winter gear. |
| 5-lb. box of yeast cake | $0.54 | 5 lb | Other food. Keeps 300 days. |
| blanket | $1.99 | 6 lb | Winter gear; without a blanket frostbite is +1% a day even with other winter gear. |

**Hunting.** You need gunpowder plus a rifle or pistol with bullets, or a shotgun with shot. Each hunt allows at most 20 bullets or 10 shot. You can carry back at most 160–240 lb of meat (80–120 lb alone), salted if you have salt.

**Wagons.** The daily broken-wheel chance grows with time on the trail and jumps when the load reaches the wagon's capacity. Every wagon's own weight counts toward the load.


## Medicine, tools, household goods and spare parts

| Item | Price | Weight | Use in game |
|---|---|---|---|
| 8-oz. jar of aloe vera | $0.17 | 0.5 lb | Treatment ("aloe vera ointment", 32 doses). **Never the best choice.** Burns: no benefit (−2 morale). Measles, Mountain Fever, Smallpox rash: weak. **Harmful** for Typhoid Fever and Typhus (damage set to 200/day). |
| 8-oz. bottle of alum | $0.09 | 0.5 lb | Astringent (16 doses; used before witch hazel). "Treat with an astringent" for gunshot, bite, mauling, cuts: middling (more infection than antiseptic or cleaning). |
| 16-oz. bottle of ammonia | $0.11 | 1 lb | No effect (trade value / weight only). |
| anvil | $10.00 | 100 lb | Wagon repair (wheel, axle, tongue, yoke): **+5%** success. Not used up. |
| ax | $0.98 | 5 lb | Fallen Timbers "Try to clear the path": any of ax / hatchet / pick ax / saw makes it **40% instead of 0%**. |
| banjo | $4.50 | 5 lb | No effect (trade value / weight only). |
| 5-lb. bag of beads | $0.85 | 5 lb | No effect (trade value / weight only). |
| 16-oz. box of borax | $0.30 | 1 lb | No effect (trade value / weight only). |
| 16-oz. bottle of brandy | $0.37 | 1 lb | Antiseptic and "alcohol for the sprain" (16 doses) - see isopropyl alcohol. |
| bridle | $1.10 | 2 lb | Animals wander off **half as often** (same as a spare harness; they don't stack). |
| yard of brown muslin cloth | $0.15 | 0.375 lb | Sewing: halves how often clothing wears out (50% → 25% every 30 days; 12.5% with the Sewing skill). Not used up. [^1] |
| butcher knife | $0.67 | 1.75 lb | Cookware (see notes). |
| butter churn | $1.79 | 20 lb | Turns milk into fresh butter each day (2 milk → 1 butter), if you have a milk cow. |
| 4-oz. bottle of calomel | $0.10 | 0.25 lb | No effect (trade value / weight only). |
| 8-oz. bottle of camomile | $0.08 | 0.5 lb | No effect (trade value / weight only). |
| 4-oz. bottle of camphor | $0.20 | 0.25 lb | Treatment (8 doses). Concussion "Use camphor for stimulation": **best**. Broken bone "Apply camphor to the break": poor (infection risk; the splint is better). |
| dozen candles | $1.20 | 4 lb | No effect (trade value / weight only). |
| canteen | $0.34 | 0.5 lb | Thirst: each canteen covers **4 person-days** without water. |
| 4-oz. bottle of capsicum | $0.12 | 0.25 lb | No effect (trade value / weight only). |
| cast iron stove | $15.99 | 430 lb | No effect (trade value / weight only). |
| 16-oz. bottle of castor oil | $0.35 | 1 lb | No effect (trade value / weight only). |
| 30-foot length of chain | $1.59 | 33 lb | Righting a tipped/swamped/iced wagon takes **half a day** instead of a full day (and 1 less morale). Unlocks "Use ropes or chains" on steep hills. Never used up. Does not help the quicksand rescue. |
| checkers board and set | $0.20 | 1 lb | No effect (trade value / weight only). |
| coffee mill | $0.44 | 3 lb | Cookware. |
| coffee pot | $0.37 | 1 lb | Cookware. |
| compass | $3.45 | 0.25 lb | No effect (trade value / weight only). |
| 8-oz. jar of dandelion | $0.06 | 0.5 lb | No effect (trade value / weight only). |
| deck of playing cards | $1.25 | 0.25 lb | No effect (trade value / weight only). |
| 8-oz. box of Dover's Powder | $0.25 | 0.5 lb | Treatment (16 doses). Scurvy: **best** (tied). Beriberi: no benefit. **Harmful** for Diphtheria. |
| 8-oz. bottle of Duffy's Elixir | $0.29 | 0.5 lb | Treatment (16 doses). Beriberi and Gangrene: no benefit. |
| Dutch oven | $1.55 | 10 lb | Cookware. |
| 12-oz. bottle of epsom salts | $0.36 | 0.75 lb | Treatment (24 doses). Sprain "Soak in warm epsom saltwater": **best**. Cholera: worse than resting. **Harmful** for Food Poisoning, Lockjaw, Measles, Smallpox. |
| fiddle | $11.50 | 3 lb | No effect (trade value / weight only). |
| flute | $0.49 | 1 lb | No effect (trade value / weight only). |
| frying pan | $0.23 | 5 lb | Cookware. |
| grandfather clock | $55.69 | 140 lb | No effect (trade value / weight only). |
| 10-lb. jar of grease | $0.10 | 10 lb | Halves the breakdown chance of the weather choices. Treatment (20 doses): Alkali Sickness "Administer grease or lard": **best**; Burns "Apply grease or lard": **harmful**. |
| guitar | $2.50 | 5 lb | No effect (trade value / weight only). |
| hammer | $0.49 | 3 lb | Wagon repair **+5%**. Not used up. |
| harmonica | $0.99 | 0.5 lb | No effect (trade value / weight only). |
| hatchet | $0.78 | 3 lb | Fallen Timbers clearing (same as the ax). |
| hope chest | $4.94 | 45 lb | No effect (trade value / weight only). |
| hunting knife | $0.75 | 1 lb | Cookware. |
| 8-oz. bottle of hydrogen peroxide | $0.26 | 0.5 lb | Antiseptic (32 doses) - see isopropyl alcohol (not usable on sprains). |
| 4-oz. bottle of iodine | $0.29 | 0.25 lb | Antiseptic (16 doses) - see isopropyl alcohol (not usable on sprains). |
| 4-oz. bottle of ipecac | $0.20 | 0.25 lb | No effect (trade value / weight only). |
| 16-oz. bottle of isopropyl alcohol | $0.10 | 1 lb | Antiseptic (32 doses; used first). **Best** for gunshot, bite, mauling, cuts, burns, infection and wounds, and it prevents lockjaw. **Harmful** on a snakebite (20% death; use the tourniquet). Smallpox lesions: mediocre. Sprain "Apply alcohol": no benefit. |
| 4-oz. box of James Fever Powder | $0.50 | 0.25 lb | No effect (trade value / weight only). |
| kettle | $0.89 | 7 lb | Cookware. |
| kitchen cupboard | $6.25 | 130 lb | No effect (trade value / weight only). |
| ladle | $0.11 | 0.5 lb | Cookware. |
| lantern | $0.45 | 2 lb | No effect (trade value / weight only). |
| 16-oz. tin of lantern oil | $0.80 | 1 lb | No effect (trade value / weight only). |
| 4-oz. bottle of laudanum | $0.38 | 0.25 lb | Treatment (16 doses). **Best** for Internal Injuries, Food Poisoning, Lockjaw; stops dysentery relapses. Neutral for Concussion, Consumption, Pneumonia, Typhus; weak for Typhoid, Wound. **Harmful** for Cholera (20% death vs 5% resting). |
| 6-oz. bottle of lecithin | $0.24 | 0.375 lb | Treatment (12 doses). The Grippe: nearly as good as resting. |
| 8-oz. bottle of linseed oil | $0.10 | 0.5 lb | No effect (trade value / weight only). |
| 12-oz. bottle of magnesia | $0.36 | 0.75 lb | Treatment (12 doses). **Always poor or harmful**: Dysentery, Internal Injuries (20% death), Malaria, Mountain Fever, Scurvy, Rabies. |
| box of matches | $0.25 | 0.5 lb | Freezing "Stop and build a fire" (50 matches; uses 1): **best**. Having none raises the daily risk of bad cold, frostbite (+1%), freezing (+0.5%) and food poisoning. Also counts as cookware. |
| 30-yard spool of mending yarn | $0.02 | 0.5 lb | Sewing: halves clothing wear (same as muslin cloth). [^1] |
| mirror | $0.10 | 3 lb | No effect (trade value / weight only). |
| pound of nails | $0.04 | 1 lb | Wagon repair **+5%**. Not used up. |
| 16-oz. bottle of olive oil | $0.72 | 1 lb | Treatment (32 doses). Bad Cold: poor. |
| pack saddle | $12.29 | 30 lb | No effect (trade value / weight only). |
| pail | $0.49 | 3 lb | No effect (trade value / weight only). |
| pan | $0.12 | 4 lb | Cookware. |
| 4-oz. bottle of peppermint | $0.19 | 0.25 lb | Treatment (8 doses). **Best** for Dysentery (stops relapses), Food Poisoning and Water Poisoning; Cholera: as good as resting. |
| pick ax | $0.99 | 4 lb | Clears **both** Fallen Timbers and Fallen Rocks (40%). |
| pitchfork | $1.09 | 4 lb | No effect (trade value / weight only). |
| plow | $8.89 | 105 lb | No effect (trade value / weight only). |
| pocket watch | $9.97 | 0.25 lb | No effect (trade value / weight only). |
| pot | $0.89 | 5 lb | Cookware. |
| 4-oz. bottle of quinine | $1.59 | 0.25 lb | Treatment (16 doses). Malaria: **best** (stops relapses). The Grippe: poor. |
| rifle or shotgun sheath | $0.85 | 1 lb | Hunting accident chance **÷10**: 5% → 0.5% per hunt (0.01% with Sharpshooting). |
| rocking chair | $1.65 | 10 lb | No effect (trade value / weight only). |
| 30-foot length of rope | $0.58 | 2.25 lb | Quicksand rescue **75% instead of 25%**. Righting a wagon in half a day (as chain). Unlocks "Use ropes or chains" on steep hills and canyons: up 75–97%, down 75–95% success by steepness (vs 0% for continuing on the steepest). Never used up. |
| saddle | $29.98 | 42 lb | No effect (trade value / weight only). |
| saddle blanket | $2.59 | 6 lb | No effect (not counted as a blanket). |
| 4-oz. bottle of sarsaparilla | $0.89 | 0.25 lb | No effect (trade value / weight only). |
| 6-oz. bottle of sassafras | $0.06 | 0.375 lb | Treatment (12 doses). Malaria: poor. |
| saw | $0.89 | 3 lb | Fallen Timbers clearing; wagon repair **+5%**. |
| set of china | $11.89 | 50 lb | No effect (trade value / weight only). |
| set of cooking utensils | $3.99 | 27 lb | Cookware. Without it, slightly more food poisoning. |
| set of eating utensils | $0.87 | 4 lb | Cookware. |
| shovel | $0.99 | 5 lb | Fallen Rocks clearing (40%). |
| skillet | $0.79 | 5 lb | Cookware. |
| 10-bar box of soap | $0.49 | 6 lb | **Without soap, every infection chance from wounds, bites, burns and broken bones is doubled.** Never used up. |
| spare horse or mule harness | $23.99 | 25 lb | Animals wander off **half as often** (same as a bridle). |
| spare horseshoe | $0.29 | 0.5 lb | No effect (trade value / weight only). |
| spare ox yoke | $4.48 | 25 lb | Broken Yoke: replaces it (also used automatically after a failed repair). |
| spare wagon axle | $7.50 | 20 lb | Broken Axle: replaces it. End score 3 points each. |
| spare wagon tongue | $8.50 | 35 lb | Broken Tongue: replaces it. End score 3 points each. |
| spare wagon wheel | $10.00 | 10 lb | Broken Wheel: replaces it. End score 3 points each. |
| 4-oz. bottle of spearmint | $0.16 | 0.25 lb | No effect (trade value / weight only). |
| 6-oz. bottle of sulfur | $0.07 | 0.375 lb | Treatment (12 doses). **Best** for Infection and Wound. Gangrene: no benefit. |
| table | $6.45 | 85 lb | No effect (trade value / weight only). |
| tent | $4.98 | 27 lb | No effect (trade value / weight only). |
| thermometer | $1.00 | 0 lb | No effect (trade value / weight only). |
| tin cup | $0.22 | 0.5 lb | Cookware. |
| tin plate | $0.19 | 0.5 lb | Cookware. |
| 5-lb. sack of tobacco | $0.99 | 5 lb | No effect (trade value / weight only). |
| 16-oz. bottle of turpentine | $0.67 | 1 lb | Halves the breakdown chance of the weather choices (on top of grease). |
| umbrella | $1.35 | 3 lb | No effect (trade value / weight only). |
| wagon cover | $7.50 | 9 lb | No gameplay effect; end score 3 points. |
| washboard | $0.33 | 2 lb | No effect (trade value / weight only). |
| water keg | $0.99 | 5 lb | Thirst: each keg covers **30 person-days** without water. |
| gallon jug of whiskey | $0.20 | 8 lb | Antiseptic and "alcohol for the sprain" (64 doses) - see isopropyl alcohol. |
| 8-oz. bottle of witch hazel | $0.16 | 0.5 lb | Astringent (16 doses; used only without alum) - see alum. |

[^1] In the original game a bug made clothing wear out only on the first day, so sewing supplies never mattered; the modified build fixes this.
