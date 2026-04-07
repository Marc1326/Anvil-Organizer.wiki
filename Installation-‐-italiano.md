## Script di installazione (consigliato)

Un comando per installare Anvil con voce nel desktop e handler NXM:

```bash
curl -sSL https://raw.githubusercontent.com/Marc1326/Anvil-Organizer/main/Anvil-Organizer-installer.sh | bash
```

Questo scarica l'ultima AppImage in `~/Applications/`, crea una voce nel desktop e registra l'handler dei link NXM. Non richiede `sudo`.

---

## AppImage (manuale)

Scaricare da [GitHub Releases](https://github.com/Marc1326/Anvil-Organizer/releases/latest), rendere eseguibile, avviare:

```bash
chmod +x Anvil_Organizer-*-x86_64.AppImage
./Anvil_Organizer-*-x86_64.AppImage
```

---

## Pacchetto .deb (Debian / Ubuntu)

Scaricare da [GitHub Releases](https://github.com/Marc1326/Anvil-Organizer/releases/latest), poi:

```bash
sudo apt install ./anvil-organizer_*_amd64.deb
```

---

## AUR (Arch Linux, CachyOS, EndeavourOS, Manjaro)

```bash
paru -S anvil-organizer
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

> ⚠️ L'installazione manuale non crea una voce nel desktop. L'applicazione dovrà essere avviata dal terminale ogni volta. Usa lo script di installazione o l'AppImage per un'esperienza migliore.

```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```
