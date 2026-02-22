# QA Report: Plugin-Kategorien Analyse

**Datum:** 2026-02-20
**Status:** ARCHITEKTUR-BUG GEFUNDEN

---

## Executive Summary

**Hauptproblem:** Die game-spezifische Kategorien-Funktion ist **TOTER CODE**.
- Cyberpunk definiert eigene Kategorien (`get_default_categories()`)
- Diese Methode wird **NIRGENDS aufgerufen**
- Alle Games bekommen dieselben globalen Default-Kategorien

---

## QA1: BG3-Plugin

### Frage: Warum hat BG3 anfangs KEINE Kategorien?

**Antwort:** BG3 HAT Kategorien - es nutzt die globalen Defaults.

### Findings

| Severity | Problem |
|----------|---------|
| **HIGH** | `get_default_categories()` wird NIRGENDS aufgerufen |
| **HIGH** | BG3 überspringt das Kategorie-Laden komplett (siehe QA3) |
| **MEDIUM** | BG3-Plugin definiert keine eigenen Default-Kategorien |

### Relevante Code-Stellen

| Datei | Zeilen | Inhalt |
|-------|--------|--------|
| `anvil/plugins/base_game.py` | 285-291 | `get_default_categories()` return None |
| `anvil/plugins/games/game_baldursgate3.py` | - | KEINE get_default_categories() |
| `anvil/core/categories.py` | 108-110 | Nutzt `_DEFAULT_CATEGORIES` ohne Plugin-Abfrage |

---

## QA2: Cyberpunk-Plugin

### Frage: Warum erscheinen Cyberpunk-Kategorien in ALLEN Games?

**Antwort:** Sie erscheinen NICHT - die Cyberpunk-Kategorien sind **TOTER CODE**.

### Cyberpunk definiert eigene Kategorien (UNGENUTZT)

`anvil/plugins/games/game_cyberpunk2077.py:230-250`:

```python
def get_default_categories(self) -> list[dict] | None:
    return [
        {"id": 1, "name": "Gameplay"},
        {"id": 2, "name": "Waffen"},
        {"id": 3, "name": "Kleidung & Ruestung"},
        {"id": 4, "name": "Fahrzeuge"},
        {"id": 5, "name": "Cyberware"},
        # ... etc
    ]
```

**Problem:** Diese Methode wird nie aufgerufen!

### Warum alle Games dieselben Kategorien haben

1. `CategoryManager.load()` lädt `categories.json`
2. Wenn keine Datei existiert → kopiert `_DEFAULT_CATEGORIES` (global)
3. **Kein Mechanismus** um das Game-Plugin zu fragen

---

## QA3: mainwindow.py Kategorie-Laden

### Frage: Wird pro Plugin geladen oder global?

**Antwort:** PRO INSTANZ geladen aus `~/.anvil-organizer/instances/<Name>/categories.json`

### Lade-Flow beim Game-Wechsel

```
switch_instance(instance_name)           [Zeile 700]
    └── _apply_instance(instance_name)   [Zeile 711]
            └── instance_path = instances_path() / instance_name  [Zeile 763]
            └── self._category_manager.load(instance_path)        [Zeile 787]
            └── self._filter_panel.set_categories(all_categories()) [Zeile 792]
```

### KRITISCHER BUG: BG3 überspringt Kategorien!

`anvil/mainwindow.py:773-777`:

```python
if short_name == "baldursgate3":
    self._apply_bg3_instance(instance_name, data, plugin, game_path)
    self._status_bar.update_instance(game_name, short_name, store)
    self._restore_ui_state()
    return  # <-- HIER: Kategorie-Code wird ÜBERSPRUNGEN!
```

**Die Zeilen 786-792 (Kategorie-Laden) werden bei BG3 NIE erreicht!**

---

## QA4: categories.json Speicherort

### Frage: Pro Instanz oder global?

**Antwort:** PRO INSTANZ (korrekt implementiert)

### Gefundene Dateien

| Instanz | Pfad | Kategorien |
|---------|------|------------|
| Cyberpunk 2077 | `~/.anvil-organizer/instances/Cyberpunk 2077/categories.json` | 18 (+1 TestKategorie) |
| The Witcher 3 | `~/.anvil-organizer/instances/The Witcher 3: Wild Hunt/categories.json` | 17 (Standard) |
| Fallout 4 | `~/.anvil-organizer/instances/Fallout 4/categories.json` | 18 (+1 test) |
| Red Dead Redemption 2 | `~/.anvil-organizer/instances/Red Dead Redemption 2/categories.json` | 18 (modifiziert) |

