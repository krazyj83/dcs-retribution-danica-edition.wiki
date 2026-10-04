# Drop Zones

A drop zone is a named spot on the map where crates and troops can be delivered. It's saved with the campaign and can be the target of a mission.

**Where to find it:** right-click the map → **Add Drop Zone**, or **Logistics → Drop Zones** tab.

## How it works

1. Right-click where you want it and choose **Add Drop Zone**. A white diamond marks the spot and a name box opens on the map.
2. Type a name and press **Save** (Enter). Esc or **Cancel** closes it. If saving fails, the box stays open and shows the reason in red.
3. The zone appears as a green diamond. Click it for **Create Mission** (opens the New Package dialog on it) or **Remove Drop Zone**.

## Rules and numbers

- Default radius 500 m. Every drop zone belongs to a friendly base: the nearest **friendly** base when the zone was made.
- A cargo crate set down inside the drop zone stays there as a **forward cache** (below). Off in the settings, or when the drop zone is inside the base itself: it goes straight into the base's stores.
- Types: cargo (the default from the map) or troop. Edit type, radius and notes in the Logistics window.
- Removing a zone cancels the transfers planned to it and refunds their cargo.

## Flights to a drop zone

Create a mission on a drop zone and add a **Transport** or **Logistic** flight.

| Flight | What it does |
|---|---|
| Transport | Flies empty from its base to the drop zone and back. The crew loads troops at the pick-up zone with the CTLD menu. |
| Logistic | Load it on the flight's **Cargo** tab as usual (it shows *Deliver to: <zone> drop zone: forward cache of <base>*). Crates set down inside the drop zone become its forward cache. |

Route: helicopters fly *Takeoff → Pick-up zone → Drop zone (low) → Drop-off zone → Land*; cargo planes fly *Takeoff → Drop zone (300 m, airdrop) → Land*. The drop zone is open ground, so the flight isn't told to land there.

- A drop zone that belongs to an enemy base (made before this change, or its base was lost) is moved to the nearest friendly base when you plan a Logistic flight to it.
- A deleted drop zone gives the message *This drop zone no longer exists*.
- Transport flights can also be planned to a friendly base without cargo.

## Forward cache

Crates you leave in a drop zone stay on the ground and are placed again, where they lay, in every following mission. Pilots can sling or load them again from there.

```mermaid
flowchart LR
    L["Logistic flight<br/>sets crate down<br/>in the drop zone"] --> C["Forward cache<br/>(placed again<br/>each mission)"]
    C -->|"carried to a<br/>friendly base"| B["Base stores"]
    C -->|"moved elsewhere<br/>on the ground"| C
    C -->|"destroyed"| X["Lost"]
```

| Where a cache crate is at mission end | Result |
|---|---|
| On the ground at a friendly base (2.5 km of an airfield, 750 m of a FARP/FOB) | Into that base's stores; what doesn't fit stays in the cache |
| On the ground anywhere else | Stays where it is; inside another drop zone it joins that zone's cache |
| Destroyed | Lost |
| Inside or under an aircraft at the end | Back where it was at the start of the mission |

- **On the map:** the drop zone's tooltip shows 📦 when it holds a cache; its popup lists the contents and the base it supplies.
- **Turn report:** cache moves and deliveries are listed under Supply flights.
- **Removing the drop zone** returns the whole cache to its base's stores (lost if that base is no longer friendly).
- Setting: Settings → Campaign Management → Base Supplies → **Crates left in a drop zone stay there as a forward cache** (on by default).

Troops left at a drop zone stay there next mission: see [[CTLD Garrison]].

## Related fixes

- CTLD decides a helicopter has landed from its height above the terrain, so a landed helicopter is no longer mistaken for airborne (#822).
- Air assault drop-offs no longer teleport troops across the sea on island maps (#853).
