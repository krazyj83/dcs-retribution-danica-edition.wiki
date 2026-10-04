# Era-Correct Units

Units can only be bought once they're in service at the campaign's current date: no F-16 Block 50s in a 1985 campaign, by you or by the AI.

**Where to find it:** Settings → Campaign Management → General → **Restrict unit purchases by date** (on by default).

## How it works

- Every unit file in `resources/units` can give the year the unit (or variant) entered service: `introduced: 1991`.
- The date that counts is the **current campaign date**, which moves forward as the campaign goes on. A unit introduced in 1986 becomes buyable once the campaign reaches 1986.
- Units you already own stay. Only buying is blocked.
- Units with **no year** in their data are always allowed. That's about half the ground units and most ships, so the filter never blocks anything for lack of data.

## Where you'll see it

| Where | What happens |
|---|---|
| Base menu: ground units and aircraft | The unit shows **Not in service until 1991** in grey under its name, and its **+** button is greyed out. Hover the button for the same reason. |
| Squadron dialog | The buy button is greyed out; its tooltip gives the year. |
| Air Wing → add squadron | Aircraft not yet in service aren't offered. |
| Buying a SAM, EWR, ship or armour group on the map | Unit types not yet in service aren't in the type list. |
| AI purchases (REDFOR, and BLUEFOR when automated) | The AI only picks units in service, including the REDFOR adaptive planner's SHORAD and AAA buys. |

**Example**, a 1985 campaign with the *USA 2005* faction: of its 15 ground unit types, 10 aren't buyable yet (M1A2 Abrams 1992, M2A2 Bradley 1988, Stryker 2002…); LAV-25, HMMWVs, M270 MLRS and the M818 truck are. As the years pass, the rest unlock.

Tip: pick a faction that fits your start date (e.g. *USA 1990* for a late Cold War campaign) and the filter will rarely get in the way.

## Map periods

Each map depicts a period. The **New Game** wizard warns, under the calendar, when your start date is outside it, and suggests a date inside:

| Map | Period | Suggested date |
|---|---|---|
| Normandy, The Channel | 1939–1946 | 6 Jun 1944 |
| Marianas WWII | 1941–1946 | 15 Jun 1944 |
| Germany Cold War | 1947–1991 | 1 Jun 1985 |
| Afghanistan, Caucasus, Falklands, Iraq, Kola, Mariana Islands, Nevada, Persian Gulf, Sinai, Syria | 1950–today | a typical date per map |

The warning doesn't stop you: units work on any map at any date, but the towns and airfields won't match it.

**Limits:** introduction years come from the unit data, so a wrong or missing year in a unit file means a wrong or missing limit. Weapons have their own setting (*Restrict weapons by date*).
