# Kneeboard Base Supply Page

Every BLUEFOR player flight's kneeboard gets a **Base Supply** page, showing what its bases hold, so pilots know what's available before they go to the ground crew.

![Base Supply kneeboard page](images/kneeboard-base-supply.png)

**Where to find it:** in DCS, on the kneeboard, after the briefing, support and task pages. Switch it off with **Settings → Campaign Management → Base Supplies → Base supply page on player kneeboards**.

## What's on it

For the **departure** base, then the **arrival** and **divert** bases when they're different:

- **Fuel, Ammunition, Supplies:** amount / capacity, percentage and status (OK, LOW, CRITICAL, EMPTY; fuel says UNLIMITED when that setting is on).
- **Fuel lasts ~N turns** at last mission's rate, when the base flew sorties last mission.
- **Warnings** (`! …`), the same as on the map rings: low fuel or ammunition, empty weapon types.

Weapons, different per base:

| Base | Weapons shown |
|---|---|
| Departure | a table of the weapons in store that **your aircraft** can carry: empty ones first, then low (fewer than 10), then the rest by name. Up to 12 rows, then "+N more in the Logistics window". |
| Arrival, divert | one line: the empty and low weapons for your aircraft, e.g. `Empty: AGM-88C. Low: GBU-12 (6).` This is what matters when you rearm there. |

Long DCS weapon names are shortened with "…" so each fits on one line.

## Rules

- Only BLUEFOR flights with a player get the page; AI flights have no kneeboard.
- Ships and off-map spawns have no warehouse: the page says so.
- "Weapon stores not synced yet" means the base's stores were never synced: use **Sync weapon stores from campaign** in its Base Inventory tab.
- The numbers are the stock when the mission was generated. What's used during the mission is charged afterwards (see [[Logistics and Supply]]).
