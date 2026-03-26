## AppImage (recommandé)

Aucune installation nécessaire — télécharger, rendre exécutable, lancer.

### Téléchargement
- [GitHub Releases](https://github.com/Marc1326/Anvil-Organizer/releases/latest)
- [Nexus Mods](https://www.nexusmods.com/cyberpunk2077/mods/TODO)

### Lancer
```bash
chmod +x Anvil_Organizer-1.1.0-x86_64.AppImage
./Anvil_Organizer-1.1.0-x86_64.AppImage
```

---

## Depuis les sources

### Prérequis
- Python 3.11+
- Git

### Installation rapide
```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
chmod +x install.sh
./install.sh
```

Cela crée un environnement virtuel, installe les dépendances et ajoute une entrée dans le menu des applications.

### Installation manuelle

> ⚠️ L'installation manuelle ne crée pas d'entrée de bureau. L'application devra être lancée depuis le terminal à chaque fois. Utilisez `install.sh` ou l'AppImage pour une meilleure expérience.

```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

## Paquets (à venir)
- 📦 AUR (Arch/CachyOS/Manjaro)
- 📦 .deb (Debian/Ubuntu/Mint)
- 📦 .rpm (Fedora/openSUSE)
