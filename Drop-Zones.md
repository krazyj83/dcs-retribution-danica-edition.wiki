# Drop Zones

A drop zone is a named spot on the map where crates and troops can be delivered. It's saved with the campaign and can be the target of a mission.

**Where to find it:** right-click the map → **Add Drop Zone**, or **Logistics → Drop Zones** tab.

## How it works

1. Right-click where you want it and choose **Add Drop Zone**. A white diamond marks the spot and a name box opens on the map.
2. Type a name and press **Save** (Enter). Esc or **Cancel** closes it. If saving fails, the box stays open and shows the reason in red.
3. The zone appears as a green diamond. Click it for **Create Mission** (opens the New Package dialog on it) or **Remove Drop Zone**.

## Rules and numbers

- Default radius 500 m. A cargo crate set down inside an active drop zone counts as delivered to the zone's base (the nearest control point when the zone was made).
- Types: cargo (the default from the map) or troop. Edit type, radius and notes in the Logistics window.
- Removing a zone cancels the transfers planned to it and refunds their cargo.

## Related fixes

- CTLD decides a helicopter has landed from its height above the terrain, so a landed helicopter is no longer mistaken for airborne (#822).
- Air assault drop-offs no longer teleport troops across the sea on island maps (#853).
