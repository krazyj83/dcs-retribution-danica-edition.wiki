# DCS Retribution – Danica Edition

The Danica Edition is a fork of [DCS Retribution](https://github.com/dcs-retribution/dcs-retribution) built for a weekly multiplayer campaign. On top of standard Retribution it adds a **supply war**: every base has fuel, ammunition and weapon stores, aircraft use them up, players fly the cargo that refills them, and REDFOR is limited by its own supplies.

This wiki covers only what the Danica Edition adds or changes. For everything else (campaign setup, the mission planner, mods) the [Retribution wiki](https://github.com/dcs-retribution/dcs-retribution/wiki) still applies.

## The supply cycle in one picture

```mermaid
flowchart LR
    W["Base warehouses<br/>fuel · ammunition · supplies<br/>+ weapon stores"]
    P["Plan the turn<br/>Add Flight warns when<br/>a base is short"]
    M["Fly the mission<br/>players load from the<br/>base's DCS warehouse"]
    R["Results<br/>sortie fuel, weapons fired,<br/>losses, depot strikes"]
    T["Turn report<br/>Copy for Discord"]
    L["LOGISTIC flights,<br/>convoys, fuel trucks"]
    W --> P --> M --> R --> W
    R --> T
    L -->|"deliver"| W
    R -->|"cargo landed safely"| L
```

## Where to start

| You are... | Read |
|---|---|
| Installing or building the program | [[Getting Started]] |
| Hosting the weekly mission | [[Running a Campaign Week]] |
| Flying | [[Kneeboard Base Supply Page]], [[Logistics and Supply]] (player loading), [[Ship Rearming at Sea]] |
| Building a campaign | [[Campaign Building]] |
| Changing a setting | [[Settings Reference]] |
| Something looks wrong | [[Troubleshooting]] |
| Working on the code | [[For Developers]] |

## Feature pages

- **Supplies:** [[Logistics and Supply]] · [[Base Inventory and Map Rings]] · [[Damage and Supply Losses]]
- **Player tools:** [[Drop Zones]] · [[Player Convoy Routes]] · [[Ship Rearming at Sea]] · [[Kneeboard Base Supply Page]]
- **Reports and saves:** [[Turn Report and Discord]] · [[Save Backups]]
- **Living world:** [[Era-Correct Units]] · [[Terrain Placement]]
- **The enemy:** [[REDFOR AI and Logistics]]
- **Everything else:** [[Map Features]] · [[Campaign Building]] · [[Other Additions]]

What changed recently: [[Changelog]].
