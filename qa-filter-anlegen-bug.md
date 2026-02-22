# QA Report: Filter/Kategorien anlegen funktioniert nicht

**Datum:** 2026-02-19
**Severity:** HIGH
**Status:** ANALYSE ABGESCHLOSSEN

---

## Symptom

Textfeld für neue Kategorie erscheint, User kann tippen, aber es wird nicht übernommen.

---

## QA1: Code-Pfad Analyse

Der komplette Ablauf ist implementiert:

```
Rechtsklick -> _on_cat_area_context_menu() [Z.280]
    -> QMenu "Hinzufügen" [Z.310, 321, 338]
    -> _add_category() [Z.341]
    -> _start_inline_add() [Z.349]
    -> QLineEdit sichtbar + Focus [Z.351-353]

Enter drücken
    -> returnPressed Signal [Z.154]
    -> _confirm_add() [Z.355]
    -> category_add_requested.emit(name) [Z.360]
    -> MainWindow._on_category_add() [mainwindow.py:473]
    -> CategoryManager.add_category()
```

**Ergebnis:** Code-Pfad ist VOLLSTÄNDIG.

---

## QA2: Git Diff Analyse

```
Commits nach 6186126: 1 (b2e65df)
```

Der Container-Replacement Commit hat NUR `set_categories()` geändert:
- Alt: Chips einzeln aus FlowLayout entfernen
- Neu: Gesamten Container ersetzen

**Ergebnis:** Kein Code für Kategorien-Anlegen wurde gelöscht.

---

## QA3: Inline-Eingabe Analyse

| Komponente | Vorhanden? | Zeile |
|------------|------------|-------|
| `_cat_add_edit` QLineEdit | JA | 149-156 |
| `_start_inline_add()` | JA | 349-353 |
| `_confirm_add()` | JA | 355-360 |
| `category_add_requested` Signal | JA | 70 |
| Signal-Verbindung in MainWindow | JA | 155 |

**Ergebnis:** Alle Komponenten sind vorhanden.

---

## QA4: Original-Vergleich

Das `_cat_add_edit` Eingabefeld wird im `__init__` erstellt (Z.149-156) und ist in BEIDEN Versionen identisch.

**ABER:** Der Container-Replacement könnte indirekt Probleme verursachen:
- Z-Order Problem (neuer Container verdeckt Eingabefeld?)
- Layout-Index verschoben?

---

## ROOT CAUSE HYPOTHESE

Das `_cat_add_edit` QLineEdit wird im `__init__` zum `_inner_layout` hinzugefügt (Index 3).

In `set_categories()` wird der `_cat_container` entfernt und ein NEUER an `old_index` eingefügt:

```python
old_index = self._inner_layout.indexOf(old_container)  # z.B. 4
old_container.setParent(None)
# ...
self._inner_layout.insertWidget(old_index, self._cat_container, 1)
```

**Problem:** Wenn `_cat_add_edit` zwischen dem Label und dem Container liegt, könnte das `insertWidget` an der falschen Position einfügen oder das Layout durcheinanderbringen.

---

## Mögliche Ursachen

1. **Kontextmenü erscheint nicht** - Event wird abgefangen
2. **QLineEdit bekommt keinen Focus** - Widget-Hierarchie kaputt
3. **returnPressed wird nicht ausgelöst** - Event-Filter Problem
4. **Z-Order Problem** - neuer Container verdeckt Eingabefeld

---

## Empfohlene Debug-Schritte

1. Print-Statement in `_start_inline_add()` - wird es aufgerufen?
2. Print-Statement in `_confirm_add()` - kommt Enter an?
3. Layout-Reihenfolge prüfen nach `set_categories()`

---

## Empfohlener Fix

**Option A:** Revert zu altem Ansatz (Chips einzeln löschen) + anderen Overlay-Fix

**Option B:** `_cat_add_edit` nach dem Container-Replacement neu positionieren
