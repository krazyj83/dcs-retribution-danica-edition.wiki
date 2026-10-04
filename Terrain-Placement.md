# Terrain Placement

At mission start, parked ground units are moved off steep slopes and roads, and SAM, EWR, armour and missile sites out of town centres, so they don't stand on cliffsides, block roads or sit in the middle of a town.

**Where to find it:** Settings → Campaign Management → Battlefield → **Move parked ground units off slopes, roads and town centres** (on by default).

## What gets checked

| Site | Off steep slopes | Off roads | Out of town centres |
|---|---|---|---|
| SAM sites (incl. their protecting AAA/SHORAD) | yes | yes | yes |
| EWR sites | yes | yes | yes |
| Armour groups | yes | yes | yes |
| Missile and coastal sites | yes | yes | yes |
| Motorpools and other parked groups | yes | yes | no |

Front-line units, convoys and ships move by themselves, so they're left alone. Statics (buildings, depots) aren't moved.

## How it works

```mermaid
flowchart LR
    G["Mission generated:<br/>site list + towns<br/>near the sites"] --> S["Mission starts:<br/>score each site"]
    S -->|"0 bad spots"| K["left where it is"]
    S -->|"units on a slope, road<br/>or site in a town"| R["search rings every 60 m<br/>out to 1.2 km"]
    R -->|"better spot found"| M["whole site moved<br/>by one offset"]
    R -->|"nothing better"| K
```

1. When the mission is generated, the game lists every ground-object site with its groups. It adds the towns near them, read from **your own DCS install** (`<DCS>\Mods\terrains\<map>\Map\towns.lua`).
2. When the mission starts, a script scores each site. Each of its units counts as bad if it stands:
   - on a **road**, runway or water;
   - on a **slope** steeper than about 11° (measured from DCS's terrain heights around the unit).

   A town-avoiding site whose centre is within **500 m of a town** is also bad.
3. A site with no bad spots stays where it is. Otherwise the script looks for the nearest spot within **1.2 km** where the site scores better: on rings every 60 m, 12 directions each.
4. All the site's groups move **by the same offset**, so a SAM's radar, launchers and protecting AAA keep their layout. The groups keep their names, so losses are tracked as usual.

`dcs.log` gets one line per moved site, e.g. `terrain_place: moved KUTAISI SAM 180 m (town KUTAISI; 1000 -> 0)`, and a summary (`4 of 175 sites moved`).

## Rules and numbers

| What | Value |
|---|---|
| Steep slope | over 0.2 rise per metre (about 11°) |
| Town centre | 500 m around the town's point in `towns.lua` |
| Furthest move | 1.2 km |
| Search | rings every 60 m, 12 directions |

- The script runs as soon as the mission loads, before Skynet IADS looks its SAM sites up, so moved sites stay in the network.
- A site is only moved if the new spot is better. A partly bad site may be moved to a spot that's better but not perfect.
- The move only exists in that mission: the campaign map keeps the original position.
- Towns come from your DCS install folder (set in Retribution's preferences). Without it, or for a map you don't have installed, only slopes and roads are checked.

**Limits:**
- DCS doesn't report forests, so units can still end up in woods.
- `towns.lua` gives town positions but no sizes, so every town gets the same 500 m centre.
- Not yet tested in DCS itself.
