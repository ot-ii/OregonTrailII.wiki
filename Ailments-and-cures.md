# How ailments work
## Health and Stamina
Depending on the age, there is a health and stamina assigned to the person, the maximum health can drop to 700 and stamina to 70 (independent of age).
| Age | Max Health | Stamina |
| ------------- | ------------- | ------------- |
| 10 and under | 800 | 80 |
| 11-20 | 900 | 100 |
| 21-40 | 1000 | 100 |
| 41-50 | 900 | 80 |
| 51 and over | 800 | 70 |

## Stages
Each ailment goes through incubation (no damage), the acute stage, and recovery.

### Acute stage
When entering the acute stage there is an extra hit equal to the daily damage, if the health then falls below half of what it was, the patient worsens once, where a second collapse is fatal.

### Identification
With the [[Medical Skills | skills#medical]] the ailment will always be identified. Otherwise it is named only with the listed chance. If not, you see only some of the symptoms.

### Treatment effects
The option you choose can set the daily damage to the ailments low or high value, roll an immediate chance, and set a daily chance of a complication for as long as the acute stage lasts. A complication chance stays until another choice replaces it.

### Damage
Amount taken from the health per day, each day the person also regains their stamina minus the strain of pace and rations


# Generated data
This data is generated from the 1.3 dat file + code decisions. The **bold** option is the best option. The daily chances under caught by are rolled on travel days for each member but the leader.

## Injuries

### Accidental Gunshot

- **Incubation**: none
- **Acute**: 50-400 on the first day, then 50 per day for 5-100 day(s).
- **Recovery**: 25 damage per day for 5-14 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: 20% chance of sudden death when it strikes
- **Symptoms**: bleeding, pain
- **Caught by**: after every hunt, the leader only: 5%, 0.1% with the Sharpshooting skill; a rifle or shotgun sheath divides it by 10

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Infection ~5%-40% / ~2.5%-20% per day, x2 without soap | - | -5 |  |
| Rest here awhile | Infection ~5%-40% / ~2.5%-20% per day, x2 without soap | - | -2 | rest stop |
| Increase rations | Infection ~10%-80% / ~5%-40% per day, x2 without soap | - | -3 |  |
| **Clean and dress the wound** | Infection ~2.5%-20% / ~1%-8% per day, x2 without soap | - | -1 |  |
| **Treat with an antiseptic** | Infection ~2.5%-20% / ~1%-8% per day, x2 without soap | - | -1 | needs isopropyl alcohol or iodine or hydrogen peroxide or whiskey or brandy |
| Treat with an astringent | Infection ~2.5%-20% / ~1.6%-13.3% per day, x2 without soap | - | -2 | needs alum or witch hazel |
| Rub salt in the wound | Infection ~10%-80% / ~5%-40% per day, x2 without soap | - | -5 | needs salt |

### Animal Bite

- **Incubation**: none
- **Acute**: 25-100 on the first day, then 25-100 per day for 5-14 day(s).
- **Recovery**: 25 damage per day for 2-5 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: bleeding, discoloration, pain
- **Caught by**: after a hunt on stretches with biting animals, the leader only: 3%

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Infection ~2.5%-10% / ~1.2%-5% per day, x2 without soap | - | -5 | also Rabies 0.5% |
| Rest here awhile | Infection ~2.5%-10% / ~1.2%-5% per day, x2 without soap | - | -2 | rest stop; also Rabies 0.5% |
| Increase rations | Infection ~5%-20% / ~2.5%-10% per day, x2 without soap | - | -3 | also Rabies 0.5% |
| **Clean and dress the wound** | Infection ~1.2%-5% / ~0.5%-2% per day, x2 without soap | - | -1 | also Rabies 0.5% |
| **Treat with an antiseptic** | Infection ~1.2%-5% / ~0.5%-2% per day, x2 without soap | - | -1 | needs isopropyl alcohol or iodine or hydrogen peroxide or whiskey or brandy; also Rabies 0.5% |
| Treat with an astringent | Infection ~1.2%-5% / ~0.8%-3.3% per day, x2 without soap | - | -2 | needs alum or witch hazel; also Rabies 0.5% |
| Rub salt in the wound | Infection ~5%-20% / ~2.5%-10% per day, x2 without soap | - | -5 | needs salt; also Rabies 0.5% |

### Animal Mauling

- **Incubation**: none
- **Acute**: 50-400 on the first day, then 50 per day for 14-100 day(s).
- **Recovery**: 25 damage per day for 7-14 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: 10% chance of sudden death when it strikes
- **Symptoms**: bleeding, pain
- **Caught by**: after a hunt on stretches with bears or mountain lions, the leader only: 1%

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Infection ~5%-40% / ~2.5%-20% per day, x2 without soap | - | -5 | also Rabies 0.5% and Lockjaw 5% |
| Rest here awhile | Infection ~5%-40% / ~2.5%-20% per day, x2 without soap | - | -2 | rest stop; also Rabies 0.5% and Lockjaw 5% |
| Increase rations | Infection ~10%-80% / ~5%-40% per day, x2 without soap | - | -3 | also Rabies 0.5% and Lockjaw 5% |
| **Clean and dress the wound** | Infection ~2.5%-20% / ~1%-8% per day, x2 without soap | - | -1 | also Rabies 0.5% |
| **Treat with an antiseptic** | Infection ~2.5%-20% / ~1%-8% per day, x2 without soap | - | -1 | needs isopropyl alcohol or iodine or hydrogen peroxide or whiskey or brandy; also Rabies 0.5% |
| Treat with an astringent | Infection ~2.5%-20% / ~1.6%-13.3% per day, x2 without soap | - | -2 | needs alum or witch hazel; also Rabies 0.5% and Lockjaw 5% |
| Rub salt in the wound | Infection ~10%-80% / ~5%-40% per day, x2 without soap | - | -5 | needs salt; also Rabies 0.5% and Lockjaw 5% |

### Snakebite

- **Incubation**: none
- **Acute**: 50-100 on the first day, then 50-100 per day for 2-7 day(s).
- **Recovery**: 100 damage per day for 2-4 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: 5% chance of sudden death when it strikes; the first daily damage is 250
- **Symptoms**: blurred vision (90%), disorientation (90%), dryness of the mouth (90%), nausea and vomiting (90%), pain, slurred speech (75%), swelling and internal bleeding
- **Caught by**: each day with no snow and a high over 45°F: 1% on rattlesnake stretches, else 0.01%; doubled without boots, x1.5 with fewer pairs than people

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Death 25% / 25% once | set to 100 per day / - | -5 |  |
| Rest here awhile | Death 10% / 10% once | - | -3 | rest stop |
| Slow down | Death 20% / 20% once | set to 100 per day / - | -5 | slower travel |
| Increase rations | Death 20% / 20% once | set to 100 per day / - | -5 |  |
| **Use tourniquet/suction method** | none | set to 50 per day | -1 |  |
| Use antiseptic on the bite | Death 20% / 20% once | set to 100 per day / - | -3 | needs isopropyl alcohol or iodine or hydrogen peroxide or whiskey or brandy |
| Give patient lots of exercise | Death 90% / 90% once | set to 100 per day | -5 |  |

### Burns

- **Incubation**: none
- **Acute**: 50-300 on the first day, then 50-300 per day for 2-30 day(s).
- **Recovery**: 25 damage per day for 0-14 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: blistering (50%), pain, reddening
- **Caught by**: fighting fires: a prairie fire 20% (Continue) or 10% (Slow down), a wagon fire 20% (Put it out)

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Infection 10% / 5% per day, x2 without soap | set to 300 per day / - | -3 |  |
| Rest here awhile | Infection 5% / 2.5% per day, x2 without soap | - | -2 | rest stop |
| Increase rations | Infection 6% / 3% per day, x2 without soap | - | -2 |  |
| **Clean and bandage burns** | none | set to 50 per day | -1 |  |
| Apply aloe to burns | none | - | -2 | needs aloe vera ointment |
| **Apply antiseptic to burns** | none | set to 50 per day | -1 | needs isopropyl alcohol or iodine or hydrogen peroxide or whiskey or brandy |
| Apply grease or lard to burns | Infection 20% / 10% per day, x2 without soap | set to 300 per day / - | -3 | needs grease or lard |

### Concussion

- **Incubation**: none
- **Acute**: 75 on the first day, then 75 per day for 2-10 day(s).
- **Recovery**: 15 damage per day for 0-10 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: amnesia (1%), disorientation (50%), partial paralysis (1%), either dizziness (90%) or unconsciousness
- **Caught by**: 0.05% a day, and 10% of random accidents

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | none | - | -3 |  |
| **Rest here awhile** | none | - | -1 | rest stop |
| Slow down | none | - | -2 | slower travel |
| Increase rations | none | - | -2 |  |
| Administer laudanum | none | - | -2 | needs laudanum |
| **Use camphor for stimulation** | none | - | -1 | needs camphor; applies vinegar |
| Keep the patient very active | none | - | -4 | applies exercise |

### Cuts and Abrasions

- **Incubation**: none
- **Acute**: 25-400 on the first day, then 25 per day for 3-14 day(s).
- **Recovery**: 25 damage per day for 4-14 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: bleeding, discoloration, pain
- **Caught by**: 45% of random accidents

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Infection ~2.5%-40% / ~1.2%-20% per day, x2 without soap | - | -5 | also Lockjaw 5% |
| Rest here awhile | Infection ~2.5%-40% / ~1.2%-20% per day, x2 without soap | - | -2 | rest stop; also Lockjaw 5% |
| Increase rations | Infection ~5%-80% / ~2.5%-40% per day, x2 without soap | - | -3 | also Lockjaw 5% |
| **Clean and dress the wounds** | Infection ~1.2%-20% / ~0.5%-8% per day, x2 without soap | - | -1 |  |
| **Treat with an antiseptic** | Infection ~1.2%-20% / ~0.5%-8% per day, x2 without soap | - | -1 | needs isopropyl alcohol or iodine or hydrogen peroxide or whiskey or brandy |
| Treat with an astringent | Infection ~1.2%-20% / ~0.8%-13.3% per day, x2 without soap | - | -2 | needs alum or witch hazel; also Lockjaw 5% |
| Rub salt in the wounds | Infection ~5%-80% / ~2.5%-40% per day, x2 without soap | - | -5 | needs salt; also Lockjaw 5% |

### Internal Injuries

- **Incubation**: none
- **Acute**: 50-400 on the first day, then 50 per day for 5-21 day(s).
- **Recovery**: 25 damage per day for 5-14 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: 20% chance of sudden death when it strikes
- **Symptoms**: abdominal cramps (25%), chest pains (25%), coughing blood (50%), difficulty in breathing (50%), difficulty in swallowing (50%), disorientation (10%), dizziness (10%), fever (25%), nausea and vomiting (10%), pain, upset stomach (10%), weakness (50%)
- **Caught by**: 5% when a tipped, swamped or iced-in wagon is cleaned up; 5-10% in two other wagon mishaps

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Death 25% / 25% once | set to 400 per day / - | -4 |  |
| Rest here awhile | Death 10% / 10% once | - | -2 | rest stop |
| Slow down | Death 15% / 15% once | - | -3 | slower travel |
| Increase rations | Death 10% / 10% once | - | -3 |  |
| Make patient comfortable | Death 10% / 10% once | - | -2 | applies rest |
| **Administer laudanum** | Death 10% / 10% once | set to 50 per day | -2 | needs laudanum |
| Administer magnesia | Death 20% / 20% once | set to 400 per day | -5 | needs magnesia |

### Drowning

- **Incubation**: none
- **Acute**: 50-400 on the first day, then 50 per day for 1-3 day(s).
- **Recovery**: 25 damage per day for 1-3 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: 25% chance of sudden death when it strikes
- **Symptoms**: coughing, difficulty in breathing, weakness, either disorientation (50%) or unconsciousness
- **Caught by**: 29% when a wagon tips over or falls through the ice at a river and supplies are lost

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue | none | - | -4 |  |
| **Rest here awhile** | none | - | -2 | rest stop |

## Broken Bones

### Broken Arm

- **Incubation**: none
- **Acute**: 50 on the first day, then 50 per day for 30-50 day(s).
- **Recovery**: 10 damage per day for 5 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: discoloration, pain, weakness (75%)
- **Caught by**: a broken bone (0.01% a day, and 23% of random accidents) is an arm 35% of the time

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Infection 1% / 0.5% per day, x2 without soap | - | -3 |  |
| Rest here awhile | Infection 0.5% / 0.2% per day, x2 without soap | - | -2 | rest stop |
| Slow down | Infection 0.5% / 0.3% per day, x2 without soap | - | -2 | slower travel |
| Increase rations | Infection 0.5% / 0.2% per day, x2 without soap | - | -2 |  |
| **Set the bone and apply splint** | none | - | -1 | applies clean and dress |
| Apply camphor to the break | Infection 1% / 0.5% per day, x2 without soap | - | -3 | needs camphor |
| Exercise the broken bone | Infection 5% / 5% per day, x2 without soap | - | -5 |  |

### Broken Leg

- **Incubation**: none
- **Acute**: 50 on the first day, then 50 per day for 30-50 day(s).
- **Recovery**: 10 damage per day for 5 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: discoloration, pain, weakness (75%)
- **Caught by**: a broken bone (0.01% a day, and 23% of random accidents) is a leg 15% of the time

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Infection 1% / 0.5% per day, x2 without soap | - | -3 |  |
| Rest here awhile | Infection 0.5% / 0.2% per day, x2 without soap | - | -2 | rest stop |
| Slow down | Infection 0.5% / 0.3% per day, x2 without soap | - | -2 | slower travel |
| Increase rations | Infection 0.5% / 0.2% per day, x2 without soap | - | -2 |  |
| **Set the bone and apply splint** | none | - | -1 | applies clean and dress |
| Apply camphor to the break | Infection 1% / 0.5% per day, x2 without soap | - | -3 | needs camphor |
| Exercise the broken bone | Infection 5% / 5% per day, x2 without soap | - | -5 |  |

### Broken Foot

- **Incubation**: none
- **Acute**: 50 on the first day, then 50 per day for 30-50 day(s).
- **Recovery**: 10 damage per day for 5 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: discoloration, pain, weakness (75%)
- **Caught by**: a broken bone (0.01% a day, and 23% of random accidents) is a foot 15% of the time

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Infection 1% / 0.5% per day, x2 without soap | - | -3 |  |
| Rest here awhile | Infection 0.5% / 0.2% per day, x2 without soap | - | -2 | rest stop |
| Slow down | Infection 0.5% / 0.3% per day, x2 without soap | - | -2 | slower travel |
| Increase rations | Infection 0.5% / 0.2% per day, x2 without soap | - | -2 |  |
| **Set the bone and apply splint** | none | - | -1 | applies clean and dress |
| Apply camphor to the break | Infection 1% / 0.5% per day, x2 without soap | - | -3 | needs camphor |
| Exercise the broken bone | Infection 5% / 5% per day, x2 without soap | - | -5 |  |

### Broken Hip

- **Incubation**: none
- **Acute**: 50 on the first day, then 50 per day for 30-50 day(s).
- **Recovery**: 10 damage per day for 5 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: discoloration, pain, weakness (75%)
- **Caught by**: a broken bone (0.01% a day, and 23% of random accidents) is a hip 5% of the time

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Infection 1% / 0.5% per day, x2 without soap | - | -3 |  |
| Rest here awhile | Infection 0.5% / 0.2% per day, x2 without soap | - | -2 | rest stop |
| Slow down | Infection 0.5% / 0.3% per day, x2 without soap | - | -2 | slower travel |
| Increase rations | Infection 0.5% / 0.2% per day, x2 without soap | - | -2 |  |
| **Set the bone and apply splint** | none | - | -1 | applies clean and dress |
| Apply camphor to the break | Infection 1% / 0.5% per day, x2 without soap | - | -3 | needs camphor |
| Exercise the broken bone | Infection 5% / 5% per day, x2 without soap | - | -5 |  |

### Broken Wrist

- **Incubation**: none
- **Acute**: 50 on the first day, then 50 per day for 30-50 day(s).
- **Recovery**: 10 damage per day for 5 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: discoloration, pain, weakness (75%)
- **Caught by**: a broken bone (0.01% a day, and 23% of random accidents) is a wrist 30% of the time

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Infection 1% / 0.5% per day, x2 without soap | - | -3 |  |
| Rest here awhile | Infection 0.5% / 0.2% per day, x2 without soap | - | -2 | rest stop |
| Slow down | Infection 0.5% / 0.3% per day, x2 without soap | - | -2 | slower travel |
| Increase rations | Infection 0.5% / 0.2% per day, x2 without soap | - | -2 |  |
| **Set the bone and apply splint** | none | - | -1 | applies clean and dress |
| Apply camphor to the break | Infection 1% / 0.5% per day, x2 without soap | - | -3 | needs camphor |
| Exercise the broken bone | Infection 5% / 5% per day, x2 without soap | - | -5 |  |

## Sprains

### Sprained Wrist

- **Incubation**: none
- **Acute**: 50 on the first day, then 50 per day for 1-7 day(s).
- **Recovery**: 10 damage per day for 1-3 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: swollen, painful joint
- **Caught by**: a sprain (0.05% a day, and 22% of random accidents) is a wrist 20% of the time

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | none | - | -1 |  |
| Rest here awhile | none | - | 0 with plenty of food, else -1 | rest stop |
| Slow down | none | - | 0 | slower travel |
| **Immobilize affected joint** | none | - | +1 | applies clean and dress |
| **Soak in warm epsom saltwater** | none | - | +1 | needs epsom salts; applies clean and dress |
| Apply alchohol to the sprain | none | - | 0 | needs isopropyl alcohol or whiskey or brandy; applies antiseptic |
| Exercise the affected joint | none | - | -1 |  |

### Sprained Elbow

- **Incubation**: none
- **Acute**: 50 on the first day, then 50 per day for 1-7 day(s).
- **Recovery**: 10 damage per day for 1-3 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: swollen, painful joint
- **Caught by**: a sprain (0.05% a day, and 22% of random accidents) is an elbow 10% of the time

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | none | - | -1 |  |
| Rest here awhile | none | - | 0 with plenty of food, else -1 | rest stop |
| Slow down | none | - | 0 | slower travel |
| **Immobilize affected joint** | none | - | +1 | applies clean and dress |
| **Soak in warm epsom saltwater** | none | - | +1 | needs epsom salts; applies clean and dress |
| Apply alchohol to the sprain | none | - | 0 | needs isopropyl alcohol or whiskey or brandy; applies antiseptic |
| Exercise the affected joint | none | - | -1 |  |

### Sprained Knee

- **Incubation**: none
- **Acute**: 50 on the first day, then 50 per day for 1-7 day(s).
- **Recovery**: 10 damage per day for 1-3 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: swollen, painful joint
- **Caught by**: a sprain (0.05% a day, and 22% of random accidents) is a knee 10% of the time

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | none | - | -1 |  |
| Rest here awhile | none | - | 0 with plenty of food, else -1 | rest stop |
| Slow down | none | - | 0 | slower travel |
| **Immobilize affected joint** | none | - | +1 | applies clean and dress |
| **Soak in warm epsom saltwater** | none | - | +1 | needs epsom salts; applies clean and dress |
| Apply alchohol to the sprain | none | - | 0 | needs isopropyl alcohol or whiskey or brandy; applies antiseptic |
| Exercise the affected joint | none | - | -1 |  |

### Sprained Ankle

- **Incubation**: none
- **Acute**: 50 on the first day, then 50 per day for 1-7 day(s).
- **Recovery**: 10 damage per day for 1-3 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: swollen, painful joint
- **Caught by**: a sprain (0.05% a day, and 22% of random accidents) is an ankle 35% of the time

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | none | - | -1 |  |
| Rest here awhile | none | - | 0 with plenty of food, else -1 | rest stop |
| Slow down | none | - | 0 | slower travel |
| **Immobilize affected joint** | none | - | +1 | applies clean and dress |
| **Soak in warm epsom saltwater** | none | - | +1 | needs epsom salts; applies clean and dress |
| Apply alchohol to the sprain | none | - | 0 | needs isopropyl alcohol or whiskey or brandy; applies antiseptic |
| Exercise the affected joint | none | - | -1 |  |

### Sprained Shoulder

- **Incubation**: none
- **Acute**: 50 on the first day, then 50 per day for 1-7 day(s).
- **Recovery**: 10 damage per day for 1-3 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: swollen, painful joint
- **Caught by**: a sprain (0.05% a day, and 22% of random accidents) is a shoulder 25% of the time

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | none | - | -1 |  |
| Rest here awhile | none | - | 0 with plenty of food, else -1 | rest stop |
| Slow down | none | - | 0 | slower travel |
| **Immobilize affected joint** | none | - | +1 | applies clean and dress |
| **Soak in warm epsom saltwater** | none | - | +1 | needs epsom salts; applies clean and dress |
| Apply alchohol to the sprain | none | - | 0 | needs isopropyl alcohol or whiskey or brandy; applies antiseptic |
| Exercise the affected joint | none | - | -1 |  |

## Diseases

### Bad Cold

- **Incubation**: 1-4 day(s)
- **Acute**: 75 on the first day, then 75 per day for 7-21 day(s).
- **Recovery**: 15 damage per day for 4-10 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: coughing, fever (75%), headaches (75%), runny nose, sneezing, sore throat (90%)
- **Caught by**: each day: 0.01% with any clothing, 0.5% without; +0.5% each for a high under 45°F and rain or snow today, and then also for missing winter gear and for no matches; doubled when health is under 800

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Pneumonia 0.5% / 0.3% per day, x10 over 50 | - | 0 with plenty of food, else -1 |  |
| Rest here awhile | Pneumonia 0.5% / none per day, x10 over 50 | - | 0 with plenty of food, else -1 | rest stop |
| Slow down | Pneumonia 0.2% / 0.1% per day, x10 over 50 | - | 0 with plenty of food, else -1 | slower travel |
| Increase rations | Pneumonia 0.1% / none per day, x10 over 50 | - | 0 with plenty of food, else -1 |  |
| **Increase fluid intake** | Pneumonia only over 50: 1% / 1% per day | - | 0 |  |
| Administer vinegar | Pneumonia 0.2% / 0.1% per day, x10 over 50 | - | 0 | needs vinegar |
| Administer olive oil | Pneumonia 0.5% / 0.3% per day, x10 over 50 | - | -1 | needs olive oil |

### The Grippe

- **Incubation**: 2-4 day(s)
- **Acute**: 100-150 on the first day, then 100-150 per day for 3-7 day(s).
- **Recovery**: 50 damage per day for 2-5 day(s).
- **Identification**: 89% without the Medical skill, always with it
- **Special**: once in a lifetime
- **Symptoms**: chills (90%), fatigue, fever, headaches, muscle aches (90%), runny nose (90%), sore throat (90%), weakness
- **Caught by**: each day: November-February 0.3%, October and March 0.1%, otherwise never; +0.2% without winter gear, +0.4% with no clothing; doubled when health is under 700

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Pneumonia 0.5% / 0.3% per day, x10 over 50 | set to 150 per day | -4 |  |
| **Rest here awhile** | Pneumonia 0.1% / none per day, x10 over 50 | set to 100 per day | -1 | rest stop |
| Slow down | Pneumonia 0.3% / 0.2% per day, x10 over 50 | - | -3 | slower travel |
| Increase fluid intake | Pneumonia 0.3% / 0.1% per day, x10 over 50 | - | -2 |  |
| Administer vinegar | Pneumonia 0.3% / 0.2% per day, x10 over 50 | - | -2 | needs vinegar |
| Administer lecithin | Pneumonia 0.1% / none per day, x10 over 50 | - | -1 | needs lecithin |
| Administer quinine | Pneumonia 0.5% / 0.3% per day, x10 over 50 | - | -4 | needs quinine |

### Pneumonia

- **Incubation**: 18-24 day(s)
- **Acute**: 200 on the first day, then 200 per day for 7-14 day(s).
- **Recovery**: 50 damage per day for 14-35 day(s).
- **Identification**: 89% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: chest pains, fatigue, fever, headaches, muscle aches, sore throat (90%), either coughing (50%) or coughing blood
- **Caught by**: a complication of a bad cold, the grippe, measles, scarlet fever, smallpox or typhoid fever, by the treatment chosen

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | none | - | -4 |  |
| **Rest here awhile** | none | - | -1 | rest stop |
| Slow down | none | - | -2 | slower travel |
| Increase rations | none | - | -2 |  |
| Administer laudanum | none | - | -2 | needs laudanum |
| **Keep the patient warm and dry** | none | - | -1 | applies control the fever |
| Keep the patient cool and moist | none | - | -4 |  |

### Consumption

- **Incubation**: 7-120 day(s)
- **Acute**: 25-150 on the first day, then 25-150 per day for 14-500 day(s).
- **Recovery**: 25 damage per day for 14-500 day(s).
- **Identification**: 74% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: chest pains, weight loss, either coughing (30%) or coughing blood
- **Caught by**: each cold (high under 45°F), wet day: 0.01%, 0.03% when health is under 600

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | none | set to 150 per day / - | -4 |  |
| **Rest here awhile** | none | set to 25 per day | -1 | rest stop |
| Slow down | none | - | -2 | slower travel |
| Increase rations | none | - | -2 |  |
| Administer laudanum | none | - | -2 | needs laudanum |
| **Keep patient warm and dry** | none | set to 25 per day | -1 |  |
| Keep patient cool and moist | none | set to 150 per day / - | -5 |  |

### Diphtheria

- **Incubation**: 5-14 day(s)
- **Acute**: 100-250 on the first day, then 100-250 per day for 7-14 day(s).
- **Recovery**: 50 damage per day for 7-14 day(s).
- **Identification**: 50% without the Medical skill, always with it
- **Special**: once in a lifetime; 35-75% of people start immune; quarantine: while a member shows its symptoms, "Pass quarantine" is closed
- **Symptoms**: fatigue, fever, sore throat, weakness
- **Caught by**: each day: 0.05% aged 10 and under, else 0.01%

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | none | set to 250 per day / - | -4 |  |
| **Rest here awhile** | none | set to 100 per day | -1 | rest stop |
| Slow down | none | - | -2 | slower travel |
| Increase rations | none | - | -2 |  |
| Increase fluid intake | none | - | -1 | applies Duffy's elixir |
| Administer vinegar | none | - | -2 | needs vinegar |
| Administer Dover's Powder | none | set to 250 per day | -4 | needs Dover's Powder |

### Cholera

- **Incubation**: 1-3 day(s)
- **Acute**: 50-100 on the first day, then 50-100 per day for 2-7 day(s).
- **Recovery**: 50 damage per day for 2-7 day(s).
- **Identification**: 89% without the Medical skill, always with it
- **Special**: 20% chance of sudden death when it strikes; the first daily damage is 200; quarantine: while a member shows its symptoms, "Pass quarantine" is closed
- **Symptoms**: cold, withered skin, dehydration (90%), disorientation (50%), drop in blood pressure (75%), muscle cramps, nausea and vomiting, sudden severe diarrhea, thirst
- **Caught by**: each day: 0-0.8%, +0.2% each for a wetter month than normal, a game started after April, one started after May, and a train of more than 100 people; divided by 4 off cholera stretches, doubled on them in 1849, 1850 and 1852

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Death 10% / 10% once | set to 100 per day / - | -4 |  |
| **Rest here awhile** | Death 5% / 5% once | set to 50 per day | -2 | rest stop |
| Increase rations | Death 10% / 10% once | set to 100 per day / - | -2 |  |
| Administer peppermint | Death 5% / 5% once | - | -1 | needs peppermint; applies fluids |
| Administer laudanum | Death 20% / 20% once | - | -2 | needs laudanum; applies peppermint |
| Administer epsom salts | Death 10% / 10% once | set to 50 per day | -1 | needs epsom salts; applies laudanum |

### Dysentery

- **Incubation**: 0-7 day(s)
- **Acute**: 25-150 on the first day, then 25-150 per day for 2-7 day(s).
- **Recovery**: 25 damage per day for 2-7 day(s).
- **Identification**: 89% without the Medical skill, always with it
- **Special**: relapses after 7-21 day(s) until a treatment ends the relapses; quarantine: while a member shows its symptoms, "Pass quarantine" is closed
- **Symptoms**: abdominal cramps, dehydration (90%), sudden severe diarrhea
- **Caught by**: each day: 0-0.4%, +0.1% each for a wetter month than normal, a high over 80°F, a game started in May or later, and a train of more than 100 people

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | keeps relapsing 10% / 5% | - | -4 |  |
| **Rest here awhile** | ends the relapses | set to 25 per day | -1 | rest stop |
| Increase rations | keeps relapsing 20% / 10% | - | -1 |  |
| **Increase fluid and salt intake** | ends the relapses | set to 25 per day | -1 | needs salt |
| Administer laudanum | ends the relapses | set to 25 per day | -2 | needs laudanum |
| **Administer peppermint** | ends the relapses | set to 25 per day | -1 | needs peppermint; applies vinegar |
| Administer magnesia | keeps relapsing 30% / 20% | - | -4 | needs magnesia |

### Typhoid Fever

- **Incubation**: 10-14 day(s)
- **Acute**: 50-200 on the first day, then 50-200 per day for 18-28 day(s).
- **Recovery**: 25 damage per day for 10-14 day(s).
- **Identification**: 74% without the Medical skill, always with it
- **Special**: quarantine: while a member shows its symptoms, "Pass quarantine" is closed
- **Symptoms**: body aches, coughing (90%), digestive problems (90%), fever, headaches, insomnia (90%), loss of appetite (90%), nosebleeds (75%), red skin rash, weakness, either constipation (50%) or diarrhea
- **Caught by**: each day: 0.01%

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Pneumonia 1% / 0.5% per day, x10 over 50 | set to 200 per day / - | -4 |  |
| **Rest here awhile** | Pneumonia only over 50: 1% / 1% per day | set to 50 per day | -1 | rest stop |
| Slow down | none | - | -2 | slower travel |
| Increase rations | Pneumonia 0.5% / 0.2% per day, x10 over 50 | - | -2 |  |
| **Try to control the fever** | none | set to 50 per day | -1 |  |
| Administer laudanum | Pneumonia 0.5% / 0.3% per day, x10 over 50 | - | -2 | needs laudanum |
| Apply aloe to the skin rash | Pneumonia 1% / 0.5% per day, x10 over 50 | set to 200 per day | -3 | needs aloe vera ointment |

### Typhus

- **Incubation**: 7-14 day(s)
- **Acute**: 50-200 on the first day, then 50-200 per day for 14-16 day(s).
- **Recovery**: 25 damage per day for 5-7 day(s).
- **Identification**: 50% without the Medical skill, always with it
- **Special**: quarantine: while a member shows its symptoms, "Pass quarantine" is closed
- **Symptoms**: chills, fever, generalized pain, headaches, loss of appetite (90%), rash over most of the body, total prostration (90%)
- **Caught by**: each day: 0.01%

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | none | set to 200 per day / - | -4 |  |
| **Rest here awhile** | none | set to 50 per day | -1 | rest stop |
| Slow down | none | - | -2 | slower travel |
| Increase rations | none | - | -2 |  |
| Administer laudanum | none | - | -2 | needs laudanum |
| Apply aloe to the skin rash | none | set to 200 per day | -3 | needs aloe vera ointment |
| Keep patient cool and moist | none | set to 200 per day / - | -5 |  |

### Mountain Fever

- **Incubation**: 7-14 day(s)
- **Acute**: 100-200 on the first day, then 100-200 per day for 10-14 day(s).
- **Recovery**: 25 damage per day for 7-21 day(s).
- **Identification**: 50% without the Medical skill, always with it
- **Special**: once in a lifetime
- **Symptoms**: chills, fever, headaches, insomnia (90%), loss of appetite (90%), spotty skin rash on ankles and wrists, weakness
- **Caught by**: each day on mountain-fever stretches: May-July 0.03%, August-October 0.01%

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | none | set to 200 per day / - | -4 |  |
| **Rest here awhile** | none | set to 100 per day | -1 | rest stop |
| Slow down | none | - | -2 | slower travel |
| Increase rations | none | - | -2 |  |
| **Try to control the fever** | none | set to 100 per day | -1 |  |
| Treat the skin rash with aloe | none | - | -2 | needs aloe vera ointment |
| Administer magnesia | none | set to 200 per day | -4 | needs magnesia |

### Malaria

- **Incubation**: 12-30 day(s)
- **Acute**: 50-200 on the first day, then 50-200 per day for 7-14 day(s).
- **Recovery**: 25 damage per day for 7-14 day(s).
- **Identification**: 50% without the Medical skill, always with it
- **Special**: relapses after 7-21 day(s) until a treatment ends the relapses
- **Symptoms**: chills, fever, profuse sweating, severe, continuous headache
- **Caught by**: each day: 0.05%, 0.15% for 7 days after mosquitoes

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | keeps relapsing 50% / 25% | - | -4 |  |
| Rest here awhile | keeps relapsing 10% / 5% | set to 50 per day | -2 | rest stop |
| Slow down | keeps relapsing 30% / 20% | - | -2 | slower travel |
| Increase rations | keeps relapsing 30% / 15% | - | -1 |  |
| **Administer quinine** | ends the relapses | set to 50 per day | 0 | needs quinine |
| Administer sassafras | keeps relapsing 50% / 30% | - | -1 | needs sassafras |
| Administer magnesia | keeps relapsing 50% / 30% | - | -2 | needs magnesia |

### Measles

- **Incubation**: 7-14 day(s)
- **Acute**: 100-200 on the first day, then 100-200 per day for 4-7 day(s).
- **Recovery**: 25 damage per day for 2-4 day(s).
- **Identification**: 89% without the Medical skill, always with it
- **Special**: once in a lifetime; 35-75% of people start immune; quarantine: while a member shows its symptoms, "Pass quarantine" is closed
- **Symptoms**: fever, red, splotchy skin rash, runny nose (90%), sensitivity of eyes to bright light (90%), sore throat (90%)
- **Caught by**: each day: 0.1% aged 10 and under, else 0.01%

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Pneumonia 1% / 0.5% per day, x10 over 50 | set to 200 per day / - | -4 |  |
| **Rest here awhile** | Pneumonia 0.1% / none per day, x10 over 50 | set to 100 per day | -1 | rest stop |
| Slow down | Pneumonia 0.5% / 0.3% per day, x10 over 50 | - | -2 | slower travel |
| Increase rations | Pneumonia 0.5% / 0.2% per day, x10 over 50 | - | -2 |  |
| **Increase fluid intake** | Pneumonia 0.1% / 0.1% per day, x10 over 50 | set to 100 per day | -1 |  |
| Treat the skin rash with aloe | Pneumonia 0.5% / 0.3% per day, x10 over 50 | - | -1 | needs aloe vera ointment |
| Administer epsom salts | Pneumonia 1% / 0.5% per day, x10 over 50 | set to 200 per day / - | -4 | needs epsom salts |

### Scarlet Fever

- **Incubation**: 2-7 day(s)
- **Acute**: 100-150 on the first day, then 100-150 per day for 4-7 day(s).
- **Recovery**: 25 damage per day for 7-14 day(s).
- **Identification**: 74% without the Medical skill, always with it
- **Special**: once in a lifetime; quarantine: while a member shows its symptoms, "Pass quarantine" is closed
- **Symptoms**: bright reddish rash on neck and chest, face flushed red, fever, headaches, nausea and vomiting (30%), sore throat, swollen, sore gums (75%)
- **Caught by**: each day: 0.05% aged 10 and under, else 0.01%

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Pneumonia 1% / 0.5% per day, x10 over 50 | set to 150 per day / - | -4 |  |
| **Rest here awhile** | Pneumonia only over 50: 1% / 1% per day | set to 100 per day | -1 | rest stop |
| Slow down | Pneumonia 0.5% / 0.3% per day, x10 over 50 | - | -2 | slower travel |
| Increase rations | Pneumonia 0.5% / 0.2% per day, x10 over 50 | - | -2 |  |
| **Increase fluid intake** | Pneumonia only over 50: 1% / 1% per day | set to 100 per day | -1 |  |
| **Administer laudanum** | Pneumonia only over 50: 1% / 1% per day | set to 100 per day | -1 | needs laudanum |
| Keep patient cool and moist | none | set to 150 per day / - | -5 |  |

### Smallpox

- **Incubation**: 10-16 day(s)
- **Acute**: 50-250 on the first day, then 50-250 per day for 10-14 day(s).
- **Recovery**: 25 damage per day for 4-7 day(s).
- **Identification**: 89% without the Medical skill, always with it
- **Special**: once in a lifetime; 1-20% of people start immune; quarantine: while a member shows its symptoms, "Pass quarantine" is closed
- **Symptoms**: fever, nausea and vomiting (30%), pus-filled lesions on the skin
- **Caught by**: each day: 0.01%

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Pneumonia 1% / 0.5% per day, x10 over 50 | set to 250 per day / - | -4 |  |
| **Rest here awhile** | Pneumonia only over 50: 1% / 1% per day | set to 50 per day | -1 | rest stop |
| Slow down | Pneumonia 0.5% / 0.3% per day, x10 over 50 | - | -2 | slower travel |
| Increase rations | Pneumonia 0.5% / 0.2% per day, x10 over 50 | - | -2 |  |
| Apply aloe to the skin lesions | Pneumonia 0.5% / 0.3% per day, x10 over 50 | - | -2 | needs aloe vera ointment |
| Use antiseptic on the skin lesions | Pneumonia 0.5% / 0.3% per day, x10 over 50 | - | -2 | needs isopropyl alcohol or iodine or hydrogen peroxide or whiskey or brandy |
| Administer epsom salts | Pneumonia 1% / 0.5% per day, x10 over 50 | set to 250 per day / - | -4 | needs epsom salts |

### Lockjaw

- **Incubation**: 2-90 day(s)
- **Acute**: 50-400 on the first day, then 50-400 per day for 4 day(s).
- **Recovery**: 50 damage per day for 7 day(s).
- **Identification**: 74% without the Medical skill, always with it
- **Special**: a shorter incubation makes it worse
- **Symptoms**: locking of jaw muscles, muscle spasms
- **Caught by**: 5% after cuts or a mauling is treated with anything but Clean and dress or an antiseptic

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | none | set to 400 per day / - | -4 |  |
| **Rest here awhile** | none | set to 50 per day | -2 | rest stop |
| Slow down | none | - | -3 | slower travel |
| Increase rations | none | set to 400 per day | -2 |  |
| **Make patient comfortable** | none | set to 50 per day | -2 | applies rest |
| **Administer laudanum** | none | set to 50 per day | -2 | needs laudanum |
| **Feed patient fluids** | none | set to 50 per day | -2 | applies rest |
| Administer epsom salts | none | set to 400 per day / - | -5 | needs epsom salts |

### Rabies

- **Incubation**: 28-42 day(s)
- **Acute**: 300-600 on the first day, then 300-600 per day for 500 day(s).
- **Recovery**: none
- **Identification**: 89% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: convulsions (90%), dementia (25%), difficulty in swallowing, foaming at the mouth (90%), insomnia (90%), irritability (90%), nervousness (90%), partial paralysis (25%), sense of panic upon seeing water (50%)
- **Caught by**: 0.5% when an animal bite or mauling is treated

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | none | set to 600 per day / - | -4 |  |
| Rest here awhile | none | set to 600 per day | -3 | rest stop |
| Slow down | none | set to 600 per day | -4 | slower travel |
| Increase rations | none | set to 600 per day | -3 |  |
| **Make patient comfortable** | none | set to 600 per day | -2 | stops for 24 hours; applies rest |
| **Administer laudanum** | none | set to 600 per day | -2 | needs laudanum |
| Administer magnesia | none | set to 600 per day | -4 | needs magnesia |
| Administer epsom salts | none | set to 600 per day / - | -4 | needs epsom salts |

## Cold, Food and Water

### Freezing

- **Incubation**: none
- **Acute**: 500 on the first day, then 500 per day for 1-3 day(s).
- **Recovery**: 50 damage per day for 1 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: 10% chance of sudden death when it strikes
- **Symptoms**: fatigue, severe, generalized frostbite, weakness
- **Caught by**: each day with a low under 20°F: 0.1% (0.5% snowbound), +0.5% with no clothing, +1% without winter gear, +0.5% with no matches; doubled after rain or snow

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue | Death 30% / 30% once | - | -2 |  |
| Rest here awhile | Death 20% / 20% once | - | -2 | rest stop |
| Slow down | Death 25% / 25% once | - | -2 | slower travel |
| **Stop and build a fire** | Death 10% / 10% once | - | 0 | needs matches or gunpowder; applies warm gradually |
| **Feed patient warm food** | Death 10% / 10% once | - | 0 |  |

### Frostbite

- **Incubation**: 0-1 day(s)
- **Acute**: 50 on the first day, then 50 per day for 1-3 day(s).
- **Recovery**: none
- **Identification**: 99% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: hardened skin, numbness (90%), sharp, prickling sensation on skin, swelling and blistering (30%)
- **Caught by**: each day with a high under 32°F: 0.1% (0.2% after rain or snow), 0.5% in a blizzard or with snow on the ground, 1% snowbound; +0.5% with no clothing, +2% without winter gear (else +1% without a blanket), +1% with no matches

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Gangrene 10% / 5% per day | - | -4 |  |
| Rest here awhile | Gangrene 1% / 0.5% per day | - | -2 | rest stop |
| Slow down | Gangrene 5% / 3% per day | - | -3 | slower travel |
| Increase rations | Gangrene 5% / 2.5% per day | - | -3 |  |
| **Gradually warm affected area** | none | - | -1 |  |
| Quickly warm affected area | Gangrene 5% / 3% per day | - | -3 |  |
| Rub affected area with snow | Gangrene 20% / 10% per day | - | -5 |  |

### Starvation

- **Incubation**: none
- **Acute**: 200 on the first day, then 200 per day for as long as its cause lasts.
- **Recovery**: 50 damage per day for 2-5 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: fatigue, weakness, weight loss
- **Caught by**: days in a row without food: aged under 18 or over 55 after more than 3-5, others after more than 5-8

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue | none | - | -5 |  |
| Rest here awhile | none | - | -5 | rest stop |
| Go hunting | none | - | -3 | needs a gun; goes hunting |
| **Kill a draft animal for food** | none | - | -2 | kills a draft animal for 100-250 lb of meat (200-300 with Cooking) |

### Thirst

- **Incubation**: 2-3 day(s)
- **Acute**: 200-500 on the first day, then 200-500 per day for as long as its cause lasts.
- **Recovery**: 25 damage per day for 1 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: chapped, cracked lips, dehydration, disorientation (10%)
- **Caught by**: on waterless stretches after 2 dry days: 25% per day of water short per person (each water keg holds 30 person-days, each canteen 4), certain at 4

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | none | - | -2 |  |
| Rest here awhile | none | - | -4 | rest stop |
| Go faster | none | - | -1 | faster travel |
| Go slower | none | - | -3 | slower travel |
| **Increase rations** | none | set to 200 per day | -1 |  |

### Scurvy

- **Incubation**: none
- **Acute**: 100 on the first day, then 100 per day for as long as its cause lasts.
- **Recovery**: 25 damage per day for 5-14 day(s).
- **Identification**: 50% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: irritability (90%), loosening and loss of teeth (90%), slow healing of wounds (50%), stiff, sore joints, swollen, bleeding gums
- **Caught by**: each day once the party's scurvy risk passes 60 (a roll of 60-100, averaged over three): the risk rises by 1 on each day without fruit or vegetables and falls by 1 on each day with them

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | none | - | -4 |  |
| Rest here awhile | none | - | -4 | rest stop |
| Slow down | none | - | -4 | slower travel |
| Increase rations | none | - | -3 |  |
| Go look for edible plants | none | - | -1 if plants are found, else -5 | stops for 24 hours; searches for fresh food |
| **Administer Dover's Powder** | none | - | -1 | needs Dover's Powder |
| Administer magnesia | none | - | -4 | needs magnesia |

### Beriberi

- **Incubation**: none
- **Acute**: 100 on the first day, then 100 per day for as long as its cause lasts.
- **Recovery**: 25 damage per day for 5-14 day(s).
- **Identification**: 25% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: digestive problems, loss of appetite, loss of reflexes (90%), muscle atrophy (50%), numbness (90%), weakness
- **Caught by**: each day once the party's beriberi risk passes 60 (a roll of 60-100, averaged over three): the risk rises by 1 on each day without meat, eggs, fish or milk and falls by 1 on each day with it

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | none | - | -4 |  |
| Rest here awhile | none | - | -4 | rest stop |
| Slow down | none | - | -4 | slower travel |
| Increase rations | none | - | -3 |  |
| Administer Duffy’s Elixer | none | - | -4 | needs Duffy's Elixir |
| Administer Dover's Powder | none | - | -4 | needs Dover's Powder |
| **Go hunting** | none | - | -2 | needs a gun; goes hunting |

### Food Poisoning

- **Incubation**: 0-1 day(s)
- **Acute**: 150 on the first day, then 150 per day for 1-3 day(s).
- **Recovery**: 50 damage per day for 1-2 day(s).
- **Identification**: 89% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: chills (75%), dehydration (50%), diarrhea, nausea and vomiting (90%), upset stomach, weakness (75%)
- **Caught by**: each day: 0-0.14%, +0.01% each for a night over 60°F, a day over 80°F, no matches and no cooking utensils, +0.1% on a day meat spoils; halved with the Cooking skill

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Dysentery 5% / 2.5% per day | - | -2 |  |
| **Rest here awhile** | none | - | -1 | rest stop |
| Increase rations | Dysentery 10% / 5% per day | - | -2 |  |
| **Increase fluid and salt intake** | none | - | -1 | needs salt |
| **Administer laudanum** | none | - | -1 | needs laudanum |
| **Administer peppermint** | none | - | -1 | needs peppermint |
| Administer epsom salts | Dysentery 20% / 10% per day | - | -3 | needs epsom salts |

### Alkali Sickness

- **Incubation**: none
- **Acute**: 100 on the first day, then 100 per day for 1-3 day(s).
- **Recovery**: 25 damage per day for 1 day(s).
- **Identification**: 50% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: generalized pain (90%), nausea and vomiting, total prostration (75%), upset stomach
- **Caught by**: each day on alkali stretches: 2% on the first day, then 0.2% a day

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Dysentery 5% / 2.5% per day | - | -3 |  |
| Rest here awhile | Dysentery 1% / 0.5% per day | - | -2 | rest stop |
| Increase rations | Dysentery 5% / 2.5% per day | - | -2 |  |
| **Administer a dose of vinegar** | none | - | -1 | needs vinegar |
| **Administer flour and water** | none | - | -1 | needs flour or cornmeal |
| **Administer grease or lard** | none | - | -1 | needs grease or lard |
| Administer baking soda | Dysentery 50% / 25% per day | - | -5 | needs saleratus [baking soda] |

### Water Poisoning

- **Incubation**: 0-1 day(s)
- **Acute**: 300 on the first day, then 300 per day for 1-2 day(s).
- **Recovery**: 50 damage per day for 1-2 day(s).
- **Identification**: 74% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: convulsions, difficulty in breathing (90%), generalized pain (90%)
- **Caught by**: each day on bad-water stretches: 5%, 50% for anyone with thirst

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | none | - | -3 |  |
| Rest here awhile | none | - | -2 | rest stop |
| Slow down | none | - | -2 | slower travel |
| Increase rations | none | - | -2 |  |
| **Administer peppermint** | none | - | -1 | needs peppermint |

## Complications

### Gangrene

- **Incubation**: 3-14 day(s)
- **Acute**: 300 on the first day, then 300 per day for as long as its cause lasts.
- **Recovery**: none
- **Identification**: 89% without the Medical skill, always with it
- **Special**: the daily damage changes by +50 each day while it is above 0
- **Symptoms**: spreading darkening of skin
- **Caught by**: a complication of frostbite or an infection, by the treatment chosen

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | none | set to 300 per day / - | -6 |  |
| Rest here awhile | none | set to 300 per day | -4 | rest stop |
| Slow down | none | set to 300 per day | -6 | slower travel |
| Increase rations | none | set to 300 per day | -4 |  |
| **Amputate the affected limb** | becomes a Wound (amputation) | - | -3 |  |
| Apply sulfur to the wound | none | set to 300 per day | -6 | needs sulfur |
| Administer Duffy’s Elixer | none | set to 300 per day | -6 | needs Duffy's Elixir |

### Infection

- **Incubation**: 1-5 day(s)
- **Acute**: 50-200 on the first day, then 50-200 per day for 3-30 day(s).
- **Recovery**: 25 damage per day for 2-7 day(s).
- **Identification**: 89% without the Medical skill, always with it
- **Special**: -
- **Symptoms**: discoloration, fever (10%), pain (50%), reddening
- **Caught by**: a complication of wounds, burns and broken bones, by the treatment chosen

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Gangrene 5% / 2.5% per day | set to 200 per day / - | -4 |  |
| Rest here awhile | Gangrene 1% / 0.5% per day | - | -2 | rest stop |
| Increase rations | Gangrene 1% / 0.5% per day | - | -2 |  |
| **Clean and dress wound** | none | set to 50 per day | -1 |  |
| **Apply sulfur to wound** | none | set to 50 per day | -1 | needs sulfur |
| **Apply antiseptic to wound** | none | set to 50 per day | -1 | needs isopropyl alcohol or iodine or hydrogen peroxide or whiskey or brandy |
| Rub salt in the wound | Gangrene 5% / 3% per day | set to 200 per day / - | -5 | needs salt |

### Wound

- **Incubation**: none
- **Acute**: 250 on the first day, then 250 per day for 14-28 day(s).
- **Recovery**: 25 damage per day for 7-14 day(s).
- **Identification**: 99% without the Medical skill, always with it
- **Special**: the daily damage changes by -50 each day while it is above 50
- **Symptoms**: bleeding, pain, swelling and internal bleeding (50%)
- **Caught by**: amputating for gangrene

| Option | Complication / Death Risk | Damage | Morale | Notes |
| ------ | ------------------------- | ------ | ------ | ----- |
| Continue as usual | Infection 10% / 5% per day, x2 without soap | set to 250 per day / - | -4 |  |
| Rest here awhile | Infection 5% / 2.5% per day, x2 without soap | - | -3 | rest stop |
| Administer laudanum | Infection 5% / 3% per day, x2 without soap | set to 250 per day | -2 | needs laudanum |
| **Clean and dress the wound** | none | set to 250 per day | -1 |  |
| **Apply sulfur to the wound** | none | set to 250 per day | -1 | needs sulfur |
| **Use an antiseptic on the wound** | none | set to 250 per day | -1 | needs isopropyl alcohol or iodine or hydrogen peroxide or whiskey or brandy |
| Rub salt in the wound | Infection 20% / 10% per day, x2 without soap | set to 250 per day / - | -5 | needs salt |
