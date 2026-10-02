# Campaign Building

Two options decide what the game builds from your campaign `.miz`: whether your placed units spawn as-is, and whether the advanced IADS is built for you.

## Units as placed (`use_placed_units`)

By default Retribution uses a placed group only as a position marker: its unit type picks the role (see the Retribution wiki's *Custom Campaigns* page), and the faction's own units spawn there. Add one line to the campaign yaml and every vehicle and ship group spawns exactly as you placed it, with the same types, positions and headings:

```yaml
use_placed_units: true
```

**How the role is chosen:** by the group-name prefix; else by the first unit's type; else, if the first unit isn't recognised (a supply truck placed first, say), by the highest-ranking unit elsewhere in the group: long-range SAM > medium > short > AAA > EWR > missile > coastal > armour.

| Prefix | Becomes |
|---|---|
| `SAM-LR-`, `SAM-MR-`, `SAM-SR-` | long, medium, short range SAM |
| `AAA-` | AAA |
| `EWR-` | early warning radar |
| `ARMOR-` | armour group |
| `MISSILE-`, `COASTAL-` | missile / coastal site |
| `SHIP-` | ship group |
| no prefix, no marker type | custom group (armour) |

**Units recognised without a prefix** (full list in `game/campaignloader/markerunits.py`; add a DCS type name to the right set to extend it):

- **Long-range SAM:** every Patriot, S-300PS and S-200 part, plus mod SAMs whose type starts with S-300, S-400, MIM104, SA-10, SA-12 or SA-20.
- **Medium-range SAM:** every Hawk, SA-2, SA-3, SA-6, SA-11, NASAMS and IRIS-T SLM part (plus SA-17 / HQ-2 mods).
- **Short-range SAM:** Avenger, Chaparral, Linebacker, Rapier, Roland, Tunguska, Strela, Osa, Tor, Pantsir, HQ-7 and MANPADS teams.
- **AAA:** every flak, Bofors, Vulcan, Shilka, ZSU-57, ZU-23, Gepard, KS-19, S-60, C-RAM and WW2 flak battery part.
- **EWR:** 1L13, 55G6, FPS-117, P-14, Dog Ear and the WW2 radars.
- **Missile / coastal:** Scud, Iskander, V-1 / Silkworm.
- **Armour:** any tank, IFV, APC, ATGM, recon or artillery vehicle with Retribution unit data (about 210 types).
- **Ships:** any destroyer, cruiser, frigate, boat or submarine (carriers and cargo ships keep their own markers).

**Rules:**
- Place the complete site as one group: search and track radars, launchers, command post. What you place is exactly what spawns.
- Air defence made of recognised units needs no prefix. A mod or unusual type the list doesn't know spawns as armour with no threat ring and no Skynet; the log names it. Add a `SAM-`, `AAA-` or `EWR-` prefix to fix that group.
- Every placed type needs Retribution unit data (`resources/units/ground_units` or `ships`). If a type is missing, that group falls back to faction units and the log names the type.
- Buildings (factories, depots, IADS buildings) and carriers work as before.
- Only applies when a new campaign is generated. Captured bases are rebuilt with the new owner's faction units.

## Advanced IADS, built automatically

With **Settings → Campaign Management → Battlefield → Build advanced IADS automatically (new campaigns)** on (the default), a new campaign whose author didn't set up an IADS gets the buildings Skynet needs, and the network is linked by range.

```mermaid
flowchart LR
    CC["Command center<br/>(each side's rear base)"]
    CT1["Comms tower<br/>per 12 km cluster<br/>of SAM/EWR sites"]
    PP["Power plant<br/>per 30 km group"]
    S1["SAM / EWR sites"]
    CC --- CT1
    PP --- CT1
    CT1 --- S1
    PP --- S1
```

- Comms towers and power plants are placed on land, at least 2 km from the base and 500 m from other objects, near the middle of the sites they serve. The command center goes at each side's base furthest from the enemy.
- They're normal strike targets: destroying a comms tower or power plant cuts the SAMs linked to it off the network.
- Skipped when the campaign yaml has an `iads_config` or the `.miz` already places IADS buildings: the author's setup wins.
- Factions without these buildings (e.g. WW2) get none; the log says so.
- Only applies to new campaigns; campaigns in progress keep their network. Carriers and ship groups aren't linked to towers.
