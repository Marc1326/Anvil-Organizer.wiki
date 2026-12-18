# Anvil Organizer

A native Linux mod manager — the open-source alternative to Mod Organizer 2.

> ✅ **Feature complete** — The general feature set is finished. Development continues with bug fixes, game plugins, and companion apps required by individual games.

## Supported Games (7 Full + 28 Beta)

### Full Support

| Game | Engine | Notes |
|------|--------|-------|
| Cyberpunk 2077 | REDengine 4 | CET, RED4ext, REDmod |
| Red Dead Redemption 2 | RAGE | ASI Loader |
| The Witcher 3: Wild Hunt | REDengine 3 | Script Merger support |
| Baldur's Gate 3 | Divinity Engine | modsettings.lsx, NativeModLoader, BG3WASD |
| Skyrim Special Edition | Creation Engine | SKSE64 Proton Shim, BA2 packing, plugins.txt |
| Fallout 4 | Creation Engine | F4SE Proton Shim, BA2 packing, plugins.txt |
| Starfield | Creation Engine 2 | SFSE Proton Shim, Address Library |

### Beta (28 games — plugin ready, feedback welcome)

| Game | Engine |
|------|--------|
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

## Features

- Native Linux application (Python + PySide6/Qt)
- Multi-game support via plugin system
- Storage management for individual components, game instances, and the complete Anvil data directory
- Open Plugin System — add new games via UI (File → Create Game Plugin)
- Plugin Editor for modifying existing game plugins
- JSON-based framework definitions
- Profile system with per-profile active mods (better than MO2!)
- Subseparators: one level inside a separator, like a subfolder (right-click → All mods → Create subseparator). They are indented and can be collapsed, dragged (their mods come along), renamed and colored. What a separator controls (sharing from Default, target folder, profile) still applies to its whole block. Not for Baldur's Gate 3
- Switch the mods of one separator: right-click the separator → “Enable All in Separator” or “Disable All in Separator”. Mods in its subseparators are included. “Enable All” (whole profile) asks first.
- First time a newly created profile is linked to Default: a window asks which Default mods the profile gets – copy from another profile, start empty or pick them one by one. A backup is made first
- Symlink deployment by default, with optional OverlayFS
- Nexus Mods API integration (SSO-Login, API Key, direct downloads, nxm:// link handling)
- Nexus Info Tab — fetch mod details with one click, view in mod detail dialog
- Conflict detection with visual indicators
- Mod categories with primary/secondary support
- Framework auto-detection and direct install (CET, RED4ext, F4SE, SFSE, SKSE64, etc.)
- Crash-Helper for Cyberpunk 2077 (☰ / Tools → Crash-Helper): saves the logs after every game, shows the suspect with evidence, sessions, health and requirements, rings the bell on a new crash, and “Bisect” finds a mod that logs nothing; the early warning shows new errors of a mod (“crack”) before the game crashes and suggests what helps (turn the mod off, turn a requirement on, Nexus page); with Advanced Crash Reporter it also checks that every enabled mod arrives in the game; the “Load order” page finds mods that get in each other's way in game (a patch below its original, two bodies, a feet mod too many, variants enabled twice …), explains why and fixes the order with one click; under “Interfere” it shows mods that replace the same spot in the game or that Nexus marks as replaced or incompatible, with “Test separately” (Bisect with just those two mods) and “Intended”; several mods for the same topic (driving, ripperdoc shops, prices, traffic) show up as a hint; two mods that need the same cyberware slot (e.g. Raven Gemini 3 and Edgerunner Expanded) are reported in red – a patch that frees the slot is recognized; on install and when switching a mod on, the bell warns when it interferes with an enabled one
- Game patches for Cyberpunk 2077: once a day Anvil asks Steam for the newest game version (can be turned off: Settings → Mod List; Steam only sees the IP address). If your game is older, Anvil asks before getting a mod or framework update that is probably already made for the new patch (“Get all updates” leaves those out at first), and before Steam updates the game on launch while frameworks have no update for it yet. Mods that didn't run at the last start (RED4ext rejects them or their script fails to compile) get an hourglass in the “Version” column – it disappears as soon as the mod runs again
- Framework Reverse-Sync — detects newer framework versions and preserves them
- Separate framework update check: once a day on Nexus, shown in the frameworks section, and before updating a window with installed and new version, game version and changes
- Collapsible separators with custom colors
- Multi-selection drag & drop: select multiple mods and move them all at once
- Filter panel with property and category chips
- Backup & Restore (one ZIP per instance: load order, enabled mods, plugin list, groups and game settings of every profile, frameworks on/off, categories, properties, meta.ini and FOMOD choices — no mod files). Restoring overwrites the game INIs of the profile they currently belong to (usually the active one) — not while the game is running, with Local INIs turned off or when cleaning up the game folder fails
- Update check only when installed from source (git): Help → Check for Updates. Flatpak, AUR and AppImage builds do not check for updates themselves
- Savegame browser (view saves, open in file manager)
- Mod conflict highlighting (click mod → winners green, losers red)
- Mod detail dialog with next/previous navigation and image tab
- NXM link handler (one-click downloads from Nexus Mods)
- Game Running Lock — UI locked while a game is running
- SKSE64 Proton Shim (enables SKSE64 under Linux/Proton for Skyrim SE)
- F4SE Proton Shim (enables F4SE under Linux/Proton — world first!)
- SFSE Proton Shim (enables SFSE under Linux/Proton)
- BG3 unified mod list with auto-deploy to modsettings.lsx
- BG3 framework support (NativeModLoader, BG3WASD)
- Native Ghost Recon Breakpoint Forge deployment with verified backup and restore
- Internationalization (7 languages: EN, DE, ES, FR, IT, PT, RU)
- Log panel for debugging

## Pages

- [Deployment Methods and OverlayFS](Deployment-Methods)
- [Installation](Installation)
- [Storage Management](Storage-Management)
- [Ghost Recon Breakpoint](Ghost-Recon-Breakpoint)
- [Create Game Plugin](Create-Game-Plugin)

---

# Anvil Organizer (Deutsch)

Ein nativer Linux Mod Manager — die Open-Source Alternative zu Mod Organizer 2.

> ✅ **Funktional fertig** — Der allgemeine Funktionsumfang ist abgeschlossen. Weiterentwickelt werden Bugfixes, Game-Plugins und spielbedingt notwendige Zusatz-Apps.

## Unterstützte Spiele (7 Voll + 28 Beta)

### Volle Unterstützung

| Spiel | Engine | Hinweise |
|-------|--------|----------|
| Cyberpunk 2077 | REDengine 4 | CET, RED4ext, REDmod |
| Red Dead Redemption 2 | RAGE | ASI Loader |
| The Witcher 3: Wild Hunt | REDengine 3 | Script Merger Support |
| Baldur's Gate 3 | Divinity Engine | modsettings.lsx, NativeModLoader, BG3WASD |
| Skyrim Special Edition | Creation Engine | SKSE64 Proton Shim, BA2-Packing, plugins.txt |
| Fallout 4 | Creation Engine | F4SE Proton Shim, BA2-Packing, plugins.txt |
| Starfield | Creation Engine 2 | SFSE Proton Shim, Address Library |

### Beta (28 Spiele — Plugin bereit, Feedback willkommen)

| Spiel | Engine |
|-------|--------|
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

## Funktionen

- Native Linux-Anwendung (Python + PySide6/Qt)
- Multi-Game Unterstützung über Plugin-System
- Speicherverwaltung für einzelne Komponenten, Spielinstanzen und das vollständige Anvil-Datenverzeichnis
- Offenes Plugin-System — neue Spiele per UI hinzufügen (Datei → Spiel-Plugin erstellen)
- Plugin-Editor zum Bearbeiten bestehender Spiel-Plugins
- JSON-basierte Framework-Definitionen
- Profil-System mit separaten aktiven Mods pro Profil (besser als MO2!)
- Symlink-Deployment als Standard und optionales OverlayFS
- Nexus Mods API Integration (SSO-Login, API Key, Direkt-Downloads, nxm://-Links)
- Nexus-Info-Tab — Mod-Details per Rechtsklick abrufen, im Detail-Dialog anzeigen
- Konflikterkennung mit visuellen Indikatoren
- Mod-Kategorien mit Primär-/Sekundärzuweisung
- Framework-Erkennung und Direktinstallation (CET, RED4ext, F4SE, SFSE, SKSE64, etc.)
- Framework Reverse-Sync — erkennt neuere Framework-Versionen und überschreibt sie nicht
- Einklappbare Separatoren mit eigenen Farben
- Mehrfachauswahl per Drag & Drop: mehrere Mods gleichzeitig auswählen und verschieben
- Filter-Panel mit Eigenschafts- und Kategorie-Chips
- Sicherung & Wiederherstellung (eine ZIP pro Instanz: Ladereihenfolge, aktive Mods, Plugin-Liste, Gruppen und Spiel-Einstellungen aller Profile, Frameworks an/aus, Kategorien, Eigenschaften, meta.ini und FOMOD-Auswahl — keine Mod-Dateien). Beim Wiederherstellen werden im Spiel die INIs des Profils überschrieben, dem sie gerade gehören (meist das aktive) — nicht bei laufendem Spiel, ausgeschalteten „Lokalen INIs“ oder wenn das Aufräumen des Spielordners scheitert
- Update-Prüfung nur bei einer Installation aus dem Quellcode (git): Hilfe → Nach Updates suchen. Flatpak, AUR und AppImage prüfen nicht selbst auf Updates
- Spielstände-Tab (Saves anzeigen, im Dateimanager öffnen)
- Mod-Konflikt-Hervorhebung (Klick auf Mod → Gewinner grün, Verlierer rot)
- Mod-Detail-Dialog mit Weiter/Zurück-Navigation und Bilder-Tab
- NXM-Link-Handler (Ein-Klick-Downloads von Nexus Mods)
- Game Running Lock — UI wird gesperrt während ein Spiel läuft
- SKSE64 Proton Shim (ermöglicht SKSE64 unter Linux/Proton für Skyrim SE)
- F4SE Proton Shim (ermöglicht F4SE unter Linux/Proton — Weltneuheit!)
- SFSE Proton Shim (ermöglicht SFSE unter Linux/Proton)
- BG3 einheitliche Mod-Liste mit Auto-Deploy nach modsettings.lsx
- BG3 Framework-Unterstützung (NativeModLoader, BG3WASD)
- Natives Ghost-Recon-Breakpoint-Forge-Deployment mit verifiziertem Backup und Restore
- Mehrsprachig (7 Sprachen: EN, DE, ES, FR, IT, PT, RU)
- Log-Panel für Debugging

## Seiten

- [Bereitstellungsmethoden und OverlayFS](Deployment-Methods-‐-deutsch)
- [Installation](Installation-‐-deutsch)
- [Speicherverwaltung](Storage-Management-‐-deutsch)
- [Ghost Recon Breakpoint](Ghost-Recon-Breakpoint-‐-deutsch)
- [Game-Plugin erstellen](Create-Game-Plugin-‐-deutsch)
