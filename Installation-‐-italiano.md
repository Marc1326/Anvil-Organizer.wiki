## AppImage (consigliato)

Nessuna installazione necessaria — scarica, rendi eseguibile, avvia.

### Download
- [GitHub Releases](https://github.com/Marc1326/Anvil-Organizer/releases/latest)
- [Nexus Mods](https://www.nexusmods.com/cyberpunk2077/mods/TODO)

### Avvio
```bash
chmod +x Anvil_Organizer-1.1.0-x86_64.AppImage
./Anvil_Organizer-1.1.0-x86_64.AppImage
```

---

## Dal codice sorgente

### Requisiti
- Python 3.11+
- Git

### Installazione rapida
```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
chmod +x install.sh
./install.sh
```

Questo crea un ambiente virtuale, installa le dipendenze e aggiunge una voce nel menu delle applicazioni.

### Installazione manuale

> ⚠️ L'installazione manuale non crea una voce nel desktop. L'applicazione dovrà essere avviata dal terminale ogni volta. Usa `install.sh` o l'AppImage per un'esperienza migliore.

```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

## Pacchetti (in arrivo)
- 📦 AUR (Arch/CachyOS/Manjaro)
- 📦 .deb (Debian/Ubuntu/Mint)
- 📦 .rpm (Fedora/openSUSE)
