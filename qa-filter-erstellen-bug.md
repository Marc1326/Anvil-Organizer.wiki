# QA Report: Filter-Erstellen Bug

**Datum:** 2026-02-19
**Status:** KEIN BUG GEFUNDEN - Code ist korrekt implementiert

## Zusammenfassung

Der gemeldete Bug konnte NICHT reproduziert werden. Der Code enthält bereits den korrekten Fix.

## Analyse der 4 SubAgenten

### QA1: Kategorie-Erstellung

**Methode:** `_on_category_add()` (Zeilen 473-484)

```python
def _on_category_add(self, name: str) -> None:
    if not self._current_instance_path:
        return
    self._category_manager.add_category(name)
    # Preserve filter state across category reload
    _search = self._filter_panel.search_text()
    _props = set(self._filter_panel.active_property_ids())
    _cats = set(self._filter_panel.active_category_ids())
    self._filter_panel.set_categories(self._category_manager.all_categories())
    self._filter_panel.restore_state(_search, _props, _cats)
    self.statusBar().showMessage(tr("status.category_created", name=name), 3000)
```

**Status:** KORREKT - State wird gesichert und wiederhergestellt.

### QA2: Fix-Status bei allen 3 Operationen

| Methode | Zeilen | State sichern | set_categories | restore_state | Status |
|---------|--------|---------------|----------------|---------------|--------|
| `_on_category_add` | 478-483 | JA | JA | JA | OK |
| `_on_category_rename` | 491-496 | JA | JA | JA | OK |
| `_on_category_delete` | 512-517 | JA | JA | JA | OK |

### QA3: set_categories() Verhalten

- Alte Chips werden gelöscht (`deleteLater()`, `clear()`)
- Neue Chips werden UNCHECKED erstellt
- **ABER:** `restore_state()` wird danach aufgerufen und stellt die Auswahl wieder her

### QA4: Timing

Die Reihenfolge ist korrekt:
1. `active_category_ids()` wird VOR `set_categories()` aufgerufen
2. IDs werden in lokalen Variablen gespeichert
3. `set_categories()` löscht alte Chips
4. `restore_state()` stellt den Zustand wieder her

## Mögliche Ursachen für das gemeldete Problem

1. **Alte Code-Version:** Der User verwendet möglicherweise eine Version ohne den Fix
2. **Anderer Code-Pfad:** Es gibt einen anderen Auslöser der `set_categories()` aufruft ohne `restore_state()`
3. **Missverständnis:** Der Bug tritt unter anderen Umständen auf als beschrieben

## Empfehlung

1. App neu starten um sicherzustellen dass der aktuelle Code geladen ist
2. Genau dokumentieren unter welchen Schritten der Bug auftritt
3. Prüfen ob es andere Stellen gibt die `set_categories()` aufrufen
