# QA Report: Container-Trick Sicherheit

**Datum:** 2026-02-19
**Status:** Analyse abgeschlossen

## Zusammenfassung

| Input-Typ | Container | Bei Container-Zerstörung | Status |
|-----------|-----------|-------------------------|--------|
| `_cat_add_edit` (Neue Kategorie) | `_inner_layout` | Überlebt | **SICHER** |
| `_rename_edit` (Umbenennen) | Child des Chips | Wird mit zerstört | **UNSICHER** |

## Details

### _cat_add_edit (Neue Kategorie) - SICHER

Das QLineEdit für neue Kategorien ist im `_inner_layout`, NICHT im `_cat_container`:

```
_inner_layout:
  ├── lbl_props
  ├── prop_container
  ├── lbl_cats
  ├── _cat_add_edit    <-- HIER (überlebt Container-Zerstörung)
  └── _cat_container   <-- Wird zerstört und neu erstellt
```

**Kein Problem:** Das Add-Edit-Feld überlebt.

### _rename_edit (Umbenennen) - UNSICHER

Das Rename-QLineEdit ist ein **Child des Chips**:

```python
# filter_panel.py:380
edit = QLineEdit(chip)  # Parent = chip!
```

Wenn `chip.deleteLater()` aufgerufen wird, wird auch das Child (`_rename_edit`) zerstört.

**Problem:** `self._rename_edit` zeigt dann auf ein gelöschtes Widget → Crash!

## Lösung: Guard vor set_categories()

### Fundus-Pattern

Fundus 1.0 verwendet einen globalen State-Flag:

```javascript
function renderSidebar() {
    if (isInlineEditActive) {
        return;  // Frühzeitiger Abbruch
    }
    container.innerHTML = "";  // Sicher, weil kein Input aktiv
}
```

### Anvil-Implementierung

```python
def set_categories(self, categories: list[dict]) -> None:
    # SICHERHEITSCHECK: Aktive Inline-Inputs abbrechen
    if self._rename_edit is not None:
        self._rename_edit.deleteLater()
        self._rename_edit = None
        self._rename_chip = None
        self._rename_confirmed = False

    # Add-Edit ausblenden (ist nicht im Container, also sicher)
    if self._cat_add_edit.isVisible():
        self._cat_add_edit.setVisible(False)

    # Jetzt sicher: Container zerstören und neu erstellen
    old_container = self._cat_container
    # ... Rest des Container-Tricks ...
```

## Wann wird set_categories() aufgerufen?

| Zeile | Trigger | Während Input möglich? |
|-------|---------|------------------------|
| 478 | Nach Kategorie erstellen | Nein (Signal kommt NACH Input) |
| 486 | Nach Kategorie umbenennen | Nein (Signal kommt NACH Input) |
| 502 | Nach Kategorie löschen | Nein |
| 792 | Instanz-Wechsel | **JA** (User könnte während Input wechseln) |

**Einziges Risiko:** Instanz-Wechsel während Rename aktiv.

## Empfehlung

**Option B: Input abbrechen und dann Container zerstören**

1. Vor Container-Zerstörung prüfen ob `_rename_edit` aktiv ist
2. Wenn ja: `_rename_edit.deleteLater()` und Variablen zurücksetzen
3. Dann Container sicher zerstören

Dies ist sauber und entspricht dem Fundus-Pattern.