**Keine globale categories.json** - jede Instanz hat ihre eigene.

### Default-Kategorien (17 Stück)

Definiert in `anvil/core/categories.py:18-36`:

| ID | Name |
|----|------|
| 1 | Animations |
| 2 | Armor & Clothing |
| 3 | Audio |
| 4 | Bug Fixes |
| 5 | Gameplay |
| 6 | Graphics |
| 7 | Hair & Face |
| 8 | Items |
| 9 | Miscellaneous |
| 10 | Models & Textures |
| 11 | NPC |
| 12 | Overhauls |
| 13 | Patches |
| 14 | Player Homes |
| 15 | UI |
| 16 | Utilities |
| 17 | Weapons |

---

## Architektur-Diagramm

```
┌─────────────────────────────────────────────────────────────────┐
│                        AKTUELLER ZUSTAND                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Game-Plugin                    CategoryManager                 │
│  ┌─────────────────┐           ┌─────────────────┐             │
│  │ get_default_    │           │ load()          │             │
│  │ categories()    │──────X────│                 │             │
│  │ (WIRD NICHT     │  NICHT    │ Nutzt nur       │             │
│  │  AUFGERUFEN)    │  VERBUNDEN│ _DEFAULT_CATS   │             │
│  └─────────────────┘           └─────────────────┘             │
│                                        │                        │
│                                        ▼                        │
│                         ~/.anvil-organizer/instances/           │
│                              <Instanz>/categories.json          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                        SOLLZUSTAND                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Game-Plugin                    CategoryManager                 │
│  ┌─────────────────┐           ┌─────────────────┐             │
│  │ get_default_    │           │ load(plugin)    │             │
│  │ categories()    │◄──────────│                 │             │
│  │                 │  ABFRAGEN │ Falls Plugin    │             │
│  │                 │           │ Kategorien hat  │             │
│  └─────────────────┘           │ → Diese nutzen  │             │
│                                └─────────────────┘             │
│                                        │                        │
│                                        ▼                        │
│                         ~/.anvil-organizer/instances/           │
│                              <Instanz>/categories.json          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Fixes erforderlich

### Fix 1: CategoryManager.load() erweitern

**Datei:** `anvil/core/categories.py`

```python
# AKTUELL (Zeile 92-97):
def load(self, instance_path: Path) -> None:

# SOLLTE SEIN:
def load(self, instance_path: Path, plugin: BaseGame | None = None) -> None:
    # ... bestehender Code ...

    # Wenn keine categories.json existiert:
    if plugin and hasattr(plugin, 'get_default_categories'):
        plugin_cats = plugin.get_default_categories()
        if plugin_cats:
            self._categories = plugin_cats
            self.save()
            return

    # Fallback auf globale Defaults
    self._categories = [dict(c) for c in _DEFAULT_CATEGORIES]
```

### Fix 2: mainwindow.py - Plugin übergeben

**Datei:** `anvil/mainwindow.py:787`

```python
# AKTUELL:
self._category_manager.load(instance_path)

# SOLLTE SEIN:
self._category_manager.load(instance_path, plugin)
```

### Fix 3: BG3 Kategorie-Laden reparieren

**Datei:** `anvil/mainwindow.py:773-777`

```python
# AKTUELL:
if short_name == "baldursgate3":
    self._apply_bg3_instance(...)
    return  # <-- Überspringt Kategorien!

# SOLLTE SEIN:
if short_name == "baldursgate3":
    self._apply_bg3_instance(...)
    # KEIN return - Kategorien müssen auch für BG3 geladen werden

# Danach normal weitermachen mit Zeile 786-792
```

---

## MO2-Vergleich

| Aspekt | Anvil | MO2 |
|--------|-------|-----|
| Speicherort | Pro Instanz | Pro Instanz |
| Dateiname | categories.json | categories.dat |
| Format | JSON | XML |
| Hierarchie | Flach | Hierarchisch (Parent-IDs) |
| Nexus-ID | Nein | Ja |
| Game-spezifisch | Vorbereitet aber kaputt | Funktioniert |

---

## Zusammenfassung

| Komponente | Status |
|------------|--------|
| categories.json pro Instanz | OK |
| Default-Kategorien | OK |
| Game-spezifische Kategorien | KAPUTT (toter Code) |
| BG3 Kategorie-Laden | KAPUTT (wird übersprungen) |
| Cyberpunk eigene Kategorien | UNGENUTZT |

**Priorität:** MEDIUM - Funktioniert mit globalen Defaults, aber game-spezifische Kategorien sind unmöglich.
