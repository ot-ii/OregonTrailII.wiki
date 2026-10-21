# Oregon Trail II: Hills and Slopes

How steep hills work. The resulting Tipped Wagon event is in [[Events]].

## How a hill works

A hill is a trail stretch of its own. You cannot just roll onto it: the wagon stops at the bottom or top and the hill menu comes up. Each way of getting over it is one roll:

- **Success:** the wagon goes on along the stretch.
- **Failure:** the wagon tips over (the **Tipped Wagon** event, below) and you are still at the hill, with the menu back to try again.

An attempt costs no time of its own, only the Tipped Wagon event and resting do.

## The menu

| Option | Uphill | Downhill | Shown when |
| ------ | :----: | :------: | ---------- |
| Check the hill’s conditions | yes | yes | always: shows the description, and every attempt at this hill is 10 points better from then on |
| Wait/Rest here | yes | yes | always |
| Continue up / down the hill | yes | yes | steepness 1-3 |
| Double-team and continue | yes | | steepness 1-4 |
| Lock the wheels and continue | | yes | steepness 1-4 |
| Anchor wagon and continue | | yes | always |
| Use ropes or chains | yes | yes | you carry a rope or a chain (neither is used up) |
| Lighten your wagon load | yes | yes | always: opens the drop dialog |
| See who’s around | yes | yes | always |

"Check the conditions" lasts until you leave the hill (or load a saved game).

## Success chances

The chance for each way, by steepness, before the modifiers below:

**Uphill**

| Method | 1 | 2 | 3 | 4 | 5 |
| ------ | -: | -: | -: | -: | -: |
| Continue up | 97% | 75% | 50% | - | - |
| Double-team | 97% | 92% | 75% | 50% | - |
| Ropes or chains | 75% | 75% | **97%** | **92%** | **85%** |

**Downhill**

| Method | 1 | 2 | 3 | 4 | 5 |
| ------ | -: | -: | -: | -: | -: |
| Continue down | 97% | 75% | 50% | - | - |
| Lock the wheels | 97% | 92% | 75% | 50% | - |
| Anchor wagon | 97% | 92% | 87% | 75% | 50% |
| Ropes or chains | 75% | 75% | 75% | **95%** | **90%** |

"-": the option is not offered at that steepness. Ropes are the best choice only on steep hills, on gentle ones they are worse than simply continuing.

### Modifiers

Subtracted from the chance above, they add up.

| Condition | Change |
| --------- | -----: |
| Conditions not checked | -10% |
| The animals are straining (the load is heavy for the team) | -25% |
| Muddy trail, or any snow on the ground | -25% |
| A Conestoga wagon in the party | -15% |

So checking the conditions first is always worth it, and so is lightening the load until the team pulls easily. A muddy or snowy hill is the one modifier you can wait out with "Wait/Rest here". A Conestoga's -15 never goes away: with mud and a heavy load, continuing up a steepness 2 hill drops from 75% to 10%, or 0% without checking.

Even the best case leaves a 3% chance of tipping.

## When it fails: the Tipped Wagon

A failed attempt posts the **Tipped Wagon** event ([[Events]]). It loses some of everything you carry: each unit of each item is lost with a chance of half of (0-20 + 5 × steepness)%:

| Steepness | Chance to lose each unit |
| --------- | ------------------------ |
| 1 | 2-12% |
| 2 | 5-15% |
| 3 | 7-17% |
| 4 | 10-20% |
| 5 | 12-22% |

Righting the wagon then takes a day, or half a day with a rope or chain (see [[Events]]).

## The description

"Check the conditions" shows one of 30 lines: uphill or downhill, then steepness 1-5, in three versions:

- **icy** when there is any snow on the ground,
- otherwise **muddy** when the trail is muddy,
- otherwise **dry**.

The wording tells you the steepness: "doesn’t look very steep" / "isn’t very steep" (1), "fairly steep" (2), "steep" (3), "very steep" (4), "extremely steep" (5). The muddy and icy lines also tell you the -25 applies.

**Uphill**

