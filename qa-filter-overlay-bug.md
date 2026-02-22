# QA Report: Filter-Overlay Bug

**Datum:** 2026-02-19
**Severity:** HIGH
**Status:** ROOT CAUSE GEFUNDEN

## Screenshot-Analyse

Die erste Reihe der Kategorien-Chips ist UNLESBAR/UNSCHARF. Es sieht aus als ob Chips übereinander liegen.

## Root Cause

**Datei:** `anvil/widgets/flow_layout.py:48-51`

```python
def takeAt(self, index):
    if 0 <= index < len(self._items):
        return self._items.pop(index)  # ← Entfernt aus Liste
    return None
    # ← KEIN invalidate()!
    # ← KEIN update()!
    # ← KEIN _do_layout()!
```

**Vergleich mit insertWidget() (Zeile 26-38):**
```python
def insertWidget(self, index: int, widget) -> None:
    # ...
    self.invalidate()  # ← Layout als dirty markieren
    self._do_layout(current_geo, test_only=False)  # ← Neu berechnen
```

## Was passiert

1. `set_categories()` ruft `removeWidget(chip)` auf
2. Qt ruft intern `takeAt()` auf
3. `takeAt()` entfernt Item aus `self._items`, aber **Layout wird NICHT invalidiert**
4. Die alten Chip-Widgets existieren noch (deleteLater löscht erst im nächsten Event-Loop)
5. Die alten Chips bleiben visuell an ihrer Position
6. Neue Chips werden via `addWidget()` hinzugefügt
7. Neue Chips werden ÜBER die alten Chips gezeichnet
8. **Resultat: Overlay/Überlagerung der Chips**

## Fix

**Option A: takeAt() erweitern**

```python
def takeAt(self, index):
    if 0 <= index < len(self._items):
        item = self._items.pop(index)
        self.invalidate()  # ← HINZUFÜGEN
        return item
    return None
```

**Option B: Eigene removeWidget() Methode**

```python
def removeWidget(self, widget) -> None:
    """Remove a widget from the layout."""
    for i, item in enumerate(self._items):
        if item.widget() is widget:
            self._items.pop(i)
            break
    self.invalidate()
    # Sofort Layout neu berechnen
    current_geo = QRect(self.geometry())
    if current_geo.isValid():
        self._do_layout(current_geo, test_only=False)
```

## Empfehlung

**Option A** ist minimal-invasiv und behebt das Problem an der Wurzel.

## Aufwand

- 1 Zeile hinzufügen
- Risiko: Sehr niedrig
