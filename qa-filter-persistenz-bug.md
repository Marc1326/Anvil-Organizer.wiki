# QA Report: Filter-Persistenz Bug

**Datum:** 2026-02-19
**Severity:** MEDIUM
**Status:** Mehrere Probleme gefunden

## Zusammenfassung der 4 SubAgenten

| SubAgent | Ergebnis |
|----------|----------|
| QA1 | .filter_state.json existiert, aber **LEER** (`active_categories: []`) |
| QA2 | `_save_filter_state()` wird korrekt aufgerufen (Zeile 709, 2589) |
| QA3 | `restore_state()` existiert und ist korrekt implementiert |
| QA4 | `filter_changed.emit()` wird korrekt aufgerufen |

## Root Cause Analyse

### Problem 1: set_categories() löscht Filter-Auswahl

**Datei:** `anvil/widgets/filter_panel.py:211-231`

```python
def set_categories(self, categories: list[dict]) -> None:
    # LÖSCHT alle bestehenden Chips (Zeilen 213-220)
    for chip in self._cat_chips:
        self._cat_flow.removeWidget(chip)
        chip.deleteLater()
    self._cat_chips.clear()

    # ERSTELLT neue Chips - alle UNCHECKED (Zeilen 222-231)
    for cat in categories:
        chip = FilterChip(display_name, chip_id=cat["id"])
        ...
```

### Problem 2: Kategorie-Operationen rufen _load_filter_state() NICHT auf

**Betroffene Stellen in mainwindow.py:**

| Zeile | Operation | set_categories() | _load_filter_state() |
|-------|-----------|------------------|----------------------|
| 478 | Kategorie hinzufügen | JA | **NEIN** |
| 486 | Kategorie umbenennen | JA | **NEIN** |
| 502 | Kategorie löschen | JA | **NEIN** |

**Effekt:** Nach jeder Kategorie-Operation (add/rename/delete) werden ALLE Kategorie-Filter zurückgesetzt!

### Problem 3: Leere .filter_state.json

Die Datei zeigt:
```json
{
  "search_text": "",
  "active_properties": [],
  "active_categories": []
}
```

**Mögliche Ursachen:**
1. User hatte keine Filter aktiv als gespeichert wurde
2. Filter wurden durch set_categories() zurückgesetzt BEVOR gespeichert wurde
3. App wurde nicht normal geschlossen (Crash/Kill statt closeEvent)

## Fix-Vorschlag

### Fix 1: Kategorie-Operationen - Filter-State bewahren

Bei add/rename/delete Kategorie: Filter-State VOR set_categories() sichern und DANACH wiederherstellen.

**Zeilen 478, 486, 502 ändern:**

```python
# VORHER:
self._filter_panel.set_categories(self._category_manager.all_categories())

# NACHHER:
state = self._filter_panel.get_state()  # State sichern
self._filter_panel.set_categories(self._category_manager.all_categories())
self._filter_panel.restore_state(
    state["search_text"],
    set(state["active_properties"]),
    set(state["active_categories"]),
)
```

### Fix 2: get_state() Methode hinzufügen (falls nicht vorhanden)

Prüfen ob `filter_panel.get_state()` existiert - wenn nicht, hinzufügen.

## Aufwand

- **Fix 1:** 3 Stellen ändern, je ~4 Zeilen
- **Risiko:** Niedrig
- **Test:** Kategorie hinzufügen/umbenennen, prüfen ob Filter erhalten bleiben
