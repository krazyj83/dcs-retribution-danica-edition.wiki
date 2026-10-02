# Player Convoy Routes

Draw a road convoy between two points. In the next mission a real BLUEFOR convoy drives it, and you can plan escorts for it.

**Where to find it:** right-click the map → **Add Convoy Route**.

## How it works

1. Right-click the start point and choose **Add Convoy Route**.
2. Move the mouse: a dashed line shows distance and drive time, e.g. `45 km · about 1 h 21 min – 1 h 41 min by road at 40 km/h`.
3. Right-click the end point, name the route, **Save**. Esc cancels at any step.
4. Click the route's start marker for **Plan Escort Mission** or **Remove Route**.

## One-off and standing routes

- **One-off** (default): drawn dashed, removed when the turn ends, whether you flew or skipped.
- **Standing:** tick **↻ Repeat every turn** in the name form, or click it in the route's pop-up later. Drawn as a solid line. Every mission gets a new convoy on it, taking vehicles from the nearest base with spare ones, until you click **⏹ Stop repeating** or **Remove Route**.

## What happens in the mission

- Up to 4 vehicles are borrowed from the friendly base nearest the start that has spare armour (reserve not on the front line and not parked in a motorpool), e.g. 2 trucks, 1 APC, 1 tank. Up to 2 spare fuel trucks come along too (see [Logistics and Supply](Logistics-and-Supply#fuel)).
- They drive on roads at 40 km/h. Combined Arms players can drive them.
- The mission records every vehicle that gets within 2 km of the route end.

## After the mission

| Vehicle | Result |
|---|---|
| Destroyed | lost from the base it came from |
| Reached the route end | moved to the friendly base nearest the end |
| Still on the road at mission end | stays at its home base |
| Destination base changed hands | stays at its home base |

## Escorting the convoy

**Plan Escort Mission** in the route's pop-up opens a New Package with **Convoy Escort** (or CAS or BARCAP over the route's midpoint).

- Any aircraft that can fly CAS can fly Convoy Escort, with its CAS loadout.
- The flight goes to an ingress point 8 nm before the route start, then flies a race track along the road between **CONVOY START** and **CONVOY END**, attacking enemy ground units near the road. The engagement zone covers the whole road and nothing beyond it.
- It stays on station for the convoy's upper drive-time estimate plus 10 minutes, then flies home.
- The convoy leaves at mission start, so keep the package on **ASAP** (the default).
- A package with only a Convoy Escort flight is valid.

## Rules and numbers

- Drive time is an estimate: DCS chooses the roads, so the map shows straight-line distance × 1.2 to 1.5. At 40 km/h a 60-minute round fits about 30–35 km straight-line; 90 minutes about 45–50 km.
- Tip: put the route end on the destination base.

**Limits:** BLUEFOR only. If no base has spare armour, only the line appears and the log says the convoy was skipped.
