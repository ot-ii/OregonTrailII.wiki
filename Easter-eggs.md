# Oregon Trail II - easter eggs, hidden features and leftovers

Found by searching the game's own code and the data files (`OREGONII.DAT`, `OREGONII.ENG`, the executable's resources). There are **no cheat codes**: nothing checks for special names, ages or key presses.

## Easter eggs and hidden features

- **"Dr. Wayne Studer Accused of Software Design!"** - Studer was the project director. The headline is built into the town-newspaper code and is shown when no dated headline qualifies, which means reading a town paper after December 1860. It is also written to the diary.
- **Joke newspaper headlines**, shown around their dates:
  - a fortune-teller predicting computing devices (1854)
  - a jackalope sighting
  - a counting pig, and a counting cow later exposed as a fraud
  - a cat sold for $100 and resold for $200
  - a mule that predicts the weather
  - a running "Nasty Jack Finley Gang" storyline
  - one about a "Mayor Stillman" - the same name as the credited musician Mark Stillman
  - the last one, "Farmer Claims Abduction by 'Little Green Men'", can never actually be shown in the original game.
- **Help > About credits** include a joke French film-credit section: "Oxen Programming: Blaise Pascal", "Gaffer: Jean-Paul Sartre", "Giant Inflatable Oxen: the Montgolfiers", "Oxen That Glow in the Dark: Marie Curie". "W. Mälcolm Düster" and "S. Douglás LeSprint" are anagrams of Studer and Splinter (the lead programmer).
- **Clicking the photo in the About box** swaps it for a hidden system-information panel.
- **A full 139-second narrated intro movie (`AVI\101.AVI`, 25 MB) that nothing plays.** The shipped default is a blank 0.3-second clip. The C implementation fixes allows playing through the file menu.
- **A diary line "Got a nasty splinter in my thumb"** - a nod to Splinter.

## Cut content still in the files
- **A debug menu that jumps straight to any of 34 towns and forts.** Its text is in the game data, but it is never added to the menu bar.
- **Joke credits from an old test app** in the program's resources: "Programming (and meowing): Rozi, Tralfaz", thanks to "Hormel (the SPAM Company!)", "This about-box is 100% dolphin free".
- **Unused pictures** (exported as `exporter\export\DAT\CBMP\<id>.png`):
  - **CBMP 11** - the framework team's credit card ("Bureaucrats: Craig Copley, John J. Krenz / Macintosh Laborers / Windows Laborers: Kevin Job, Douglas N. Wheeler"). Only the BBlocks framework's own About box loads it (`src\CAbout.cpp:110`), and OT2 replaces that About box with its own, so it never shows.
  - **CBMP 203** - a second team card ("Product Managers / ArtWork / Concept & Design / Programming / Sound & Special Effects / Testing", the same small team under every heading). Nothing references it.
  - **CBMP 202** - an early "OREGON TRAIL 2 – The Adventure Continues!" logo with a scrawled red "2".
  - **CBMP 0** - a placeholder river photo with a big red X.
  - **CBMP 2203_03** - An image for a hand drawn cart.
- **Two extra newspaper offices** (`DAT\SCENE\8406`, `8407`): complete newspaper scenes that no town links to. The six in use are Independence, St. Joseph, Nauvoo, Kanesville/Council Bluffs, Great Salt Lake City and Virginia City.
- **Close-range hunting sprites** for squirrel, rabbit and prairie dog; the game always keeps those animals at mid or far distance.
- **Other unused bits:** raft-game tiles, extra river-crossing videos, and a prototype conversation with the test line "Hi! I'm Magenta!".

## Developer leftovers
- **Internal build paths** (`C:\OREGON\…`, `C:\BBlocks\…`) that show up in fatal error boxes.
- **Debug messages** such as `Got MOUSEDOWN in state "NONE"`.
- **An error message from another MECC product:** "This copy of MathKeys has not been properly registered".
- **Macintosh system-info strings.**
- **Fragments of the Mac authoring tool's memory** in unused parts of the conversation data.
- **Typos:** "Wesport", "Dysentary", "Pnuemonia" (and "Food Poisioning", "Water poisioning" in the event titles).
