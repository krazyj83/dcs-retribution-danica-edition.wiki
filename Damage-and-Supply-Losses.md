# Damage and Supply Losses

What you destroy in the mission comes out of the owning base's warehouse when the results are processed (before the next turn is planned).

| Destroyed | Stock lost at the owning base |
|---|---|
| Fuel depot | 150 fuel per destroyed unit |
| Ammo depot | 100 ammunition per destroyed unit |
| Supply depot | 50 supplies per destroyed unit |
| SAM site knocked out (no working air defence left) | 10 ammunition per vehicle in the site, min 20, max 200, charged once per site |

**SAM penalty examples:** SA-13 pair 20, SA-6 battery 80, Hawk 120, Patriot 170, anything with 20+ vehicles 200. A damaged site that still has working air defence costs nothing. EWRs and armour groups cost no ammunition.

## Repairs cost supplies

**Your repairs.** The **Repair** button on a ground object (SAM, EWR, armour…) shows and takes stock from the warehouse of the base the object belongs to, on top of the money:

- **10 + the unit's price** in supplies;
- plus **20 ammunition** for launchers, TELARs, SHORAD, AAA and MANPADS (radars and trucks need none).

Without enough stock the button is greyed out, and hovering it says what's missing.

**REDFOR repairs** are described on [[REDFOR AI and Logistics]].

## Units added in the mission editor

Units you add to the generated `.miz` yourself (surprise flights, extra SAMs) are counted when they're destroyed:

- The mission status window has a **Mission editor units lost** row per side.
- The debrief lists them by type as *(added in mission editor)*.

They're only counted, never taken from the campaign. Runtime spawns (CTLD troops, respawns) aren't counted, and the count only works when the results come in during the same session that generated the mission.
