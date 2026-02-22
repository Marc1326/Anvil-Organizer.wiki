# QA Report: FlowLayout Ersatz-Analyse

**Datum:** 2026-02-20
**Zweck:** Prüfung ob FlowLayout ersetzt werden sollte

---

## Executive Summary

| Frage | Antwort |
|-------|---------|
| Ist FlowLayout kaputt? | **NEIN** - korrekt nach Qt-Standards |
| Gibt es Qt-nativen Ersatz? | **NEIN** - Qt hat kein FlowLayout |
| Sollte es ersetzt werden? | **NEIN** - wenn Bugs, dann fixen |

---

## QA1: FlowLayout Analyse

### Datei: `anvil/widgets/flow_layout.py`

### Implementierte Methoden

| Methode | Zeile | Verhalten | Status |
|---------|-------|-----------|--------|
| `addItem(item)` | - | Fügt zur `_items` Liste hinzu | OK |
| `insertWidget(index, widget)` | - | `addChildWidget()` + `invalidate()` | KORREKT |
| `takeAt(index)` | 48 | `_items.pop()` + `invalidate()` | OK |
| `removeWidget(widget)` | 55-59 | Ruft `takeAt()` auf | OK |
| `heightForWidth(width)` | - | Flow-Berechnung | OK |
| `clear()` | - | **FEHLT** | Optional |

### Wichtige Erkenntnis

**Qt Layouts löschen Widgets NIE automatisch!**

Das ist Qt-Standardverhalten, kein Bug:

```python
# FALSCH - Widget bleibt sichtbar:
layout.removeWidget(widget)

# RICHTIG - Widget wird gelöscht:
layout.removeWidget(widget)
widget.setParent(None)
widget.deleteLater()
```

### Bewertung "clear/remove funktioniert nicht"

- Aus Layout-Sicht wird `_items` korrekt bereinigt
- Widgets selbst werden durch `removeWidget()` **nicht** zerstört
- Das ist Qt-Standardverhalten, keine Fehlerquelle im FlowLayout
- `invalidate()` wird aufgerufen, aber kein `activate()`/`updateGeometry()`

**Fazit QA1:** FlowLayout funktioniert korrekt. Problem liegt beim Aufrufer, nicht am Layout.

---

## QA2: filter_panel.py Abhängigkeiten

### Datei: `anvil/widgets/filter_panel.py`

### 2 FlowLayout-Instanzen

| Instanz | Zeile | Inhalt | Lebenszyklus |
|---------|-------|--------|--------------|
| `self._prop_flow` | 126 | 8 Property-Chips | Statisch (nie gelöscht) |
| `self._cat_flow` | 159 | Kategorie-Chips | Dynamisch (bei Game-Wechsel) |

### 2 Chip-Listen (synchron gehalten)

| Liste | Zweck |
|-------|-------|
| `self._prop_chips` | Referenzen auf Property-Chips |
| `self._cat_chips` | Referenzen auf Kategorie-Chips |

### Chip-Erstellung/Löschung

- Property-Chips werden einmal im `__init__` erstellt
- Kategorie-Chips werden in `set_categories()` komplett neu aufgebaut (Zeile 212)

### set_categories() Ablauf (Zeile 212-234)

```
┌────────────────────────────────────────────────────┐
│                 ALTE CHIPS LÖSCHEN                 │
├────────────────────────────────────────────────────┤
│ chip.toggled.disconnect(self._on_changed)    [216]│
│ self._cat_flow.removeWidget(chip)            [219]│
│ chip.setParent(None)                         [220]│
│ chip.deleteLater()                           [221]│
│ self._cat_chips.clear()                      [222]│
│ QApplication.processEvents()                 [223]│
└────────────────────────────────────────────────────┘
                        │
                        ▼
┌────────────────────────────────────────────────────┐
│                 NEUE CHIPS ERSTELLEN               │
├────────────────────────────────────────────────────┤
│ chip = FilterChip(cat["name"], cat["id"])         │
│ chip.toggled.connect(self._on_changed)            │
│ chip.rename_started.connect(...)             [231]│
│ self._cat_flow.addWidget(chip)               [233]│
│ self._cat_chips.append(chip)                      │
└────────────────────────────────────────────────────┘
```

