# For Developers

## Repo layout (fork additions)

| Where | What |
|---|---|
| `game/logistics/` | Warehouses, weapon stores, transfers, cargo, fuel, capture, REDFOR logistics, repairs, recon intel, turn report, Discord summary, Campaign tab data, kneeboard supply data |
| `game/missiongenerator/luadata.py` | Writes the fork's data tables into the mission (run before the plugin scripts that read them) |
| `game/persistency.py` | Autosave and per-turn backups (`turn_backup`) |
| `game/missiongenerator/kneeboard.py` | Kneeboard pages, incl. Load Sheet and Base Supply |
| `qt_ui/windows/logistics/` | The Logistics window and its Campaign tab |
| `qt_ui/windows/QTurnReportWindow.py` | Turn report window and Copy for Discord |
| `resources/plugins/base/` | Mission scripts: state reporting, warehouse stocking, cargo |
| `resources/plugins/ship_weapons/` | Ship rearming at sea |
| `client/` | The campaign map (React + TypeScript) |
| `tests/` | Python tests (pytest), incl. Lua tests that run the mission scripts in Lua 5.1 against a mock of DCS |

## Tests

```powershell
py -3.11 -m pytest tests
cd client
npm test
```

GitHub runs these on every push (**Actions** tab):

| Job | Runs on | Notes |
|---|---|---|
| Python tests | Windows | Lua tests are skipped (no Lua on Windows) |
| Python + Lua tests | Linux | Installs Lua 5.1 and Qt's system libraries; kneeboard drawing tests are skipped (no Windows font) |
| Typescript tests | Windows | The map client |
| black | Linux | Formatting, black 26.3.1 (same as `requirements.txt`) |
| mypy | Windows | Type checks on `game` and `tests` |
| Build | Windows | Builds the map and the program with PyInstaller |

Everything a test needs must be in `requirements.txt` (Python) or `client/package-lock.json` (map): GitHub installs only those.

## Workflow

- Work on `dev`. Commit and push from GitHub Desktop.
- Format with the black version pinned in `requirements.txt`.
- Keep each file's line endings as they are on GitHub.
- New settings go in the fork's sections (Base Supplies, REDFOR Logistics, Battlefield); old saves get their default automatically.

## Syncing with upstream

The fork started from upstream commit `c948c03b` (15 May 2026, #731) and was last synced up to upstream `49e8067f` (28 Aug 2026).

1. `git fetch upstream`
2. `git merge upstream/dev` into `dev`, and resolve conflicts by hand.
3. Run all tests, then build and generate a mission before pushing.

Things the fork keeps on purpose during a merge: logistics, convoys and motorpool code, front-line clusters, map overlay persistence, the pydcs pin (upstream's pin plus the DTC commit), the "Bases captured" row, and the Super Hornet mod's FPU-8A weapon ids (upstream uses FPU-12A for mod 2.4.5; switch only when the mod is updated).

## Adding to this wiki

Each feature page follows the same four parts:

```markdown
# <Feature name>

<One sentence: what it does for the player.>

**Where to find it:** <window, tab, map right-click, F10 menu>

## How it works
1. <step>

## Rules and numbers
<thresholds, costs, timers>

**Limits:** <what it does not do yet>
```

Add the page to `_Sidebar.md` and a row to [[Changelog]].
