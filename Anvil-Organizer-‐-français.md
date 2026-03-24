# Anvil Organizer (Français)

Un gestionnaire de mods natif pour Linux — l'alternative open-source à Mod Organizer 2.

> ⚠️ **Développement précoce** — Anvil Organizer est en cours de développement actif. Des bugs et des changements sont à prévoir.

## Jeux supportés

| Jeu | Moteur | Statut |
|-----|--------|--------|
| Cyberpunk 2077 | REDengine 4 | ✅ Support complet |
| Baldur's Gate 3 | Divinity Engine | ✅ Support complet |
| The Witcher 3 | REDengine 3 | ✅ Support complet |
| Red Dead Redemption 2 | RAGE | ✅ Support complet |
| Skyrim Special Edition | Creation Engine | 🔧 En développement (système de load-order en attente) |
| Fallout 4 | Creation Engine | ✅ Support complet (F4SE Proton Shim, empaquetage BA2) |
| Starfield | Creation Engine 2 | ✅ Support complet (SFSE Proton Shim, Address Library) |
| Fallout: New Vegas | Gamebryo | ⚠️ Plugin prêt (non testé) |
| Fallout 3 | Gamebryo | ⚠️ Plugin prêt (non testé) |
| Morrowind | Gamebryo | ⚠️ Plugin prêt (non testé) |
| Oblivion Remastered | Unreal Engine 5 | ⚠️ Plugin prêt (non testé) |
| Elden Ring | FromSoftware Engine | ⚠️ Plugin prêt (non testé) |
| Mount & Blade II: Bannerlord | TaleWorlds Engine | ⚠️ Plugin prêt (non testé) |
| Stardew Valley | Custom (SMAPI) | ⚠️ Plugin prêt (non testé) |

## Fonctionnalités

- Application Linux native (Python + PySide6/Qt)
- Support multi-jeux via un système de plugins
- Système de profils avec mods actifs par profil (mieux que MO2 !)
- Déploiement basé sur les liens symboliques (pas de système de fichiers virtuel)
- Intégration de l'API Nexus Mods (SSO-Login, clé API, téléchargements directs, liens nxm://)
- Onglet info Nexus — récupérer les détails du mod en un clic, afficher dans le dialogue de détails
- Détection de conflits avec indicateurs visuels
- Catégories de mods avec assignation primaire/secondaire
- Détection automatique des frameworks et installation directe (CET, RED4ext, F4SE, SFSE, etc.)
- Framework Reverse-Sync — détecte les versions plus récentes des frameworks et les préserve
- Séparateurs repliables avec couleurs personnalisées
- Glisser-déposer multi-sélection : déplacer plusieurs mods à la fois
- Panneau de filtres avec chips de propriétés et de catégories
- Sauvegarde et restauration (ZIP avec préservation de meta.ini)
- Vérification automatique des mises à jour (GitHub Releases)
- Navigateur de sauvegardes (affichage des saves, ouverture dans le gestionnaire de fichiers)
- Mise en évidence des conflits de mods (clic sur mod → gagnants en vert, perdants en rouge)
- Dialogue de détails du mod avec navigation suivant/précédent et onglet images
- Gestionnaire de liens NXM (téléchargements en un clic depuis Nexus Mods)
- Verrouillage jeu actif — l'interface est verrouillée pendant qu'un jeu est en cours
- F4SE Proton Shim (permet F4SE sous Linux/Proton — première mondiale !)
- SFSE Proton Shim (permet SFSE sous Linux/Proton)
- BG3 liste de mods unifiée avec auto-deploy vers modsettings.lsx
- BG3 support des frameworks (NativeModLoader, BG3WASD)
- Multilingue (7 langues : EN, DE, ES, FR, IT, PT, RU)
- Panneau de logs pour le débogage

## Pages

- [Installation](Installation-‐-français)