| Steepness | Dry | Muddy | Icy (snow) |
| :-------: | --- | ----- | ---------- |
| 1 | The path up the hill doesn’t look very steep. | The way up the hill is muddy, but not very steep. | The trail up the hill isn't very steep, but it’s icy. |
| 2 | The way up the hill appears fairly steep. | The trail up the hill is muddy and fairly steep. | The path up the hill is icy and fairly steep. |
| 3 | The trail up the hill looks steep. | The path up the hill looks steep and muddy. | The way up the hill looks steep and icy. |
| 4 | The climb looks as though it will be very steep. | This climb appears to be very steep, and the path is muddy. | The climb looks very steep, and the path is icy. |
| 5 | This ascent appears extremely steep. | The ascent is extremely steep, and the path is muddy. | This ascent is extremely steep, and the way up is icy. |

**Downhill**

| Steepness | Dry | Muddy | Icy (snow) |
| :-------: | --- | ----- | ---------- |
| 1 | The path down the hill doesn’t look very steep. | The way down the hill is muddy, but not very steep. | The trail down the hill isn't very steep, but it’s icy. |
| 2 | The way down the hill appears fairly steep. | The trail down the hill is muddy and fairly steep. | The path down the hill is icy and fairly steep. |
| 3 | The trail down the hill looks steep. | The path down the hill looks steep and muddy. | The way down the hill appears steep and icy. |
| 4 | The way down looks as though it will be very steep. | This descent appears to be very steep, and the path is muddy. | The route down looks very steep, and the path is icy. |
| 5 | This descent appears extremely steep. | The way down is extremely steep, and the path is muddy. | This hill is extremely steep, and the way down is icy. |

## Every hill

| Stretch | Hill | Way | Steepness | Menu |
| ------: | ---- | --- | :-------: | ---- |
| 57 | California Hill | up | 1 | hill |
| 60 | Windlass Hill | down | 1 | hill |
| 112 | Rocky Ridge | up | 2 | hill |
| 148 | Big Hill | down | 3 | hill |
| 170 | Rock Creek Gorge | down | 2 | hill |
| 207 | Grande Ronde Valley | down | 1 | hill |
| 214 | Blue Mountains | up | 2 | hill |
| 244 | Deschutes Hill | up | 1 | hill |
| 256 | Devil’s Half Acre | up | 3 | hill |
| 261 | Laurel Hill | down | 4 | hill |
| 370 | Terrace Canyon | up | 2 | hill |
| 397 | Pratt’s Pass Canyon | up | 2 | hill |
| 399 | Dixie Hollow | down | 2 | hill |
| 403 | Big Mountain Descent | down | 2 | hill |
| 411 | Steep Hill | up | 4 | hill |
| 436 | Puddle Valley Knolls | down | 1 | hill |
| 443 | Toano Range | up | 2 | mountain |
| 483 | Sierra Nevadas | up | 3 | mountain |
| 489 | Rock Wall Ascent | up | 5 | hill |
| 528 | Granite Mountain | up | 2 | hill |
| 530 | Granite Mountain Pass | down | 2 | hill |
| 545 | Sinker Creek Butte | up | 1 | hill |
| 596 | Warner Mountains | up | 2 | mountain |
| 598 | Willow Creek Hill | down | 1 | hill |
| 613 | Siskiyou Mountains | up | 2 | mountain |
| 617 | Emigrant Creek Hill | down | 1 | hill |
| 640 | West Carson River Canyon | up | 2 | hill |
| 650 | Sierra Nevadas | up | 3 | mountain |
| 661 | Cold Stream Canyon | up | 1 | hill |
| 747 | Little Dutch Hollow | up | 2 | hill |
| 749 | Emigrant Hill | down | 1 | hill |
| 755 | Grizzly Ridge | down | 4 | hill |

The "mountain" menu is the hill menu with "mountain" in its labels. It works the same. The data also has mountain-down and canyon menus (`10039`, `10050`, `10051`) that no stretch uses.

**The hardest hills:**

- **Rock Wall Ascent** (up, 5): only ropes or chains can get you up (85%, 75% unchecked). Without a rope or chain the menu has no way up at all.
- **Steep Hill** (up, 4): double-team 50% or ropes 92%.
- **Laurel Hill** and **Grizzly Ridge** (down, 4): lock the wheels 50%, anchor 75%, ropes 95%.

## Other effects of hills

- An uphill stretch adds 1 per 1000 a day to the chance that the animals get exhausted (as rough, mountain and sandy ground do).
- The hill music plays on uphill and downhill stretches.
- The "Can’t Get Wagon Up The Hill" event (change method or lighten the load) exists in the game but is never posted.
