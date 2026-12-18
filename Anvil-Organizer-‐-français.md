# Anvil Organizer (Français)

Un gestionnaire de mods natif pour Linux — l'alternative open-source à Mod Organizer 2.

> ✅ **Fonctionnalités terminées** — Les fonctions générales sont finalisées. Le développement continue avec les corrections de bugs, les plugins de jeux et les applications auxiliaires nécessaires à certains jeux.

## Jeux supportés (7 complets + 28 Beta)

### Support complet

| Jeu | Moteur | Notes |
|-----|--------|-------|
| Cyberpunk 2077 | REDengine 4 | CET, RED4ext, REDmod |
| Red Dead Redemption 2 | RAGE | ASI Loader |
| The Witcher 3: Wild Hunt | REDengine 3 | Script Merger |
| Baldur's Gate 3 | Divinity Engine | modsettings.lsx, NativeModLoader, BG3WASD |
| Skyrim Special Edition | Creation Engine | SKSE64 Proton Shim, empaquetage BA2, plugins.txt |
| Fallout 4 | Creation Engine | F4SE Proton Shim, empaquetage BA2, plugins.txt |
| Starfield | Creation Engine 2 | SFSE Proton Shim, Address Library |

### Beta (28 jeux — plugin prêt, retours bienvenus)

| Jeu | Moteur |
|-----|--------|
| Mount & Blade II: Bannerlord | TaleWorlds Engine |
| Blade & Sorcery | Unity |
| Control | Northlight Engine |
| Dark Souls: Remastered | FromSoftware Engine |
| Darkest Dungeon | Custom Engine |
| Divinity: Original Sin Enhanced Edition | Divinity Engine |
| Dragon Age 2 | Eclipse Engine |
| Dragon Age: Origins | Eclipse Engine |
| Dragon's Dogma: Dark Arisen | MT Framework |
| Elden Ring | FromSoftware Engine |
| Fallout 3 | Gamebryo |
| Final Fantasy VII Remake | Unreal Engine 4 |
| Hogwarts Legacy | Unreal Engine 5 |
| Kingdom Come: Deliverance | CryEngine |
| Monster Hunter: World | MT Framework |
| Morrowind | Gamebryo |
| NieR: Automata | Custom Engine |
| No Man's Sky | Custom Engine |
| Oblivion Remastered | Unreal Engine 5 |
| Sekiro: Shadows Die Twice | FromSoftware Engine |
| Stardew Valley | Custom (SMAPI) |
| Stellar Blade | Unreal Engine 4 |
| Subnautica | Unity |
| The Witcher | Aurora Engine |
| The Witcher 2 | REDengine |
| Valheim | Unity |
| Fallout: New Vegas | Gamebryo |
| Ghost Recon Breakpoint | AnvilNext / Forge |

## Fonctionnalités

