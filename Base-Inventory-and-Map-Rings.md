# Base Inventory and Map Rings

## Base Inventory tab

Every friendly base window has a **Base Inventory** tab showing what the base holds. It's read-only: stock is changed in the Logistics window.

**Where to find it:** click a friendly base on the map → **Base Inventory** tab.

- **Warehouse stock:** one bar per category with amount and percentage. Green = 40% or more, amber = needs resupply, red = critical (under 20%) or empty. Hover a bar to see what it counts. Under the bars: fuel used by last mission's sorties and about how many turns the fuel lasts at that rate ("Out of fuel" in red when empty, "unlimited" when that setting is on).
- **Stock history:** a chart beside the bars with fuel, ammunition, supplies and troops for every turn, plus a hollow "now" point. A point is recorded each turn when the mission is generated (after the 1% attrition); the last 200 turns are kept. Hover for the numbers, the change since the previous turn, weapons in store and sortie fuel used.
- **Weapon stores:** grouped by type (air-to-air, bombs, rockets…), with a search box and an **Only low / empty** filter. The same weapon on different racks counts as one line (hover the name for how many). **Low** = fewer than 10, less than one load for a four-ship. Ground vehicles are left out (see Ground Forces HQ).
- **Every base lists every weapon your air wing can carry**, at 0 where it has none, so you can see at a glance what each base has. New aircraft types add their weapons at the next turn.
  - Weapons no squadron at the base carries are shown in grey when at 0; they never count as **empty** or **low**, and don't affect the base's supply status or map ring.
  - **Only for squadrons here** hides those grey rows again.
  - The summary line reads e.g. *443 weapon types · 45 in stock · for the squadrons here: 0 empty · 2 low*.
  - In **Logistics → Inventory** the same full list shows, and **Restock all** at the main base fills only the weapons its squadrons carry and anything already in stock (restock a single other weapon to stock it ahead of new aircraft).
- **Sync weapon stores from campaign** appears when the base has never been synced.
- **Supply flights:** transfers heading to or leaving the base, planned or in flight.
- **Ship rearming:** naval munitions crates the base can hand out (one per 50 ammunition).
- **Open in Logistics…** opens the Logistics window on this base: the Warehouses tab filtered to it and the same base picked on the Inventory tab.

## Base supply rings on the map

The **Base supply status** overlay (on by default) draws a ring around every friendly base. Hover the ring for fuel, ammunition, supplies and turns of fuel left; the base icon inside stays clickable.

| Ring | Means |
|---|---|
| Thin green | OK |
| Thick amber | fuel or ammunition under 40%, fuel for less than 3 turns, or some weapon types empty |
| Thick red, dashed | fuel or ammunition under 20% or empty, fuel for less than 1 turn, or half or more of the weapon types empty |

With **Unlimited warehouse fuel** on, fuel only counts when it's empty.

The rings update at each new turn and whenever stock changes mid-turn (Logistics window, repairs, purchases). Nothing polls in the background.

**Enemy bases** get a **dotted** ring only where you have a recon report: see [REDFOR AI and Logistics](REDFOR-AI-and-Logistics#where-to-see-it-recon).
