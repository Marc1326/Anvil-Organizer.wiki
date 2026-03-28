# Migration de Windows vers Linux

Vous souhaitez transférer vos mods de Windows (MO2) vers Linux (Anvil Organizer) ? Ce guide couvre toutes les méthodes disponibles.

## Prérequis

- Anvil Organizer installé sur Linux
- Accès à vos données MO2 (via l'une des méthodes ci-dessous)

## Méthode 1 : GoodbyeWindows Toolkit (Recommandé)

[GoodbyeWindows](https://github.com/Marc1326/GoodbyeWindows) est un outil gratuit qui automatise le processus de migration.

### Processus

1. **Windows :** Lancer GoodbyeWindows Exporter
2. **Windows :** Sélectionner l'instance MO2 → exporter
3. **Transfert :** Transférer le fichier .gbw par USB, cloud ou réseau
4. **Linux :** Lancer GoodbyeWindows Importer → importer dans Anvil

### Modes d'exportation

| Mode | Taille | Que transfère-t-on ? |
|------|--------|---------------------|
| Métadonnées seules (.gbw) | ~Ko | Ordre de chargement, IDs Nexus, catégories — les mods doivent être retéléchargés sur Linux |
| Exportation complète | Plusieurs Go | Tous les fichiers de mods + métadonnées sur USB/disque externe |
| Réseau | Plusieurs Go | Transfert direct par LAN (pas de USB nécessaire) |

## Méthode 2 : Lire la partition NTFS directement (Dual-Boot)

Si vous avez Windows et Linux sur la même machine, vous pouvez lire les données MO2 directement depuis la partition Windows.

### Monter une partition NTFS

**1. Trouver votre partition :**

```bash
lsblk -f
```

Cherchez les partitions avec `ntfs` ou `ntfs3` comme système de fichiers. Typiquement : `/dev/sda1`, `/dev/nvme0n1p3`, etc.

**2. Créer un point de montage :**

```bash
sudo mkdir -p /mnt/windows
```

**3. Monter la partition :**

```bash
sudo mount -t ntfs3 /dev/sda2 /mnt/windows
```

Remplacez `/dev/sda2` par votre partition réelle.

**4. Définir les permissions (si l'accès est refusé) :**

```bash
sudo mount -t ntfs3 -o uid=$(id -u),gid=$(id -g),fmask=0022,dmask=0022 /dev/sda2 /mnt/windows
```

**5. Montage automatique au démarrage (optionnel) :**

Ajoutez cette ligne dans `/etc/fstab` :

```
/dev/sda2  /mnt/windows  ntfs3  defaults,uid=1000,gid=1000,fmask=0022,dmask=0022  0  0
```

> **Astuce :** Utilisez l'UUID au lieu de `/dev/sdX` pour un montage plus fiable :
> ```bash
> blkid /dev/sda2
> ```
> Dans fstab : `UUID=XXXX-XXXX /mnt/windows ntfs3 defaults,uid=1000,gid=1000 0 0`

### Trouver les données MO2

Après le montage, MO2 se trouve typiquement dans :

```
/mnt/windows/Users/<Nom>/AppData/Local/ModOrganizer/
/mnt/windows/Modding/MO2/
/mnt/windows/Program Files/Mod Organizer 2/
```

## Méthode 3 : Clé USB / Disque externe

1. **Windows :** Copier le dossier MO2 sur la clé USB :
   - `mods/` — tous les dossiers de mods
   - `profiles/` — ordre de chargement et paramètres
   - `ModOrganizer.ini` — configuration de l'instance
2. **Linux :** Brancher la clé USB (se monte généralement automatiquement)
3. **Linux :** Copier les mods dans l'instance Anvil ou utiliser GoodbyeWindows Importer

## Méthode 4 : Transfert réseau (LAN)

Avec le GoodbyeWindows Toolkit :

1. **Windows :** Démarrer l'Exporter → choisir « Transfert réseau »
2. **Windows :** L'adresse IP et le PIN s'affichent
3. **Linux :** Démarrer l'Importer → choisir « Réseau » → entrer IP + PIN
4. Les données sont transférées directement via votre réseau local

> **Condition :** Les deux PCs doivent être sur le même réseau.

## Que transfère-t-on ?

| Données | Automatique ? | Notes |
|---------|-------------|-------|
| Ordre de chargement (modlist.txt) | Oui | Converti au format Anvil v2 |
| Fichiers de mods | Selon la méthode | L'export métadonnées seules nécessite un retéléchargement |
| IDs Nexus | Oui | Permet le retéléchargement depuis Nexus Mods |
| Catégories | Oui | Mappées aux catégories Anvil |
| Profils | Oui | Tous les profils sont importés |
| Ordre des plugins | Oui | Pour les jeux avec système de plugins (Skyrim, Fallout) |
| Réglages INI | Non | Doivent être transférés manuellement |
| Données FNIS/Nemesis | Non | Doivent être régénérées sur Linux |
| Sauvegardes | Non | Doivent être copiées manuellement |

## Liste de vérification pour la migration

- [ ] Tous les mods souhaités notés/exportés sur Windows
- [ ] Clé API Nexus Mod Manager prête (pour les téléchargements)
- [ ] Distribution Linux installée avec Anvil Organizer
- [ ] Jeu installé sur Linux (Steam/GOG avec Proton)
- [ ] Assez d'espace disque pour les mods
- [ ] Pour NTFS : Windows complètement éteint (pas d'Hibernation/Démarrage rapide !)

> **Important :** Désactivez le Démarrage rapide de Windows, sinon la partition NTFS ne peut pas être montée en toute sécurité ! Paramètre : Panneau de configuration → Options d'alimentation → Choisir l'action des boutons d'alimentation → Désactiver le démarrage rapide.

## Dépannage

### « Permission refusée » sur NTFS

```bash
sudo ntfsfix /dev/sda2
sudo mount -t ntfs3 -o uid=$(id -u),gid=$(id -g) /dev/sda2 /mnt/windows
```

### La partition NTFS est en lecture seule

Le Démarrage rapide de Windows était actif. Solution :
1. Démarrer Windows → désactiver le Démarrage rapide → éteindre
2. Ou : `sudo ntfsfix -d /dev/sda2`

### Les fichiers de mods ont des majuscules/minuscules incorrectes

Linux distingue les majuscules des minuscules, Windows non. Anvil Organizer gère cela automatiquement lors du déploiement.
