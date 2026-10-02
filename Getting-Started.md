# Getting Started

The program is built from two parts: the **campaign map** (a web page in the `client` folder) and the **program itself** (built with PyInstaller). Always build the map first.

## Once per PC

1. Install **Python 3.11** and **Node.js** (LTS).
2. Install **GitHub Desktop** and clone `krazyj83/dcs-retribution-danica-edition`, e.g. to `H:\Dokumenter\GitHub\dcs-retribution-danica-edition`.
3. In PowerShell:

```powershell
cd H:\Dokumenter\GitHub\dcs-retribution-danica-edition
py -3.11 -m pip install -r requirements.txt
cd client
npm ci
cd ..
```

`pip install -r requirements.txt` installs the exact Python package versions the game is tested with. `npm ci` does the same for the map, using `client\package-lock.json`.

## Every build

1. In GitHub Desktop: **Fetch origin**, then **Pull origin**, so your copy matches GitHub.
2. Build the map, then the program:

```powershell
cd H:\Dokumenter\GitHub\dcs-retribution-danica-edition
cd client
npm ci
npm run build
cd ..
py -3.11 -m PyInstaller pyinstaller.spec --noconfirm --clean
```

3. Run `dist\dcs-retribution\retribution_main.exe`.

`npm ci` is only needed when `client\package-lock.json` changed, but it's always safe. `npm run build` is only needed when anything under `client\src` changed, but it's also always safe.

## Where things are

| What | Where |
|---|---|
| Program log | `dist\dcs-retribution\logs\retribution.log` |
| Saves | `Saved Games\DCS\Retribution\Saves` |
| Per-turn backups | `Saved Games\DCS\Retribution\Saves\TurnBackups\<campaign>` (see [[Save Backups]]) |
| Kneeboards | written into each generated mission (`.miz`) |
| DCS log (mission scripts) | `Saved Games\DCS\Logs\dcs.log` |

## Keeping the repo clean

- Never commit `.venv`, `dist`, `build` or `commit_list.txt`. Check the file list in GitHub Desktop before **Commit to dev**.
- Commit and push from GitHub Desktop rather than uploading through the website: Desktop handles deleted files and line endings for you.
- Every push runs the automatic checks on GitHub (**Actions** tab). A green tick means all tests passed; a red cross shows which test failed. See [[For Developers]].
