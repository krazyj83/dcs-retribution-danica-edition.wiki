# Player Convoy Routes

Draw a road convoy between two points. In the next mission a real BLUEFOR convoy drives it, and you can plan escorts for it.

**Where to find it:** right-click the map → **Add Convoy Route**.

## How it works

1. Right-click the start point and choose **Add Convoy Route**.
2. Move the mouse: a dashed line shows distance and drive time, e.g. `45 km · about 1 h 21 min – 1 h 41 min by road at 40 km/h`.
3. **Optional waypoints:** left-click to add a waypoint, as many as you like; the convoy drives through them in order. **Backspace** takes the last one back. The distance and drive time add up every leg.
4. Right-click the end point, name the route, **Save**. Esc cancels at any step.
5. Click the route's start marker for **Plan Escort Mission** or **Remove Route**. Waypoints show as small orange dots on the route.

## One-off and standing routes

- **One-off** (default): drawn dashed, removed when the turn ends, whether you flew or skipped.
- **Standing:** tick **↻ Repeat every turn** in the name form, or click it in the route's pop-up later. Drawn as a solid line. Every mission gets a new convoy on it, taking vehicles from the nearest base with spare ones, until you click **⏹ Stop repeating** or **Remove Route**.

## What happens in the mission

- Up to 4 vehicles are borrowed from the friendly base nearest the start that has spare armour (reserve not on the front line and not parked in a motorpool), e.g. 2 trucks, 1 APC, 1 tank. Up to 2 spare fuel trucks come along too (see [Logistics and Supply](Logistics-and-Supply#fuel)).
- **4 cargo trucks** follow them: your faction's cargo truck (e.g. M818 for the USA, Ural-375 for Russia). They aren't taken from a base. Each one hauls **25 ammunition and 25 supplies** from the source base's warehouse. A route whose bases have no spare armour still gets a convoy of trucks, from the friendly base nearest the start.
- They drive on roads at 40 km/h, from the start through each waypoint to the end. Combined Arms players can drive them.
- Tip: put waypoints on the roads you want the convoy to take; DCS picks the road between two waypoints itself.
- The mission records every vehicle that gets within 2 km of the route end.

## After the mission

| Vehicle | Result |
|---|---|
| Destroyed | lost from the base it came from |
| Reached the route end | moved to the friendly base nearest the end |
| Still on the road at mission end | stays at its home base |
| Destination base changed hands | stays at its home base |

Cargo trucks move their load instead of themselves:

| Cargo truck | Result |
|---|---|
| Reached the route end | its 25 ammunition and 25 supplies move from the source warehouse to the destination's (only what the source has, and what fits) |
| Destroyed | its load is lost from the source warehouse |
| Still on the road at mission end | nothing moves |

The turn report lists it under *Captures and convoys*, e.g. "3 cargo truck(s) from Sukhumi-Babushara delivered 75 ammunition and 75 supplies to Gudauta".

## Escorting the convoy

**Plan Escort Mission** in the route's pop-up opens a New Package with **Convoy Escort** (or CAS or BARCAP over the route's midpoint).

- Any aircraft that can fly CAS can fly Convoy Escort, with its CAS loadout.
- The flight goes to an ingress point 8 nm before the route start, then flies a race track along the road between **CONVOY START** and **CONVOY END**, attacking enemy ground units near the road. The engagement zone covers the whole road and nothing beyond it.
- It stays on station for the convoy's upper drive-time estimate (through all waypoints) plus 10 minutes, then flies home.
- On a route with waypoints the race track still runs start to end; its engagement zone is widened to reach every waypoint.
- **The convoy waits for its escort.** A route with a Convoy Escort flight planned on it stays at its start until an aircraft of that flight is **airborne within 5 nm** of the start. Then BLUEFOR gets the message *Convoy <name>: escort on station, moving out.* If no escort arrives within **60 minutes** of mission start, it leaves alone (*no escort, moving out alone*).
- A route without a Convoy Escort flight (BARCAP or CAS don't count) leaves at mission start, as before.
- Keep the package on **ASAP** (the default) so the escort arrives early.
- A package with only a Convoy Escort flight is valid.

## Rules and numbers

- Drive time is an estimate: DCS chooses the roads, so the map shows straight-line distance × 1.2 to 1.5. At 40 km/h a 60-minute round fits about 30–35 km straight-line; 90 minutes about 45–50 km.
- Tip: put the route end on the destination base.

**Limits:** BLUEFOR only. If no base has spare armour and the faction has no cargo truck, only the line appears and the log says the convoy was skipped.
