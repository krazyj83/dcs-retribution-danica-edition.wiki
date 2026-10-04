# CTLD Garrison

Troops you unload with the CTLD menu stay in the campaign. The ones still alive when the mission ends are placed again next mission, unit by unit, where they stood. You can pick them up and move them with CTLD as usual.

**Where to find it:** Settings → Campaign Management → Battlefield → **CTLD troops stay in the field between missions** (on by default). Needs the CTLD plugin.

## How it works

```mermaid
flowchart LR
    D["Mission: pilots unload<br/>troops with CTLD"] --> E["Mission ends:<br/>living CTLD groups<br/>reported unit by unit"]
    E --> S["Results processed:<br/>garrison replaced<br/>by the report"]
    S --> N["Next mission:<br/>groups placed where<br/>they stood"]
    N -->|"handed back to CTLD"| D
```

1. During the mission, every group unloaded through CTLD is tracked by CTLD (troops, and vehicles from C-130/Hercules loads). Both sides count, so enemy air-assault troops that survive also stay.
2. When the mission ends, the mission script reports each living unit: type, position and heading. Killed units aren't reported, so they're gone.
3. When the results are processed, the stored garrison is replaced by that report. The turn report shows the count under **CTLD troops in the field**.
4. Next mission, the groups are added where they stood (named `CTLD Garrison 1`, `2`, …) and handed back to CTLD a few seconds after start, so **Extract troops** works on them.

## Rules

- A group standing inside an **enemy-held base** at the end is lost (it can't hold a base the other side owns). The turn report says so.
- Troops still inside a helicopter when the mission ends aren't on the ground, so they're not kept. Land and unload them first.
- No report (CTLD plugin off, or results from a mission generated before this update): the garrison is kept as it was.
- Setting off: nothing is placed, and nothing new is kept.
- Garrison troops don't count toward a base's ground forces. The front line only deploys vehicles from base stock, and its infantry is generated each mission, so the garrison is separate from both.
- Vehicles unpacked from CTLD crates of a planned unit transfer aren't counted; they already reach their base through the transfer.

## For developers

- Python: `game/livingworld/garrison.py` (stored on the LogisticsManager as `_ctld_garrison`; old saves start empty).
- Mission script: `resources/plugins/base/ctld_garrison.lua`, written into state.json as `ctld_garrison` by `write_state()` in `dcs_retribution.lua`.
- Tests: `tests/test_ctld_garrison.py`, `tests/test_ctld_garrison_lua.py` (runs the script in Lua 5.1).