### Game-Wechsel Aufrufkette

| Zeile | Aufruf |
|-------|--------|
| mainwindow.py:787 | `_category_manager.load(instance_path)` |
| mainwindow.py:792 | `_filter_panel.set_categories(all_categories())` |
| mainwindow.py:793 | `_filter_panel.reset_all()` |

### Kategorie-Operationen

| Aktion | Zeile | Aufruf |
|--------|-------|--------|
| Add | 478 | `set_categories(...)` |
| Rename | 486 | `set_categories(...)` |
| Delete | 502 | `set_categories(...)` |

### Verhalten

- Vollständiger Replace der Kategorien-Chips (kein diff/partial update)
- Checked-Status wird beim Rebuild nicht gemergt

**Fazit QA2:** Die Synchronisation ist korrekt implementiert. `processEvents()` ist fragil aber funktional.

---

## QA3: FlowLayout-Nutzung im Projekt (Impact)

### Alle Fundstellen

| Datei | Zeilen | Verwendung |
|-------|--------|------------|
| `anvil/widgets/flow_layout.py` | 1-112 | **Definition** |
| `anvil/widgets/filter_panel.py` | 30, 126, 159 | Import + 2 Instanzen |
| `anvil/dialogs/mod_detail_dialog.py` | 37, 1038, 1319, 1337 | Import + 1 Instanz |

### Details pro Fundstelle

#### filter_panel.py
- Verwendet FlowLayout für dynamische Filterchips (Property + Kategorien)
- Starke Kopplung an echte `FilterChip`-Widgets
- Kontextmenü-Routing über Parent und Inline-Rename
- Ersatz wirkt auf `set_categories()`, `_find_chip()`, `QApplication.widgetAt(...)`

#### mod_detail_dialog.py
- Kategorien-Tab baut `QPushButton`-Chips in FlowLayout (Zeile 1038, 1158)
- Eigene Layout-Refresh-Logik beim Tabwechsel
- Nutzt `heightForWidth()`, `invalidate()`, `activate()` (Zeile 1319 ff.)
- Muss bei FlowLayout-Ersatz ebenfalls angepasst werden

### Genutzte Custom-Methoden

| Methode | Wo genutzt |
|---------|------------|
| `insertWidget(index, widget)` | filter_panel.py |
| `removeWidget(widget)` | filter_panel.py |
| `heightForWidth(width)` | mod_detail_dialog.py |
| `invalidate()` | mod_detail_dialog.py |

### Impact bei Ersatz

| Datei | Änderungen nötig |
|-------|------------------|
| flow_layout.py | Komplett ersetzen |
| filter_panel.py | API-Anpassung, Chip-Logik |
| mod_detail_dialog.py | API-Anpassung, Tab-Refresh |

**Fazit QA3:** 2 UI-Bereiche mit unterschiedlicher Interaktionslogik betroffen.

---

## QA4: FilterChip API-Vertrag

### Datei: `anvil/widgets/filter_chip.py`

### Signale

| Signal | Genutzt | Zeile | Beschreibung |
|--------|---------|-------|--------------|
| `toggled(bool)` | JA | - | Geerbt von QPushButton |
| `rename_started(int, str)` | JA | 231 | Bei Doppelklick (chip_id > 0) |
| `add_requested` | NEIN | - | Legacy/ungenutzt |
| `delete_requested` | NEIN | - | Legacy/ungenutzt |
| `context_menu_requested` | NEIN | - | Legacy/ungenutzt |

### Kritische Attribute

| Attribut | Beschreibung |
|----------|--------------|
| `chip_id` | Zentral für Filterlogik und Kategorie-Operationen |
| `setCheckable(True)` | Togglebarer Zustand |
| `isChecked()/setChecked()` | Aktive Filterzustände |
| `objectName="filterChip"` | Styling-Identifikation |
| `setFixedHeight(26)` | Visuelle Konsistenz |

### Doppelklick-Spezialverhalten

