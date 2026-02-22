# QA-Prüfung: Plugin-Situation

**Datum:** 2026-02-21
**Status:** ANALYSE ABGESCHLOSSEN
**Keine Code-Änderungen durchgeführt**

---

## 1. Plugin-Verzeichnisstruktur

```
anvil/plugins/
├── __init__.py          (leer)
├── base_game.py         (Basis-Klasse für alle Plugins)
├── framework_mod.py     (Framework-Mod Unterstützung)
├── plugin_loader.py     (Dynamischer Plugin-Loader)
└── games/               (Alle Spiel-Plugins)
    ├── __init__.py
    ├── bg3_mod_handler.py
    ├── game_baldursgate3.py
    ├── game_bannerlord.py
    ├── game_cyberpunk2077.py
    ├── game_eldenring.py
    ├── game_fallout3.py
    ├── game_fallout4.py
    ├── game_falloutnv.py
    ├── game_morrowind.py
    ├── game_oblivion_remastered.py
    ├── game_rdr2.py
    ├── game_skyrimse.py
    ├── game_stardewvalley.py
    ├── game_starfield.py
    └── game_witcher3.py
```

**Anzahl Game-Plugins:** 14 (+ bg3_mod_handler als Hilfsmodul)

---

## 2. Plugin-Registrierung/Aktivierung

### Mechanismus
Der `PluginLoader` (`plugin_loader.py`) verwendet **dynamisches Laden**:

1. Scannt `anvil/plugins/games/*.py`
2. Scannt `~/.anvil-organizer/plugins/games/*.py` (User-Plugins)
3. Importiert jede `.py`-Datei via `importlib`
4. Findet alle `BaseGame`-Subklassen automatisch
5. Instanziiert jede gefundene Klasse
6. Ruft `detectGame()` auf um zu prüfen ob das Spiel installiert ist

### Verwendung in mainwindow.py
```python
# Zeile 41: Import
from anvil.plugins.plugin_loader import PluginLoader

# Zeile 96: Instanziierung
self.plugin_loader = PluginLoader()
```

**WICHTIG:** Es gibt KEIN manuelles Registrieren von Plugins. Alle Plugins im `games/`-Ordner werden automatisch geladen.

---

## 3. Plugin-Status (alle vorhanden)

| Spiel | Plugin-Datei | Status |
|-------|--------------|--------|
| Baldur's Gate 3 | `game_baldursgate3.py` | ✅ VORHANDEN |
| Bannerlord | `game_bannerlord.py` | ✅ VORHANDEN |
| Cyberpunk 2077 | `game_cyberpunk2077.py` | ✅ VORHANDEN |
| Elden Ring | `game_eldenring.py` | ✅ VORHANDEN |
| Fallout 3 | `game_fallout3.py` | ✅ VORHANDEN |
| Fallout 4 | `game_fallout4.py` | ✅ VORHANDEN |
| Fallout New Vegas | `game_falloutnv.py` | ✅ VORHANDEN |
| Morrowind | `game_morrowind.py` | ✅ VORHANDEN |
| Oblivion Remastered | `game_oblivion_remastered.py` | ✅ VORHANDEN |
| Red Dead Redemption 2 | `game_rdr2.py` | ✅ VORHANDEN |
| Skyrim SE | `game_skyrimse.py` | ✅ VORHANDEN |
| Stardew Valley | `game_stardewvalley.py` | ✅ VORHANDEN |
| Starfield | `game_starfield.py` | ✅ VORHANDEN |
| Witcher 3 | `game_witcher3.py` | ✅ VORHANDEN |

**ALLE angefragten Games haben Plugins.**

---

## 4. Referenz: Cyberpunk 2077 Plugin (Aktiv)

```python
class Cyberpunk2077Game(BaseGame):
    """Cyberpunk 2077 support plugin."""

    # Plugin-Metadaten
    Name = "Cyberpunk 2077 Support Plugin"
    Author = "Anvil Organizer Team"
    Version = "1.0.0"

    # Spiel-Attribute
    GameName = "Cyberpunk 2077"
    GameShortName = "cyberpunk2077"
    GameBinary = "bin/x64/Cyberpunk2077.exe"
    GameDataPath = ""  # Mods go into the game root directory

    # Store-IDs für Auto-Erkennung
    GameSteamId = 1091500
    GameGogId = 1423049311
    GameEpicId = "77f2b98e2cef40c8a7437518bf420e47"
```

---

## 5. Wie Plugins "aktiv" werden

Ein Plugin erscheint in der UI wenn:

1. **Plugin existiert** in `anvil/plugins/games/` oder `~/.anvil-organizer/plugins/games/`
2. **Plugin erbt von BaseGame** und ist korrekt strukturiert
3. **detectGame()** findet das Spiel installiert (via Steam/GOG/Epic Store-IDs)

### Store-Erkennung via StoreManager
```python
# plugin_loader.py Zeile 119-121
steam_str = {str(k): v for k, v in self._store_manager.steam_games.items()}
gog_str = {str(k): v for k, v in self._store_manager.gog_games.items()}
epic_str = self._store_manager.epic_games

for plugin in self._plugins:
    plugin.detectGame(steam_str, gog_str, epic_str)
```

**Ein Spiel wird nur angezeigt wenn:**
- Das Plugin geladen wurde UND
- `detectGame()` das Spiel als installiert erkannt hat (`isInstalled() == True`)

---

## 6. User-Plugin-System

User können eigene Plugins erstellen in:
```
~/.anvil-organizer/plugins/games/
```

Das Verzeichnis wird automatisch angelegt mit einer README.md Anleitung.

---

## Fazit

- **Alle 14 Game-Plugins existieren** und werden dynamisch geladen
- **Keine manuelle Registrierung** notwendig
- **Automatische Store-Erkennung** bestimmt welche Spiele als "installiert" gelten
- **User-Plugin-Support** ist implementiert
- Das System ist sauber und erweiterbar
