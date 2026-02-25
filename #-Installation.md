## AppImage (recommended)

No installation needed — download, make executable, run.

### Download
- [GitHub Releases](https://github.com/Marc1326/Anvil-Organizer/releases/latest)
- [Nexus Mods](https://www.nexusmods.com/cyberpunk2077/mods/TODO)

### Run
```bash
chmod +x Anvil_Organizer-0.1.0-x86_64.AppImage
./Anvil_Organizer-0.1.0-x86_64.AppImage
```

---

## From Source

### Requirements
- Python 3.11+
- Git

### Quick Install
```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
chmod +x install.sh
./install.sh
```

This creates a virtual environment, installs dependencies, and adds a desktop entry to your app menu.

### Manual Install

> ⚠️ Manual install does not create a desktop entry. You will need to start the app from the terminal each time. Use `install.sh` or the AppImage instead for a better experience.

```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

## Packages (coming soon)
- 📦 AUR (Arch/CachyOS/Manjaro)
- 📦 .deb (Debian/Ubuntu/Mint)
- 📦 .rpm (Fedora/openSUSE)