```
1. Klick → 200ms Timer starten
2. Doppelklick erkannt?
   JA  → Timer abbrechen + rename_started emittieren
   NEIN → Toggle ausführen
```

### Kontextmenü

- Events werden bewusst ignoriert (`contextMenuEvent -> event.ignore()`)
- Container behandelt das Kontextmenü

### Was beim Ersatz erhalten bleiben MUSS

1. Stabile Kategorie-ID pro Chip-Element
2. Togglebarer Zustand je Chip
3. Doppelklick-basiertes Rename ohne unbeabsichtigtes Toggle
4. Kontextmenü auf Bereichs-/Chip-Ebene
5. API für aktive Filter (`active_property_ids`, `active_category_ids`)

**Fazit QA4:** Nur 2 Signale werden tatsächlich genutzt. 3 Legacy-Signale können entfernt werden.

---

## Empfehlung: QListWidget vs. Custom FlowLayout

### Option 1: QListWidget mit Flow

```python
list_widget = QListWidget()
list_widget.setFlow(QListView.Flow.LeftToRight)
list_widget.setWrapping(True)
list_widget.setResizeMode(QListView.ResizeMode.Adjust)
```

| Pro | Contra |
|-----|--------|
| Qt-nativ | Items sind QListWidgetItems, nicht Widgets |
| Virtualisierung bei vielen Items | Kein direktes addWidget() |
| Selection-Management eingebaut | FilterChip müsste zu QListWidgetItem werden |
| Remove/Clear/Refresh modellgetrieben | Kontextmenü-Logik müsste umgebaut werden |

### Option 2: Custom FlowLayout beibehalten

| Pro | Contra |
|-----|--------|
| Funktioniert bereits | Kein Qt-Standard |
| Echte Widgets (FilterChip) | Keine Virtualisierung |
| Bewährter Code (Qt-Beispiel basiert) | Eigene Wartung |
| Doppelklick/Rename funktioniert | - |

### Option 3: QListView + QStandardItemModel + Delegate

| Pro | Contra |
|-----|--------|
| Langfristig sauberer | Mehr Aufwand |
| Modellgetrieben | Komplett andere Architektur |
| Gut für große Listen | Overkill für ~20 Chips |

---

## Finale Empfehlung

### **FlowLayout NICHT ersetzen**

**Begründung:**

1. **Qt hat kein natives FlowLayout** - es gibt keinen Drop-in-Ersatz
2. **Das aktuelle FlowLayout funktioniert** - basiert auf offiziellem Qt-Beispiel
3. **QListWidget passt nicht gut** - FilterChip ist ein echtes Widget mit Signalen
4. **Impact wäre groß** - 2 Dateien mit unterschiedlicher Logik
5. **Kein Performanceproblem** - nur ~20 Kategorie-Chips

### Was stattdessen tun

Falls es Bugs gibt:

| Aktion | Priorität |
|--------|-----------|
| Bug in flow_layout.py fixen | HIGH |
| `clear()` Methode hinzufügen | LOW |
| `processEvents()` in filter_panel.py entfernen | MEDIUM |

### Optionale Verbesserungen

```python
# flow_layout.py - clear() hinzufügen
def clear(self) -> None:
    """Remove all items from layout."""
    while self.count():
        item = self.takeAt(0)
        if item.widget():
            item.widget().setParent(None)
            item.widget().deleteLater()
    self.invalidate()
```

---

## Zusammenfassung

| Komponente | Status | Aktion |
|------------|--------|--------|
| FlowLayout | OK | Behalten |
| FilterChip | OK | 3 Legacy-Signale entfernen (optional) |
| filter_panel.py | OK | processEvents() entfernen (optional) |
| mod_detail_dialog.py | OK | Keine Änderung |

**KEIN ERSATZ NÖTIG. Bei Bugs: fixen, nicht ersetzen.**

### Wenn doch Ersatz gewünscht

1. **Kurzfristig**: QListWidget (Flow-Modus) - schneller Ersatz
2. **Langfristig**: QListView + QStandardItemModel + Delegate - sauberer aber aufwändig
