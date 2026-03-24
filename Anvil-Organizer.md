# Anvil Organizer

A native Linux mod manager — the open-source alternative to Mod Organizer 2.

> ⚠️ **Early Development** — Anvil Organizer is under active development. Expect bugs and breaking changes.

## Supported Games

| Game | Engine | Status |
|------|--------|--------|
| Cyberpunk 2077 | REDengine 4 | ✅ Full Support |
| Baldur's Gate 3 | Divinity Engine | ✅ Full Support |
| The Witcher 3 | REDengine 3 | ✅ Full Support |
| Red Dead Redemption 2 | RAGE | ✅ Full Support |
| Skyrim Special Edition | Creation Engine | 🔧 In Development (load-order system pending) |
| Fallout 4 | Creation Engine | ✅ Full Support (F4SE Proton Shim, BA2 packing) |
| Starfield | Creation Engine 2 | ✅ Full Support (SFSE Proton Shim, Address Library) |
| Fallout: New Vegas | Gamebryo | ⚠️ Plugin Ready (untested) |
| Fallout 3 | Gamebryo | ⚠️ Plugin Ready (untested) |
| Morrowind | Gamebryo | ⚠️ Plugin Ready (untested) |
| Oblivion Remastered | Unreal Engine 5 | ⚠️ Plugin Ready (untested) |
| Elden Ring | FromSoftware Engine | ⚠️ Plugin Ready (untested) |
| Mount & Blade II: Bannerlord | TaleWorlds Engine | ⚠️ Plugin Ready (untested) |
| Stardew Valley | Custom (SMAPI) | ⚠️ Plugin Ready (untested) |

## Features

- Native Linux application (Python + PySide6/Qt)
- Multi-game support via plugin system
- Profile system with per-profile active mods (better than MO2!)
- Symlink-based deployment (no virtual filesystem)
- Nexus Mods API integration (SSO-Login, API Key, direct downloads, nxm:// link handling)
- Nexus Info Tab — fetch mod details with one click, view in mod detail dialog
- Conflict detection with visual indicators
- Mod categories with primary/secondary support
- Framework auto-detection and direct install (CET, RED4ext, F4SE, SFSE, etc.)
- Framework Reverse-Sync — detects newer framework versions and preserves them
- Collapsible separators with custom colors
- Multi-selection drag & drop: select multiple mods and move them all at once
- Filter panel with property and category chips
- Backup & Restore (ZIP with meta.ini preservation)
- Automatic update check (GitHub releases)
- Savegame browser (view saves, open in file manager)
- Mod conflict highlighting (click mod → winners green, losers red)
- Mod detail dialog with next/previous navigation and image tab
- NXM link handler (one-click downloads from Nexus Mods)
- Game Running Lock — UI locked while a game is running
- F4SE Proton Shim (enables F4SE under Linux/Proton — world first!)
- SFSE Proton Shim (enables SFSE under Linux/Proton)
- BG3 unified mod list with auto-deploy to modsettings.lsx
- BG3 framework support (NativeModLoader, BG3WASD)
- Internationalization (7 languages: EN, DE, ES, FR, IT, PT, RU)
- Log panel for debugging

## Pages

- [Installation](Installation)
- [Getting Started](Getting-Started)
- [FAQ](FAQ)

---

# Anvil Organizer (Deutsch)

Ein nativer Linux Mod Manager — die Open-Source Alternative zu Mod Organizer 2.

> ⚠️ **Frühe Entwicklung** — Anvil Organizer wird aktiv entwickelt. Fehler und Änderungen sind zu erwarten.

## Unterstützte Spiele

| Spiel | Engine | Status |
|-------|--------|--------|
| Cyberpunk 2077 | REDengine 4 | ✅ Voll unterstützt |
| Baldur's Gate 3 | Divinity Engine | ✅ Voll unterstützt |
| The Witcher 3 | REDengine 3 | ✅ Voll unterstützt |
| Red Dead Redemption 2 | RAGE | ✅ Voll unterstützt |
| Skyrim Special Edition | Creation Engine | 🔧 In Entwicklung (Load-Order-System fehlt) |
| Fallout 4 | Creation Engine | ✅ Voll unterstützt (F4SE Proton Shim, BA2-Packing) |
| Starfield | Creation Engine 2 | ✅ Voll unterstützt (SFSE Proton Shim, Address Library) |
| Fallout: New Vegas | Gamebryo | ⚠️ Plugin bereit (nicht getestet) |
| Fallout 3 | Gamebryo | ⚠️ Plugin bereit (nicht getestet) |
| Morrowind | Gamebryo | ⚠️ Plugin bereit (nicht getestet) |
| Oblivion Remastered | Unreal Engine 5 | ⚠️ Plugin bereit (nicht getestet) |
| Elden Ring | FromSoftware Engine | ⚠️ Plugin bereit (nicht getestet) |
| Mount & Blade II: Bannerlord | TaleWorlds Engine | ⚠️ Plugin bereit (nicht getestet) |
| Stardew Valley | Custom (SMAPI) | ⚠️ Plugin bereit (nicht getestet) |

## Funktionen

- Native Linux-Anwendung (Python + PySide6/Qt)
- Multi-Game Unterstützung über Plugin-System
- Profil-System mit separaten aktiven Mods pro Profil (besser als MO2!)
- Symlink-basiertes Deployment (kein virtuelles Dateisystem)
- Nexus Mods API Integration (SSO-Login, API Key, Direkt-Downloads, nxm://-Links)
- Nexus-Info-Tab — Mod-Details per Rechtsklick abrufen, im Detail-Dialog anzeigen
- Konflikterkennung mit visuellen Indikatoren
- Mod-Kategorien mit Primär-/Sekundärzuweisung
- Framework-Erkennung und Direktinstallation (CET, RED4ext, F4SE, SFSE, etc.)
- Framework Reverse-Sync — erkennt neuere Framework-Versionen und überschreibt sie nicht
- Einklappbare Separatoren mit eigenen Farben
- Mehrfachauswahl per Drag & Drop: mehrere Mods gleichzeitig auswählen und verschieben
- Filter-Panel mit Eigenschafts- und Kategorie-Chips
- Sicherung & Wiederherstellung (ZIP mit meta.ini)
- Automatische Update-Prüfung (GitHub Releases)
- Spielstände-Tab (Saves anzeigen, im Dateimanager öffnen)
- Mod-Konflikt-Hervorhebung (Klick auf Mod → Gewinner grün, Verlierer rot)
- Mod-Detail-Dialog mit Weiter/Zurück-Navigation und Bilder-Tab
- NXM-Link-Handler (Ein-Klick-Downloads von Nexus Mods)
- Game Running Lock — UI wird gesperrt während ein Spiel läuft
- F4SE Proton Shim (ermöglicht F4SE unter Linux/Proton — Weltneuheit!)
- SFSE Proton Shim (ermöglicht SFSE unter Linux/Proton)
- BG3 einheitliche Mod-Liste mit Auto-Deploy nach modsettings.lsx
- BG3 Framework-Unterstützung (NativeModLoader, BG3WASD)
- Mehrsprachig (7 Sprachen: EN, DE, ES, FR, IT, PT, RU)
- Log-Panel für Debugging

## Seiten

- [Installation](Installation-‐-deutsch)
- [Erste Schritte](Getting-Started)
- [FAQ](FAQ)
