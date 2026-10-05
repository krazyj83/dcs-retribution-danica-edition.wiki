# Changelog

Newest first. Add a row for every new feature or fix and link it to its page.

| Date | Change | Page |
|---|---|---|
| 2026-10-05 | **Convoy route waypoints:** left-click while drawing a route to add waypoints (Backspace undoes); the convoy drives through them in order, and drive time and escort cover follow the whole route | [[Player Convoy Routes]] |
| 2026-10-04 | **Full weapon list per base:** every weapon of the air wing is listed at every base (0 where it has none); only the base's own squadrons' weapons count as empty or low | [[Base Inventory and Map Rings]] |
| 2026-10-04 | **Supply route convoys:** 4 cargo trucks haul ammunition and supplies to the destination base; a convoy with a Convoy Escort flight waits at its start until the escort is within 5 nm (at most 60 minutes) | [[Player Convoy Routes]] |
| 2026-10-04 | **Forward caches:** crates left in a drop zone stay there between missions until carried to a friendly base or destroyed; shown in the drop zone's map popup | [Drop Zones](Drop-Zones#forward-cache) |
| 2026-10-03 | **CTLD garrison:** troops unloaded with CTLD that survive the mission are placed again next mission where they stood | [[CTLD Garrison]] |
| 2026-10-03 | **Flights to drop zones:** Transport and Logistic flights can target a drop zone; Transport flights can be planned without cargo; new drop zones belong to the nearest friendly base | [[Drop Zones]] |
| 2026-10-03 | Drop zones and convoy routes always show after adding one (the map layer is ticked again); drop zone and route markers twice as large | [[Drop Zones]] |
| 2026-10-02 | **Era-correct units:** units can't be bought (by you or the AI) before their introduction year at the current campaign date; New Game warns when the date is outside the map's period | [[Era-Correct Units]] |
| 2026-10-02 | **Terrain placement:** parked ground sites moved off steep slopes and roads, and SAM/EWR/armour/missile sites out of town centres, at mission start | [[Terrain Placement]] |
| 2026-10-02 | **Copy for Discord** in the Turn report window (split into parts over 2,000 characters); **Copy / Save charts image** on the Campaign tab | [[Turn Report and Discord]] |
| 2026-10-02 | **Save backups per turn** in `Saves\TurnBackups\<campaign>`, last 10 kept by default | [[Save Backups]] |
| 2026-10-02 | **Base Supply kneeboard page**: stock and weapons for your aircraft at departure, arrival and divert | [[Kneeboard Base Supply Page]] |
| 2026-10-02 | Automatic checks on GitHub fixed (they had failed since 27 Sep); tests added for the 29 Sep fixes; unused imports removed; map client packages updated (axios, form-data) | [[For Developers]] |
| 2026-10-02 | Upstream sync stages 2+3: all upstream changes up to 28 Aug 2026. Squadrons fly under their own country (DCS voiceovers), EWR sites actually scan (EWR task + red alarm), ground units on water and ships on land are relocated at mission start, air assault drop-offs kept on land, waypoint renames reach the CDU/HUD and kneeboard, helmet devices restricted by date (option), busy dialog while results are processed, faster turn processing, Air Wing transfer indicators, Patriot units renamed CH_MIM104 (old saves migrate). | [For Developers](For-Developers#syncing-with-upstream) |
| 2026-10-01 | Upstream sync stage 1: 39 upstream changes from June–August 2026 (Air Wing and squadron dialog improvements, campaign filter, bulk waypoint altitude, Delete key cancels a package, fast forward to the IP, player laser-code preference, escort leash fix, laser bomb fuzes, TACAN/VOR clash fix, duplicate convoy crash fix, faster mission generation) | [For Developers](For-Developers#syncing-with-upstream) |
| 2026-09-30 | Campaign tab; fuel measured in DCS at stocked airfields; Open in Logistics from Base Inventory; short debrief summary; supply rings update on change; flight route hover/click selects the flight | [[Logistics and Supply]] |
| 2026-09-30 | One set of supply thresholds (critical under 20%); empty weapon types warn on map and in turn report; captured bases get 0 ammunition, supplies and troops for both sides; fork settings in Base Supplies / REDFOR Logistics / Battlefield; weapon categories fixed; old transfers dropped after 5 turns | [[Logistics and Supply]] |
| 2026-09-29 | Depot and SAM damage applied with the results; data tables load before the scripts; REDFOR ship rearm option respected; one restock price; unlimited fuel respected by ground loading; drop zone removal refunds cargo; fuel trucks after a capture; no warehouses for ships and off-map spawns | [[Damage and Supply Losses]] |
| 2026-09-29 | Player aircraft spawn empty at airfields and load from DCS warehouses stocked from the base | [Logistics and Supply](Logistics-and-Supply#player-aircraft-load-from-the-bases-stores) |
| 2026-09-29 | Weapons fired/lost come out of weapon stores; Add Flight stores warning; Turn report window | [[Logistics and Supply]] |
| 2026-09-28 | BLUEFOR bases hold 2,000 fuel; carriers and LHAs don't use warehouse fuel | [Logistics and Supply](Logistics-and-Supply#fuel) |
| 2026-09-28 | Enemy supply known only from recon: dotted map rings, Intel tab, 4-turn expiry | [[REDFOR AI and Logistics]] |
| 2026-09-28 | Convoy Escort flight plan: race track along the route for the convoy's drive time | [[Player Convoy Routes]] |
| 2026-09-28 | Repairs cost warehouse supplies and ammunition; REDFOR repairs damaged SAM/EWR sites | [[Damage and Supply Losses]] |
| 2026-09-28 | REDFOR logistics: fuel and ammunition limit enemy sorties | [[REDFOR AI and Logistics]] |
| 2026-09-28 | Losses of units added in the mission editor counted per side | [[Damage and Supply Losses]] |
| 2026-09-28 | Base supply status map overlay; stock history chart in Base Inventory | [[Base Inventory and Map Rings]] |
| 2026-09-28 | Standing convoy routes (repeat every turn) | [[Player Convoy Routes]] |
| 2026-09-28 | Bigger unit recognition list for new campaigns; SAM sites recognised without a name prefix | [[Campaign Building]] |
| 2026-09-28 | Sortie fuel use, turns of fuel left, Unlimited warehouse fuel, fuel trucks in convoys; capture keeps fuel and empties weapon stores | [[Logistics and Supply]] |
| 2026-09-28 | Units spawn as placed (`use_placed_units`) and automatic advanced IADS | [[Campaign Building]] |
| 2026-09-27 | Base Inventory tab in the base window | [[Base Inventory and Map Rings]] |
| 2026-09-27 | Convoy drive-time estimate; one-turn routes; delivery only on arrival | [[Player Convoy Routes]] |
| 2026-09-27 | Drop zone and convoy route name box on the map; single map layer | [[Drop Zones]] |
| 2026-09-27 | Emitter highlight on hover; enemy transfer labels | [[Map Features]] |
| 2026-09-27 | Ship rearming at sea with naval munitions crates | [[Ship Rearming at Sea]] |
| 2026-09-27 | CTLD landed-helicopter check (#822); air assault drop-off fix (#853) | [[Drop Zones]] |
| 2026-09-27 | REDFOR need-based resupply, main hub, SHORAD convoy escorts | [[REDFOR AI and Logistics]] |
| 2026-09-27 | SAM site ammo penalty scaled by site size | [[Damage and Supply Losses]] |
| 2026-09-26 | Map base maps (topographic, OSM, dark), movable ships, paradrop air assault, front-line clusters, mission summary per side, UH-60L 2.1.5 / MH-60L DAP, DTC cartridge fix | [[Other Additions]] |
