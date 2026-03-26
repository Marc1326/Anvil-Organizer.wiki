## AppImage (empfohlen)

Keine Installation nötig — herunterladen, ausführbar machen, starten.

### Download
- [GitHub Releases](https://github.com/Marc1326/Anvil-Organizer/releases/latest)
- [Nexus Mods](https://www.nexusmods.com/cyberpunk2077/mods/TODO)

### Starten
```bash
chmod +x Anvil_Organizer-1.1.0-x86_64.AppImage
./Anvil_Organizer-1.1.0-x86_64.AppImage
```

---

## Vom Quellcode

### Voraussetzungen
- Python 3.11+
- Git

### Schnellinstallation
```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
chmod +x install.sh
./install.sh
```

Das erstellt eine virtuelle Umgebung, installiert Abhängigkeiten und fügt einen Eintrag im Anwendungsmenü hinzu.

### Manuelle Installation

> ⚠️ Die manuelle Installation erstellt keinen Desktop-Eintrag. Die App muss jedes Mal über das Terminal gestartet werden. Nutze `install.sh` oder das AppImage für eine bessere Erfahrung.

```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

## Pakete (in Arbeit)
- 📦 AUR (Arch/CachyOS/Manjaro)
- 📦 .deb (Debian/Ubuntu/Mint)
- 📦 .rpm (Fedora/openSUSE)
