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
| Fallout 4 | Creation Engine | 🔧 En développement (système de load-order en attente) |
| Starfield | Creation Engine 2 | 🔧 En développement (système de load-order en attente) |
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
- Détection de conflits avec indicateurs visuels
- Catégories de mods avec assignation primaire/secondaire
- Détection automatique des frameworks et installation directe (CET, RED4ext, etc.)
- Séparateurs repliables avec couleurs personnalisées
- Panneau de filtres avec chips de propriétés et de catégories
- Sauvegarde et restauration (ZIP avec préservation de meta.ini)
- Vérification automatique des mises à jour (GitHub Releases)
- Navigateur de sauvegardes (affichage des saves, ouverture dans le gestionnaire de fichiers)
- Mise en évidence des conflits de mods (clic sur mod → gagnants en vert, perdants en rouge)
- Gestionnaire de liens NXM (téléchargements en un clic depuis Nexus Mods)
- F4SE Proton Shim (permet F4SE sous Linux/Proton — première mondiale !)
- Multilingue (7 langues : EN, DE, ES, FR, IT, PT, RU)
- Support de BG3 avec workflow séparé pour les fichiers PAK
- Panneau de logs pour le débogage

## Pages

- [Installation](Installation-‐-français)
