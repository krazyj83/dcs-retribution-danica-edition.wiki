# Settings Reference

Every setting the Danica Edition adds to standard Retribution, with its place in the Settings window and its default. Old saves get the default when they're loaded.

## Campaign Management → General

| Setting | Default | What it does |
|---|---|---|
| Restrict unit purchases by date | on | Units can only be bought once in service at the current campaign date. See [[Era-Correct Units]]. |
| Save backups to keep (one per turn) | 10 (0–100) | Keeps a copy of the save for each of the last N turns in `Saves\TurnBackups\<campaign>`. 0 = off. See [[Save Backups]]. |

## Campaign Management → Base Supplies

| Setting | Default | What it does |
|---|---|---|
| Base supply page on player kneeboards | on | Adds the [[Kneeboard Base Supply Page]] to every BLUEFOR player flight. |
| Unlimited warehouse fuel | off | Sorties don't use warehouse fuel, and fuel isn't lost to the 1% per turn attrition. Destroyed fuel depots still cost fuel. |
| Player aircraft load from base stores | on | Player aircraft starting on the ground at a friendly airfield spawn empty with 10% fuel and load from the base's stock with the ground crew. See [Logistics and Supply](Logistics-and-Supply#player-aircraft-load-from-the-bases-stores). |
| Crates left in a drop zone stay there as a forward cache | on | See [Drop Zones](Drop-Zones#forward-cache). |

## Campaign Management → REDFOR Logistics

| Setting | Default | What it does |
|---|---|---|
| REDFOR logistics (fuel and ammunition limit enemy sorties) | on | REDFOR bases keep fuel and ammunition; packages a base can't supply are grounded. |
| REDFOR extra fuel per base per turn | 60 (0–500) | Fuel on top of what was used, with all depots standing (ammunition gets two thirds). Needs REDFOR logistics. |
| REDFOR repairs damaged air defence sites | on | One destroyed unit back per damaged site per turn, paid from supplies and ammunition. Needs REDFOR logistics. |
| Enable REDFOR AI resupply missions | on | REDFOR moves ground units to bases below their target. |
| Maximum REDFOR resupply transfers per turn | 3 (1–10) | |
| Maximum REDFOR resupply distance (km) | 400 (50–800) | |
| REDFOR frontline base target (ground units) | 20 (0–200) | |
| REDFOR rear base target (ground units) | 6 (0–200) | |
| REDFOR designates a main supply base | on | A rear hub that feeds the front. |

Details on [[REDFOR AI and Logistics]].

## Campaign Management → Battlefield

| Setting | Default | What it does |
|---|---|---|
| CTLD troops stay in the field between missions | on | See [[CTLD Garrison]]. |
| Move parked ground units off slopes, roads and town centres | on | See [[Terrain Placement]]. |
| Build advanced IADS automatically (new campaigns) | on | See [Campaign Building](Campaign-Building#advanced-iads-built-automatically). |

## Campaign Management → HQ Automation

| Setting | Default | What it does |
|---|---|---|
| Default front line stance | Aggressive | Starting stance when automatic stance management is off. See [Other Additions](Other-Additions#front-line-clusters). |

## Mission Generator → Gameplay

| Setting | Default | What it does |
|---|---|---|
| Pre-load DTC data cartridges (F/A-18C, F-16C) | on | See [Other Additions](Other-Additions#dtc-data-cartridges-fa-18c-f-16c). |

## Plugin options

| Plugin option | Default | What it does |
|---|---|---|
| Ship rearming at sea (helicopter) | on | See [[Ship Rearming at Sea]]. |
| REDFOR ships rearm automatically | on | REDFOR ships rearm themselves when a weapon drops below 25%. |
