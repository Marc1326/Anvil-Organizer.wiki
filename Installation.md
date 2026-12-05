## Installer Script (recommended)

One command to install Anvil with desktop entry and NXM handler:

```bash
curl -sSL https://gitlab.com/Marc13261/anvil-organizer/-/raw/main/Anvil-Organizer-installer.sh | bash
```

This downloads the latest AppImage to `~/Applications/`, creates a desktop entry, and registers the NXM link handler. No `sudo` required.

---

## AppImage (manual)

Download from [GitLab Releases](https://gitlab.com/Marc13261/anvil-organizer/-/releases), make executable, run:

```bash
chmod +x Anvil_Organizer-*-x86_64.AppImage
./Anvil_Organizer-*-x86_64.AppImage
```

---

## .deb Package (Debian / Ubuntu)

Download from [GitLab Releases](https://gitlab.com/Marc13261/anvil-organizer/-/releases), then:

```bash
sudo apt install ./anvil-organizer_*_amd64.deb
```

---

## AUR (Arch Linux, CachyOS, EndeavourOS, Manjaro)

```bash
paru -S anvil-organizer
```

---

## From Source

### Requirements
- Python 3.11+
- Git

### Quick Install
```bash
git clone https://gitlab.com/Marc13261/anvil-organizer.git
cd anvil-organizer
chmod +x install.sh
./install.sh
```

This creates a virtual environment, installs dependencies, and adds a desktop entry to your app menu.

### Manual Install

> ⚠️ Manual install does not create a desktop entry. You will need to start the app from the terminal each time. Use the installer script or the AppImage instead for a better experience.

```bash
git clone https://gitlab.com/Marc13261/anvil-organizer.git
cd anvil-organizer
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```