- Application Linux native (Python + PySide6/Qt)
- Support multi-jeux via un système de plugins
- Gestion du stockage pour les composants, les instances de jeu et le répertoire de données complet d’Anvil
- Système de plugins ouvert — ajouter de nouveaux jeux via l'interface (Fichier → Créer un plugin de jeu)
- Éditeur de plugins pour modifier les plugins de jeux existants
- Définitions de frameworks basées sur JSON
- Système de profils avec mods actifs par profil (mieux que MO2 !)
- Sous-séparateurs : un niveau à l’intérieur d’un séparateur, comme un sous-dossier (clic droit → Tous les mods → Créer un sous-séparateur). Ils sont en retrait et peuvent être repliés, déplacés (leurs mods suivent), renommés et colorés. Ce que règle un séparateur (partage depuis Default, dossier cible, profil) vaut toujours pour tout son bloc. Pas pour Baldur's Gate 3
- Activer les mods d’un séparateur : clic droit sur le séparateur → « Tout activer dans le séparateur » ou « Tout désactiver dans le séparateur ». Les mods de ses sous-séparateurs sont inclus. « Tout activer » (tout le profil) demande d’abord confirmation.
- Première liaison d’un profil nouvellement créé à Default : une fenêtre demande quels mods de Default le profil reçoit – reprendre d’un autre profil, démarrer vide ou les cocher un par un. Une sauvegarde est faite avant
- Déploiement par liens symboliques par défaut, avec OverlayFS en option
- Intégration de l'API Nexus Mods (SSO-Login, clé API, téléchargements directs, liens nxm://)
- Onglet info Nexus — récupérer les détails du mod en un clic, afficher dans le dialogue de détails
- Détection de conflits avec indicateurs visuels
- Catégories de mods avec assignation primaire/secondaire
- Détection automatique des frameworks et installation directe (CET, RED4ext, F4SE, SFSE, SKSE64, etc.)
- Framework Reverse-Sync — détecte les versions plus récentes des frameworks et les préserve
- Crash-Helper pour Cyberpunk 2077 (☰ / Outils → Crash-Helper) : sauvegarde les logs après chaque partie, montre le suspect avec les preuves, les sessions, la santé et les prérequis, sonne la cloche à chaque nouveau plantage, et la « Bissection » trouve un mod qui n’écrit rien dans les logs ; l’alerte précoce montre les nouvelles erreurs d’un mod (« fissure ») avant le plantage et propose quoi faire (désactiver le mod, activer un prérequis, page Nexus) ; avec Advanced Crash Reporter, il vérifie aussi que chaque mod activé arrive dans le jeu ; la page « Ordre de chargement » trouve les mods qui se gênent en jeu (un patch sous son original, deux corps, un mod de pieds en trop, des variantes activées ensemble …), explique pourquoi et remet l'ordre en un clic ; sous « Interfèrent », elle montre les mods qui remplacent le même endroit du jeu ou que Nexus marque comme remplacés ou incompatibles, avec « Tester séparément » (bissection avec seulement ces deux mods) et « Voulu » ; plusieurs mods pour le même thème (conduite, boutiques de charcudocs, prix, circulation) apparaissent comme indice ; deux mods qui ont besoin du même emplacement de cyberware (p. ex. Raven Gemini 3 et Edgerunner Expanded) sont signalés en rouge – un patch qui libère l'emplacement est reconnu ; à l'installation et à l'activation, la cloche prévient si un mod gêne un mod activé
- Patchs du jeu pour Cyberpunk 2077 : une fois par jour, Anvil demande à Steam la version la plus récente du jeu (désactivable : Paramètres → Liste des mods ; Steam ne voit que l'adresse IP). Si ton jeu est plus ancien, Anvil demande avant de récupérer une mise à jour de mod ou de framework sans doute déjà faite pour le nouveau patch (« Récupérer toutes les mises à jour » les laisse de côté au départ), et avant que Steam ne mette le jeu à jour au lancement tant que des frameworks n'ont pas de mise à jour. Les mods qui n'ont pas fonctionné au dernier lancement (refusés par RED4ext ou script non compilable) portent un sablier dans la colonne « Version » ; il disparaît dès que le mod fonctionne de nouveau
- Vérification propre des mises à jour des frameworks : une fois par jour sur Nexus, affichée dans la section des frameworks et, avant la mise à jour, une fenêtre avec la version installée et la nouvelle, la version du jeu et les modifications
- Séparateurs repliables avec couleurs personnalisées
- Glisser-déposer multi-sélection : déplacer plusieurs mods à la fois
- Panneau de filtres avec chips de propriétés et de catégories
- Sauvegarde et restauration (un ZIP par instance : ordre de chargement, mods activés, liste des plugins, groupes et paramètres de jeu de tous les profils, frameworks activés/désactivés, catégories, propriétés, meta.ini et choix FOMOD — sans fichiers de mods). La restauration écrase dans le jeu les INI du profil auquel ils appartiennent à ce moment (généralement le profil actif) — sauf si le jeu tourne, si « INIs locaux » est désactivé ou si le nettoyage du dossier du jeu échoue
- Vérification des mises à jour uniquement pour une installation depuis les sources (git) : Aide → Rechercher des mises à jour. Les versions Flatpak, AUR et AppImage ne vérifient pas elles-mêmes les mises à jour
- Navigateur de sauvegardes (affichage des saves, ouverture dans le gestionnaire de fichiers)
- Mise en évidence des conflits de mods (clic sur mod → gagnants en vert, perdants en rouge)
- Dialogue de détails du mod avec navigation suivant/précédent et onglet images
- Gestionnaire de liens NXM (téléchargements en un clic depuis Nexus Mods)
- Verrouillage jeu actif — l'interface est verrouillée pendant qu'un jeu est en cours
- SKSE64 Proton Shim (permet SKSE64 sous Linux/Proton pour Skyrim SE)
- F4SE Proton Shim (permet F4SE sous Linux/Proton — première mondiale !)
- SFSE Proton Shim (permet SFSE sous Linux/Proton)
- BG3 liste de mods unifiée avec auto-deploy vers modsettings.lsx
- BG3 support des frameworks (NativeModLoader, BG3WASD)
- Déploiement natif des archives Forge de Ghost Recon Breakpoint avec sauvegarde et restauration vérifiées
- Multilingue (7 langues : EN, DE, ES, FR, IT, PT, RU)
- Panneau de logs pour le débogage

## Pages

- [Méthodes de déploiement et OverlayFS](Deployment-Methods-‐-français)
- [Installation](Installation-‐-français)
