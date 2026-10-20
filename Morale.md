# Oregon Trail II: Morale

- **Range:** -50 to 100. Every change is clamped to that range.
- **Start:** 90, for every occupation and difficulty.
- **Event and treatment choices:** the values per choice are in [[Events]] and [[Ailments and cures]]. This page lists everything outside of those.

## Every day

These apply once a day, on travel days and resting days alike, except the muddy trail, which is checked on travel days only. The food, water and health conditions are the status-bar warnings.

| Condition | Morale | When it counts |
| --------- | ------ | -------------- |
| Low food | -2 | you have food, but 20 lb or less per living person |
| No food | -8 | no food at all |
| No fresh produce | -1 | you have food, but no fruit or vegetables |
| No water | -2 | on a stretch where thirst can strike, on a day with no rain or snow, outside a town |
| Poor health | -2 | the living members average health is under 400 |
| Muddy trail | -1 | a travel day on a trail stretch (not rough or sandy ground, no snow) after a wetter-than-normal month or heavy rain in the last two days. The day's travel is also capped at half |
| Resting with plenty of food | +2 | the day ends while resting, with more than 20 lb of food per living person |

The worst ordinary day is -13: no food, no water, poor health and a muddy trail.

## Every 7 days

On every 7th day of the journey:

| Who | Morale |
| --- | ------ |
| Musical skill in the party | +2 |
| Cooking skill in the party | +1 |
| Pastor occupation | +2 |

They stack, for up to +5 a week. **Items do nothing:** playing cards, checkers, the fiddle, banjo, guitar, flute and harmonica share an item group that no code ever checks, and the musical skill needs no instrument.

## Conversations

| What | Morale |
| ---- | ------ |
| Opening a conversation | +1 |
| Opening the same conversation as last time | -1 |

Only the previous conversation is remembered: any other conversation gives +1, even one heard before, so talking to people in turn keeps adding; opening the same one twice in a row costs 1. Every different conversation also scores 1 point at the end.

**Trade requests:** two Indian conversations end with a request for goods ("My chief is interested in…" and "We would be grateful if you could spare…"). Trading gives **+10**, refusing **-10**.

## Events

Most trail events change morale through the choice you make. The full tables are in [[Events]]; the general pattern:

- **Weather** (blizzards, storms, and the like): about +1 or +2 for pushing on or slowing down, -2 when that breaks the wagon. Waiting is +1 with plenty of food, else -1, and repeats each day you wait.
- **Obstacles, breakdowns, and losses**: mostly 0 to -3, depending on the choice and whether an accident happens.
- **Mosquitoes**: -1, whatever you choose.
- **A member has died**: -7 with a proper burial. Continuing at once loses **a third of the current morale** (-30 from 90).
- **Drowning**: -4 to continue, -2 to rest.
- **Wagon train morale is low** (the warning below): Continue 0, Rest here awhile 0 with plenty of food, else -2.
- **Dismissed** (as an Adventurer): +3 as you become a Greenhorn.
- **Re-elected**: +40 to accept and become an Adventurer again, +20 to refuse.

Choices that wait or rest repeat for up to 8 days while there is plenty of food, and their morale applies each day.

## Illness and injury

Every ailment's menu has a morale value per treatment, from **+1** (cleaning and dressing a sprain) to **-6** (most choices for gangrene); most are -1 to -4, and a harmful remedy is usually -4 or -5. A deadly ailment then costs morale again through the "A member has died" event. Per-treatment values are in [[Ailments and cures]].

The Medical skill does not change these morale values; it lowers the risks behind them.

## What morale changes

| Morale | Effect |
| ------ | ------ |
| 81-100 | status shows high morale |
| 51-80 | no morale warning on the status bar |
| 41-50 | status shows fair morale |
| 26-40 | status shows low morale |
| 25 or less | status shows very low morale |
| under 25 | **the low-morale warning** (once, until morale climbs above 34) |
| after the warning, until morale is above 34 | each travel day: **removed from command** when morale is under 10, otherwise a **5% chance** a day |

These checks run on travel days only; resting does not roll them.

Losing command depends on your level:

- **Adventurer**: dismissed and becomes a Greenhorn (+3 morale). More than 15 days later, a 3% chance each day to be re-elected (+40 to accept, +20 to refuse).
- **Trail Guide**: fired, and **the game ends** (the menu only offers Save diary and End Game).
- **Greenhorn**: none of this happens, unless the stretch takes away the Greenhorn allowance.

So once morale falls under 25, getting it back above 34 is what stops the daily 5% roll.

Morale has no effect on travel speed, health, illness or prices.

## Final score

Morale at the end of the game adds to the score's "misc" points (before the occupation multiplier):

| Morale | Points |
| ------ | ------ |
| above 80 | +100 |
| 61-80 | +75 |
| 41-60 | +50 |
| 21-40 | +25 |
| 10-20 | 0 |
| 0-9 | -50 |
| -10 to -1 | -75 |
| under -10 | -100 |

In the original game the -75 and -100 steps can never apply (they sit behind the "not below 10" test), so anything under 10 scores -50 there, in the re-work this is fixed.
