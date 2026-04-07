## Script d'installation (recommandé)

Une seule commande pour installer Anvil avec entrée de bureau et handler NXM :

```bash
curl -sSL https://raw.githubusercontent.com/Marc1326/Anvil-Organizer/main/Anvil-Organizer-installer.sh | bash
```

Cela télécharge la dernière AppImage dans `~/Applications/`, crée une entrée de bureau et enregistre le handler de liens NXM. Aucun `sudo` requis.

---

## AppImage (manuel)

Télécharger depuis [GitHub Releases](https://github.com/Marc1326/Anvil-Organizer/releases/latest), rendre exécutable, lancer :

```bash
chmod +x Anvil_Organizer-*-x86_64.AppImage
./Anvil_Organizer-*-x86_64.AppImage
```

---

## Paquet .deb (Debian / Ubuntu)

Télécharger depuis [GitHub Releases](https://github.com/Marc1326/Anvil-Organizer/releases/latest), puis :

```bash
sudo apt install ./anvil-organizer_*_amd64.deb
```

---

## AUR (Arch Linux, CachyOS, EndeavourOS, Manjaro)

```bash
paru -S anvil-organizer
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

> ⚠️ L'installation manuelle ne crée pas d'entrée de bureau. L'application devra être lancée depuis le terminal à chaque fois. Utilisez le script d'installation ou l'AppImage pour une meilleure expérience.

```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```
