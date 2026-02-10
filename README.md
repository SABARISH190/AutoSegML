# AutoSegML

**AutoSegML: A Lightweight ML-Assisted Automatic Download Folder Segregation System**

AutoSegML monitors a download folder in the background and processes files through a fixed pipeline:

`Watcher -> Queue -> Stabilizer -> Rule+ML -> Mover -> Logger`

## 1. Local Development

1. Create and activate a virtual environment (optional but recommended).
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run locally:

```bash
python main.py
```

The desktop utility window starts. Auto-start is controlled by `ui.auto_start` in `config.yaml`.

## 2. Build Windows Binary

Use the exact build flow:

```powershell
pyinstaller --onefile --noconsole --icon "fav-icon.png" `
  --add-data "model;model" `
  --add-data "config.yaml;." `
  --add-data "logo.png;." `
  --add-data "fav-icon.png;." `
  main.py
```

Output file:

`dist/main.exe`

Rename:

`dist/AutoSegML.exe`

You can run `build.ps1` to automate build + rename:

```powershell
.\build.ps1
```

`build.ps1` also converts `fav-icon.png` into a Windows `.ico` during packaging so the executable icon is applied reliably.

## 3. GitHub Release Distribution

Do **not** commit `.exe` files into the repository.

1. Go to **Releases -> Create a new release**
2. Tag: `v1.0.0`
3. Upload: `AutoSegML.exe`

Latest binary link pattern:

`https://github.com/<username>/<repo>/releases/latest/download/AutoSegML.exe`

## 4. Vercel Product Website

The static site is under `website/` and includes:

1. Product description
2. Features
3. Screenshot section
4. Supported OS
5. Download button

Download button URL lives only in the website UI, not in Python runtime code.

## 5. Runtime Flow (User Side)

1. User opens the AutoSegML website
2. User clicks Download
3. Browser downloads `AutoSegML.exe` from GitHub Releases
4. User runs `AutoSegML.exe`
5. Background runtime starts:
   `Watcher -> Queue -> Stabilizer -> Classifier -> Mover -> Logger`

## 6. Branding Assets

1. `logo.png` is used in the application UI and website.
2. `fav-icon.png` is used as website favicon and window icon.
3. `build/icon/fav-icon.ico` is used as the executable build icon.

## 7. Configuration

Edit `config.yaml` to change:

1. Watch folder
2. Destination root
3. Extension rules
4. ML review threshold
5. Stabilizer timings
6. Move retry policy
7. Document subfolder mapping

## 8. Project Layout

```text
AutoSegML/
  autosml/                # Runtime modules
  model/model.json        # Lightweight ML token model
  website/                # Vercel static UI
  config.yaml             # Runtime config
  build.ps1               # PyInstaller build helper
  main.py                 # Desktop app entrypoint
```
