# QA Status-Check: Filter-Panel Bug
Datum: 2026-02-20

## Git Status

### Commits (letzte 5 relevant)
| Commit | Beschreibung |
|--------|--------------|
| 3b8ed62 | FlowLayout takeAt() invalidiert Layout, removeWidget() hinzugefuegt |
| 99c70ce | processEvents() nach Chip-Loeschung in set_categories() |
| b147ef8 | Container-Trick mit Sicherheits-Check fuer Inline-Inputs |
| 079ad85 | Revert Container-Replacement, nutze setUpdatesEnabled() |
| b2e65df | Container-Replacement in set_categories() verhindert Overlay |

### WICHTIG: Nicht-committete Aenderungen vorhanden!
```
geaendert: anvil/mainwindow.py
geaendert: anvil/widgets/filter_panel.py
```

## Aktueller Stand: filter_panel.py

### Was wurde geaendert (lokal, NICHT committed):

**1. Sicherheits-Check fuer _rename_edit hinzugefuegt (Zeilen 214-220):**
```python
# Sicherheits-Check: Laufendes Rename abbrechen
if self._rename_edit is not None:
    self._rename_edit.hide()
    self._rename_edit.deleteLater()
    self._rename_edit = None
    self._rename_chip = None
    self._rename_confirmed = False
```
STATUS: Vorhanden (lokale Aenderung)

**2. chip.hide() vor deleteLater (Zeile 227):**
```python
chip.hide()  # SOFORT verstecken vor deleteLater
```
STATUS: Vorhanden (lokale Aenderung)

**3. QApplication.processEvents():**
STATUS: ENTFERNT in lokaler Aenderung (war in Commit 99c70ce drin)

### Committed vs Lokal:

| Feature | Commit 99c70ce | Lokale Datei |
|---------|----------------|--------------|
| QApplication Import | JA | JA |
| _rename_edit Sicherheits-Check | NEIN | JA |
| chip.hide() | NEIN | JA |
| chip.setParent(None) | JA | JA |
| processEvents() | JA | NEIN (entfernt!) |

## Aktueller Stand: flow_layout.py (committed)

```python
def takeAt(self, index):
    if 0 <= index < len(self._items):
        item = self._items.pop(index)
        self.invalidate()  # NEU
        return item
    return None

def removeWidget(self, widget):  # NEU
    """Remove a widget from the layout."""
    for i, item in enumerate(self._items):
        if item.widget() is widget:
            self.takeAt(i)
            return
```
STATUS: Committed in 3b8ed62

## Aktueller Stand: mainwindow.py (lokal, nicht committed)

```python
cat_id = self._category_manager.add_category(name)
if cat_id == 0:
    # Kategorie existiert bereits
    self.statusBar().showMessage(
        tr("status.category_exists", name=name), 3000
    )
    return
```
STATUS: Lokale Aenderung - prueft ob Kategorie bereits existiert

## Analyse

### Chronologie der Aenderungen:
1. Commit 99c70ce: processEvents() hinzugefuegt
2. Commit 3b8ed62: FlowLayout verbessert (invalidate(), removeWidget())
3. Lokale Aenderungen: processEvents() ENTFERNT, dafuer chip.hide() und Sicherheits-Check

### Warum processEvents() entfernt wurde:
Die lokale Version versucht einen anderen Ansatz:
- Statt processEvents() (kann gefaehrlich sein, Reentrancy)
- chip.hide() vor deleteLater() (Widget sofort unsichtbar)
- FlowLayout.removeWidget() + invalidate() (Layout sofort aktualisiert)

### Potenzielle Probleme:

**1. Keine processEvents() mehr:**
- deleteLater() wird erst beim naechsten Event-Loop-Durchlauf ausgefuehrt
- Neue Chips werden erstellt waehrend alte noch existieren
- ABER: chip.hide() sollte das visuell loesen

**2. Race Condition bei Rename:**
- Wenn set_categories() waehrend eines Renames aufgerufen wird
- Edit-Widget ist Kind des Chips, Chip wird geloescht
- Sicherheits-Check sollte das abfangen

**3. FlowLayout invalidate():**
- Wird bei jedem takeAt() aufgerufen
- Bei 10 Chips = 10x invalidate()
- Koennte Performance-Probleme verursachen

## Empfehlung

Die lokalen Aenderungen sind ein VERBESSERTER Ansatz gegenueber processEvents():
- chip.hide() ist sicherer als processEvents()
- Der _rename_edit Sicherheits-Check ist wichtig
- FlowLayout.removeWidget() ist korrekt

**ABER:** Die Aenderungen sind nicht committed!

### Naechste Schritte:
1. Testen ob der Bug mit den lokalen Aenderungen behoben ist
2. Wenn ja: Committen mit aussagekraeftiger Message
3. Wenn nein: Weitere Analyse

## Checkliste

- [x] processEvents() vorhanden? NEIN (lokal entfernt)
- [x] chip.hide() vorhanden? JA (lokal hinzugefuegt)
- [x] _rename_edit Sicherheits-Check? JA (lokal hinzugefuegt)
- [x] FlowLayout.removeWidget()? JA (committed)
- [x] FlowLayout.invalidate()? JA (committed)
- [ ] Aenderungen getestet? ZU PRUEFEN
- [ ] Aenderungen committed? NEIN

## Ergebnis

STATUS: **NICHT COMMITTED**

Die lokalen Aenderungen sehen vielversprechend aus, sind aber noch nicht eingecheckt.
Marc sollte testen und dann entscheiden ob committet wird.
