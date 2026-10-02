# Logistics and Supply

Every friendly base has a **warehouse** (fuel, ammunition, supplies, troops) and **weapon stores** (one line per weapon). Aircraft use them up, and BLUEFOR refills them by flying cargo: a transfer only arrives if its LOGISTIC flight brings it home.

**Where to find it:** main window menu → **Logistics**. The window has six tabs: Drop Zones, Warehouses, Inventory, Transfers, Main Base, Campaign.

## Warehouse stock (Warehouses tab)

Four categories: fuel, ammunition, supplies and troops.

| Rule | Number |
|---|---|
| New BLUEFOR base | fuel 2,000 of 2,000 (full); the others 500 of 1,000 |
| Needs resupply | below 40% |
| Critical | below 20% |
| Attrition (handling and spoilage) | 1% of every category, every turn |

The same 40% / 20% thresholds are used everywhere: the Base Inventory bars, the map rings, the turn report and the enemy intel estimate.

**What each category is for:**
- **Fuel:** aircraft sorties (see *Fuel used by sorties* below).
- **Ammunition:** bulk munitions, such as ship crates, SAM repairs and depot strikes. Aircraft weapons are in the weapon stores instead.
- **Supplies:** repairs of ground units and SAM sites (see [[Damage and Supply Losses]]).
- **Troops:** tracked and transferable.

## Weapon stores (Inventory tab)

One line per weapon at the base, capacity 250 each.

- **Sync inventory from campaign** adds every weapon the base's squadrons can carry. Weapons already tracked keep their quantity.
- **Zero all** simulates losing the base.

## Weapons used come out of the stores

After each mission, every BLUEFOR aircraft is charged to its departure base's weapon stores:

- **Shot down:** everything on its pylons is lost, including missiles, bombs, pods and tanks.
- **Came home:** what it fired is used up. The mission script records every weapon fired and matches it to the store on that aircraft's pylons. A rack of 2 GBU-12s counts as half a rack per bomb, rounded up per store type. Guns and rockets from pods cost nothing.

Stores never go below 0. When one runs out, the debrief and turn report show **OUT OF …**. **Add Flight** warns when the base has fewer of the chosen loadout's stores than the flight needs, but the flight can still be planned. Bases whose stores were never synced aren't charged.

## Player aircraft load from the base's stores

With **Settings → Campaign Management → Base Supplies → Player aircraft load from base stores** on (the default), player aircraft that start on the ground at a friendly **airfield** spawn with **no weapons and 10% fuel**. Load them with the ground crew (rearm and refuel).

- **What you can load:** the airfield's DCS warehouse is filled from the base's stock. Jet fuel is set to the warehouse fuel (200 kg per unit). Weapons come from the weapon stores: each store is matched by name to the DCS weapon it carries and counted times the rack size, so 5 racks of 2 GBU-12 make 10 GBU-12. DCS weapons that no store matches are set to 500, so they can still be loaded.
- **What gets charged:** the script records what you had on board at takeoff and at landing. What you fired or dropped (or everything, if you were lost) comes out of the weapon stores after the mission.
- **Not affected:** AI flights keep their planned loadouts, because DCS AI can't rearm themselves. Players starting at FOBs, FARPs, carriers or in the air also keep their loadouts.

Tip: the [[Kneeboard Base Supply Page]] shows what's in store for your aircraft before you go to the ground crew.

## Fuel

**Fuel used by sorties.** After each mission, every BLUEFOR aircraft in it uses fuel from its departure base: its internal fuel at 200 kg per warehouse unit, at most 100 units.

| Aircraft | Fuel per sortie |
|---|---|
| UH-1H | 3 |
| F-16C | 16 |
| A-10C | 25 |
| C-130J | 98 |
| KC-135 | 100 |

A base that runs dry only gets a warning (Base Inventory and the Add Flight dialog): flights can still be planned. Carriers and LHAs don't use warehouse fuel.

**Fuel measured in DCS.** At airfields stocked for ground loading, the mission script records the DCS warehouse fuel after stocking it and again at the end of the mission. The difference, what players and AI starting on the ground actually took, is charged instead of the full-tank estimate, and the log line says *(measured in DCS)*. Flights that start in the air still use the estimate, and so does everything else when the mission didn't report the numbers.

**Unlimited warehouse fuel** (Settings → Campaign Management → Base Supplies, off by default) switches sortie fuel use and fuel attrition off. Destroyed fuel depots still cost fuel.

**Fuel trucks.** Buyable as logistics units in the Ground Forces HQ:

| Truck | Fuel carried |
|---|---|
| M978 HEMTT | 38 |
| ATZ-10 | 40 |
| ATZ-5, ATMZ-5 | 20 |
| ATZ-60 MAZ | 240 |

A drawn convoy route and a REDFOR road transfer take up to 2 spare fuel trucks from the base on top of their other vehicles; in a player transfer you add them yourself. A truck that arrives moves its load from the base it left to the base it reaches (up to that base's capacity). A destroyed truck loses its load.

## Main supply base (Main Base tab)

One base is the hub. Only there can you restock with money:

| Restock | Cost |
|---|---|
| Warehouse stock | $0.05M per missing unit |
| Weapons | $0.10M per missing weapon (the same price per item or for the whole store) |
| Ground units | normal purchase price |

## Moving supplies (cargo flights)

1. Plan a **LOGISTIC** flight in a package targeting the receiving base. The pickup base is the squadron's base (it can be changed).
2. In the flight's **Cargo** tab, load weapons. They leave the pickup store as they're loaded and go back if unloaded. The load limit is max take-off weight minus empty weight minus the fuel you choose (100%, 50% or 25%).
3. In DCS the cargo stands next to the aircraft, and a **Load Sheet** is on the kneeboard. Pilots can also order extra crates at a friendly base: **F10 → Cargo → Order at …**.
4. After the mission each crate is settled:

| Crate at mission end | Result |
|---|---|
| Set down at a friendly base (inside a drop zone, or within 2.5 km of an airfield / 750 m of a FARP or FOB) | delivered to that base |
| Destroyed | lost |
| Anywhere else | back to the pickup base (lost if the flight was shot down) |

Removing a drop zone cancels its planned transfers and refunds the cargo. Delivered and failed transfers are dropped from the save after 5 turns.

## Campaign tab

BLUEFOR logistics across the whole campaign.

![Campaign tab](images/campaign-tab.png)

- **Headline numbers:** bases (ok / low / critical), fuel in depots and weapons in stores (each with the change since last turn), transfers delivered and lost.
- **Stock chart:** all bases' stock added up per turn. Hover for the numbers.
- **What each mission cost:** three small bar charts: fuel used by sorties, weapons used, stock lost to strikes. Hover a bar for its value.
- **Bases now:** every base; double-click a row to open it on the Warehouses tab.
- **Per turn:** the numbers behind the bars. They start with the first mission flown on this version.
- **Copy charts image / Save charts as image…:** a picture of the headline numbers and charts, to paste in Discord next to the turn report. See [[Turn Report and Discord]].

## CSV import and export

- Warehouses: `base, fuel, ammunition, supplies, troops`
- Inventory: `base, clsid, name, category, quantity, capacity`

Import only changes BLUEFOR bases; enemy bases in the file are skipped with a warning.

## Base capture

Whenever a base changes hands (in a mission, by the ground war or the capture cheat):

- all its stored weapons go to 0;
- its **fuel stays** as it is;
- ammunition, supplies and troops go to 0, whichever side takes it, so the new owner has to ship them in;
- the warehouse is resized to the new owner's capacities.

**Direct Stock Transfer** is kept as a Game Master tool for correcting stock by hand.
