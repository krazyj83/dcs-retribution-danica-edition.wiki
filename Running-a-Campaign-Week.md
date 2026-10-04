# Running a Campaign Week

A checklist for the host of the weekly mission. Each step links to the page with the details.

```mermaid
flowchart TB
    A["1. Load the campaign<br/>(or a backup to roll back)"] --> B["2. Check supplies<br/>Logistics window · map rings"]
    B --> C["3. Plan the turn<br/>LOGISTIC flights, convoys, escorts"]
    C --> D["4. Generate the mission<br/>kneeboards include Base Supply"]
    D --> E["5. Fly"]
    E --> F["6. Accept the results<br/>debrief window"]
    F --> G["7. Post the turn<br/>Copy for Discord + charts image"]
    G --> H["8. End turn<br/>autosave + turn backup"]
```

## Before the mission

1. **Load the campaign.** If last week's mission crashed or was aborted, load the backup of the turn you want to replay instead: see [[Save Backups]].
2. **Check supplies.**
   - The map's **Base supply status** rings show which bases are low (amber) or critical (red). See [[Base Inventory and Map Rings]].
   - **Logistics → Campaign** tab shows the whole picture: fuel and weapons left, and what each mission cost.
3. **Plan the turn.**
   - Supply runs: a **LOGISTIC** flight with cargo loaded in its **Cargo** tab ([[Logistics and Supply]]).
   - Ground supply: draw a [[convoy route|Player Convoy Routes]], optionally with a Convoy Escort.
   - **Add Flight** warns when a base doesn't have the fuel or weapons a flight needs.
4. **New campaign?** The New Game wizard warns if the start date doesn't fit the map ([[Era-Correct Units]]); only units in service at the campaign date can be bought.
5. **Generate the mission.** Every player flight's kneeboard gets a **Base Supply** page with what its bases hold. See [[Kneeboard Base Supply Page]].

## During the mission

- Players starting on the ground at an airfield spawn **empty with 10% fuel** and load from the ground crew (if *Player aircraft load from base stores* is on).
- Helicopters can order cargo at a friendly base: **F10 → Cargo → Order at …**.
- Ships can be rearmed by helicopter: [[Ship Rearming at Sea]].

## After the mission

1. **Accept the results.** The debrief window shows only the important logistics lines; **Turn report…** has everything.
2. **Post the turn to Discord.**
   - In the Turn report window, click **Copy for Discord** and paste into your channel. A long report is copied in parts: click again for the next part.
   - In **Logistics → Campaign**, click **Copy charts image** and paste it under the text.
   - Details: [[Turn Report and Discord]].
3. **End the turn.** The game autosaves and keeps a copy of the new turn in `TurnBackups`.

## Weekly to-do for the maintainer

- Pull the latest code and rebuild before the session ([[Getting Started]]).
- Look at the **Actions** tab on GitHub: a red cross on the latest commit means something broke.
- Keep the **Changelog** page up to date when features change.
