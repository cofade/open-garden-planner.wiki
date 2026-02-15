# Installation Guide

## Windows Installer (Recommended)

Download the latest installer from the [Releases](https://github.com/cofade/open-garden-planner/releases/latest) page.

Run the installer and follow the wizard. It will:
- Install to `C:\Program Files\Open Garden Planner` (configurable)
- Create Start Menu and optional desktop shortcuts
- Optionally associate `.ogp` files so you can double-click to open them
- Register in Add/Remove Programs for clean uninstallation

**System requirements:** Windows 10+ (64-bit), 4 GB RAM, 200 MB disk space.

### Verify Your Download

Each release includes a `SHA256SUMS.txt` file. To verify the installer integrity:

```powershell
# PowerShell — replace <version> with the actual version you downloaded
(Get-FileHash .\OpenGardenPlanner-<version>-Setup.exe -Algorithm SHA256).Hash
```

Compare the output with the hash in `SHA256SUMS.txt` from the release page.

## Install from Source

Requires Python 3.11+ and Git.

```bash
git clone https://github.com/cofade/open-garden-planner.git
cd open-garden-planner
python -m venv venv
venv\Scripts\activate     # Windows
# source venv/bin/activate  # Linux/Mac
pip install -e .
python -m open_garden_planner
```

## Build the Installer Yourself

If you prefer to build the installer from source:

```bash
git clone https://github.com/cofade/open-garden-planner.git
cd open-garden-planner
python -m venv venv
venv\Scripts\activate
pip install -e .
pip install pyinstaller

# Build PyInstaller bundle + NSIS installer (requires NSIS: https://nsis.sourceforge.io/)
python installer/build_installer.py
```

The installer will be created in the `dist\` directory.

## Plant Database (Optional)

To enable online plant search, see the [Plant API Setup Guide](https://github.com/cofade/open-garden-planner/blob/master/docs/03-context-and-scope/PLANT_API_SETUP.md).
