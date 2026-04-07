## Installer Script (empfohlen)

Ein Befehl um Anvil mit Desktop-Eintrag und NXM-Handler zu installieren:

```bash
curl -sSL https://raw.githubusercontent.com/Marc1326/Anvil-Organizer/main/Anvil-Organizer-installer.sh | bash
```

Das lädt die neueste AppImage nach `~/Applications/`, erstellt einen Desktop-Eintrag und registriert den NXM-Link-Handler. Kein `sudo` nötig.

---

## AppImage (manuell)

Von [GitHub Releases](https://github.com/Marc1326/Anvil-Organizer/releases/latest) herunterladen, ausführbar machen, starten:

```bash
chmod +x Anvil_Organizer-*-x86_64.AppImage
./Anvil_Organizer-*-x86_64.AppImage
```

---

## .deb Paket (Debian / Ubuntu)

Von [GitHub Releases](https://github.com/Marc1326/Anvil-Organizer/releases/latest) herunterladen, dann:

```bash
sudo apt install ./anvil-organizer_*_amd64.deb
```

---

## AUR (Arch Linux, CachyOS, EndeavourOS, Manjaro)

```bash
paru -S anvil-organizer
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

> ⚠️ Die manuelle Installation erstellt keinen Desktop-Eintrag. Die App muss jedes Mal über das Terminal gestartet werden. Nutze das Installer Script oder das AppImage für eine bessere Erfahrung.

```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```
