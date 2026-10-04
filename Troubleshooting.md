# Troubleshooting

| Problem | Cause and fix |
|---|---|
| A map change (drop zones, routes, pop-ups) doesn't show | The program was built with an old map. Run `npm ci` and `npm run build` in `client`, then PyInstaller again. See [[Getting Started]]. |
| `pyinstaller` is not recognised | Use `py -3.11 -m PyInstaller pyinstaller.spec --noconfirm --clean`. |
| An aircraft is missing from Add Flight | All its airframes are already tasked (often by the auto-planner), or it isn't in the faction. Free a flight, buy more, or add it via Air Wing → Faction OWNFOR and add a squadron. |
| Faction aircraft silently missing | The faction file names a mod variant that isn't enabled, e.g. `F-100 Super Sabre` (VSN mod) instead of `F-100D Super Sabre`. |
| Red "Failed to parse F-100D.lua" in the log | Harmless: DCS's own F-100D loadout file can't be read; Retribution uses its own loadouts. |
| "could not find group" for a SEAD/DEAD target in the log | Harmless: the target group was already destroyed. |
| Base Inventory or the kneeboard says the weapon stores aren't synced | The base's stores were never synced: click **Sync weapon stores from campaign** in its Base Inventory tab. |
| A convoy route shows only a line in the mission | No friendly base had spare armour; the log says the convoy was skipped. |
| Player aircraft spawn with no weapons | That's **Player aircraft load from base stores** working: load with the ground crew. Switch it off in Settings → Base Supplies if you don't want it. |
| A unit's buy button is greyed out with "Not in service until …" | The campaign date is before the unit's introduction year. Wait for that year, pick an older unit, or switch **Restrict unit purchases by date** off. See [[Era-Correct Units]]. |
| A SAM site isn't where it is on the campaign map | [[Terrain Placement]] moved it off a slope, road or out of a town at mission start; `dcs.log` says why. |
| A mission crashed and the turn was lost | Load the previous turn from `Saves\TurnBackups\<campaign>`. See [[Save Backups]]. |
| The Discord text has a stray `\` before a symbol | That's the escaping that keeps Discord from formatting it; Discord hides the `\` when it shows the message. |
| GitHub Desktop can't pull or push | A local commit contains `.venv` or other junk. Reset the local branch to `origin/dev` (files on disk are kept). |
| Files always show as changed in GitHub Desktop | Their line endings differ from what's on GitHub. Commit them once from GitHub Desktop, which normalises them. |
| A red cross on GitHub's **Actions** tab | A test failed on that commit. Open the run, then the red job, to see which test and why. |
