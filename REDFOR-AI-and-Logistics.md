# REDFOR AI and Logistics

REDFOR moves ground units to where they're needed, changes what it buys based on how you fly, and is limited by its own fuel and ammunition.

**Where to find it:** Settings → Campaign Management → **REDFOR Logistics** (all on by default). Every option is listed in [[Settings Reference]].

## Need-based resupply

Each turn REDFOR moves ground units from bases above their target to bases below it.

- **Targets:** 20 ground units at a front-line base, 6 at a rear base (both 0–200).
- **Order:** front-line bases first, then the hub for the front line. Each short base is supplied by the nearest base with spare units first, then the next nearest.
- **Limits:** up to 3 transfers per turn (1–10), within 400 km (50–800 km).

| Distance | Transport |
|---|---|
| Under 120 km, road-connected | road convoy (visible and targetable) |
| 120–220 km, or no road | airlift, helicopters preferred |
| Over 220 km | airlift, planes preferred |

Airlifts are only ordered when a REDFOR squadron can actually fly them. REDFOR transfers show as **Enemy transfer** in the transfer lists and on the map.

**Main supply base:** REDFOR picks a rear base (one with a factory if it can, furthest from the front) as its hub. Spare units from other rear bases are sent there to feed the front.

## Adaptive planner

REDFOR watches your mission types over recent turns and reacts when a type reaches 2 (moderate) or 4 (heavy):

| You fly a lot of | REDFOR responds by |
|---|---|
| SEAD / DEAD | buying SHORAD for its front line |
| BAI | escorting road convoys with a SHORAD/AAA vehicle, and buying SHORAD (AAA if none) for convoy bases without air defence: 1 base at moderate, 2 at heavy |
| OCA | requesting interceptors at threatened airbases |
| CAS | sending more armour to front-line bases |
| Transport | requesting fighters to contest supply corridors |

## Fuel and ammunition limit enemy sorties

With **REDFOR logistics** on, every REDFOR land base keeps warehouse fuel and ammunition. Carriers and other ships are left out.

- **Use:** after each mission, every REDFOR aircraft uses fuel from its base, the same amount as a BLUEFOR aircraft (a four-ship of Su-27s uses about 190). Air-to-ground aircraft also use 4 ammunition each, air-to-air aircraft 1.
- **Grounding:** when REDFOR plans a turn, packages their base can't fuel or arm are cancelled, the last planned first. Transport, ferry and air assault packages are never cancelled. Each cancellation shows as **Intel: REDFOR short of fuel/ammunition at …**.
- **Resupply:** at the end of the turn each base gets back what it used, plus **REDFOR extra fuel per base per turn** (default 60; ammunition gets two thirds of that). All of it is scaled by the share of REDFOR fuel and ammo depot buildings still standing. With every depot standing, REDFOR keeps flying at its current rate; with half the fuel depots destroyed, it gets only half its fuel back, and its stock and then its sorties run down.
- **Losses:** a destroyed depot also costs its base's stock (150 fuel, 100 ammunition). REDFOR fuel trucks in road convoys carry fuel forward; it's lost when they're destroyed.
- **Numbers:** REDFOR warehouses hold 2,000 fuel and 2,000 ammunition and start full. A busy airfield flies 600–800 fuel worth of sorties a turn. A captured base keeps its fuel and loses its ammunition, so it can't fly strikes until resupplied.

## Where to see it: recon

You only know an enemy base's stock if you've been there.

- After each mission, every REDFOR land base within **30 km** of a waypoint of a BLUEFOR flight that came home (at least one aircraft surviving) gets a recon report, and the debrief shows a **Recon over …** line.
- A report is shown for **4 turns** and then expires. It's forgotten when the base changes hands.
- **Map:** the **Base supply status** overlay draws a **dotted** ring around enemy bases that have a report: green, amber or red as for your own bases, fading as the report ages. Hover it for fuel and ammunition to the nearest 10% and the report's age.
- **Intel tab:** **Supplies (intel estimate)** shows Good, Low, Critical or Exhausted plus the report's age. Without a report it says Unknown: fly within 30 km of the base to update it. Packages grounded this turn are always shown.

## REDFOR repairs

With **REDFOR repairs damaged air defence sites** on (needs REDFOR logistics): at the end of every turn, each damaged REDFOR SAM or EWR site that still has a unit standing gets **one** destroyed unit back, radars first, paid from its base's supplies and ammunition.

**A site with every unit destroyed stays down.** Finishing a site off with DEAD keeps it out of the fight; only damaging it buys time. REDFOR supplies are refilled every turn along with ammunition (scaled by the ammo depots still standing).
