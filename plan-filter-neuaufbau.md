# Plan: Filter-System Neuaufbau

**Datum:** 2026-02-20
**Status:** BEREIT ZUR IMPLEMENTIERUNG

---

## Kernentscheidung: Dialog statt Inline-Editing

Das loest alle FlowLayout-Probleme:

| Vorher (kaputt) | Nachher (neu) |
|-----------------|---------------|
| Inline-Input im FlowLayout | QInputDialog |
| Double-Click zum Umbenennen | Kontextmenue -> Dialog |
| Komplexes Event-Handling | Einfaches Toggle |

---

## Ist-Zustand (was ist kaputt, was funktioniert)

### Kaputt:
1. **Inline-Input fuer Kategorien** - FlowLayout-Repositionierung verursacht visuelles Chaos
2. **set_categories() Race-Conditions** - Laufendes Rename wird nicht sauber abgebrochen
3. **Signal-Cleanup** - `toggled.disconnect()` wirft Exceptions
4. **Kontextmenue-Zustaendigkeit** - Teils am Chip, teils am Container

### Funktioniert:
1. **Eigenschaften-Chips** - PROP_ENABLED, PROP_DISABLED etc. togglen korrekt
2. **Suchfeld** - Existiert, Filterung laeuft ueber ModListProxyModel
3. **Chip-Styling** - Anvil-Look ist definiert in QSS
4. **categories.json** - Speicherung/Laden pro Instanz funktioniert
5. **CategoryManager** - CRUD-Operationen funktionieren

---

## MO2-Referenz (Architektur-Analyse)

### Wie MO2 Kategorien speichert:
- **Datei:** `{dataPath}/categories.dat`
- **Format:** `ID|Name|ParentID` (eine Zeile pro Kategorie)
- **dataPath:** Entspricht dem Instanz-Verzeichnis
- **Singleton:** `CategoryFactory::instance()` verwaltet alles zentral

### Wie MO2 beim Game-Wechsel laedt:
```cpp
// mainwindow.cpp:297
m_CategoryFactory.loadCategories();
```
- Wird bei MainWindow-Konstruktion und bei Instanz-Wechsel aufgerufen
- `loadCategories()` macht `reset()` (leert Listen) und liest Datei neu

### MO2 Filter-UI:
- **Filter-Sidebar:** Nur Checkboxen zum Filtern, KEIN Inline-Editing
- **CategoriesDialog:** Separater Dialog fuer Add/Rename/Delete
- Klare Trennung: Filtern vs. Verwalten

### MO2 SpecialCategories (unsere Property-Chips):
- `Checked` = Aktivierte Mods
- `HasCategory` = Hat mindestens eine Kategorie
- `Conflict` = Hat Konflikte
- `Endorsed` = Endorsed auf Nexus

---

## Styling-Regeln

### QSS-Theme-System

Anvil nutzt ein zentrales QSS-Theme-System wie MO2:

| Komponente | Pfad | Beschreibung |
|------------|------|--------------|
| Theme-Dateien | `anvil/styles/*.qss` | Paper Dark.qss, 1809 Dark Mode.qss |
| Theme-Loader | `anvil/styles/dark_theme.py` | `load_theme()`, `list_themes()` |
| Theme-Anwendung | `mainwindow.py:91-92` | `self.setStyleSheet(load_theme(...))` |

### Wie das Theme vererbt wird

1. MainWindow setzt das Stylesheet auf App-Ebene
2. Alle Child-Widgets (inkl. Dialoge) erben das Theme automatisch
3. QDialog erbt von QWidget -> Theme wird vererbt

### Regel fuer neue Dialoge

**RICHTIG:**
```python
class CategoryDialog(QDialog):
    def __init__(self, parent=None):
        super().__init__(parent)
        # KEIN setStyleSheet() - Theme wird vererbt

        self._name_edit = QLineEdit()
        self._ok_btn = QPushButton(tr("button.ok"))
        self._ok_btn.setObjectName("createBtn")  # Optional: fuer gezieltes Styling
```

**FALSCH (Anti-Pattern in bestehenden Dialogen):**
```python
_DIALOG_STYLE = """
QDialog { background: #1C1C1C; }
...
"""

class SomeDialog(QDialog):
    def __init__(self, parent=None):
        super().__init__(parent)
        self.setStyleSheet(_DIALOG_STYLE)  # NEIN - ueberschreibt Theme!
```

### Existierende ObjectNames fuer QSS

Diese ObjectNames sind bereits in den QSS-Dateien definiert:

| ObjectName | Widget | QSS-Selektor |
|------------|--------|--------------|
| `filterPanel` | FilterPanel | `#filterPanel` |
| `filterChip` | FilterChip | `#filterChip` |
| `filterToggleBar` | Toggle-Leiste | `#filterToggleBar` |
| `filterResetBtn` | Reset-Button | `#filterResetBtn` |
| `filterManageBtn` | Manage-Button | `#filterManageBtn` |
| `startButton` | Start-Button | `#startButton` |
| `createBtn` | Create/OK-Button | `#createBtn` (in Wizard) |
| `profileBar` | Profil-Leiste | `#profileBar` |
| `gamePanel` | Spiel-Panel | `#gamePanel` |
| `activeCount` | Aktiv-Zaehler | `#activeCount` |

### CategoryDialog Styling

Der CategoryDialog braucht **KEIN eigenes Styling**:

```python
class CategoryDialog(QDialog):
    """Dialog zum Erstellen einer neuen Kategorie."""

    def __init__(self, parent=None, existing_names: set[str] | None = None):
        super().__init__(parent)
        self.setWindowTitle(tr("dialog.category_title"))
        self.setMinimumWidth(300)
        # KEIN setStyleSheet() - Paper Dark.qss wird vererbt

        layout = QVBoxLayout(self)

        # Name-Eingabe - erbt QLineEdit-Styling aus QSS
        self._name_edit = QLineEdit()
        self._name_edit.setPlaceholderText(tr("dialog.category_placeholder"))
        layout.addWidget(self._name_edit)

        # Buttons - erben QPushButton-Styling aus QSS
        btn_layout = QHBoxLayout()
        self._cancel_btn = QPushButton(tr("button.cancel"))
        self._ok_btn = QPushButton(tr("button.ok"))
        self._ok_btn.setObjectName("createBtn")  # Teal-Farbe wie in Wizard
        btn_layout.addWidget(self._cancel_btn)
        btn_layout.addWidget(self._ok_btn)
        layout.addLayout(btn_layout)
```

---

## Neues Design

### Architektur-Prinzip:
**Filtern im Panel, Verwalten per Dialog**

Das FilterPanel zeigt Chips nur zum An-/Abwaehlen.
Kategorie-Management (Add/Rename/Delete) geschieht ueber Dialoge.

### Klassen-Struktur:

```
FilterPanel (QWidget)
    |
    +-- _search: QLineEdit (Textsuche)
    +-- _prop_flow: QHBoxLayout (Property-Chips in einer Zeile)
    +-- _cat_scroll: QScrollArea
        +-- _cat_flow: FlowLayout (Kategorie-Chips)
    +-- _toggle_bar: FilterToggleBar
    |
    Signals:
        filter_changed()
        panel_toggled(bool)

FilterChip (QPushButton)
    - Nur checkable Toggle
    - Kein Kontextmenue
    - Kein Double-Click-Handling
    |
    Signals:
        toggled(bool)  # Standard QPushButton Signal

CategoryManager (unveraendert)
    - load(instance_path)
    - save()
    - add_category(name) -> int
    - rename_category(id, new_name) -> bool
    - remove_category(id) -> bool
```

### Neue Dialoge:

**AddCategoryDialog** (QInputDialog Wrapper):
```python
name, ok = QInputDialog.getText(
    parent, tr("dialog.add_category"), tr("label.name")
)
if ok and name.strip():
    category_manager.add_category(name.strip())
```

**RenameCategoryDialog** (QInputDialog Wrapper):
```python
new_name, ok = QInputDialog.getText(
    parent, tr("dialog.rename_category"), tr("label.new_name"), text=old_name
)
```

### Signal-Flow:

```
User klickt Chip
    |
    v
FilterChip.toggled(bool)
    |
    v
FilterPanel._on_changed()
    |
    v
FilterPanel.filter_changed.emit()
    |
    v
MainWindow._on_filter_changed()
    |
    v
ModListProxyModel.set_filter_state(search, props, cats)
```

### Kontextmenue-Flow (NEU):

```
User Rechtsklick auf _cat_container
    |
    v
FilterPanel._on_cat_context_menu(pos)
    |
    +-- Klick auf Chip? -> Menue: Umbenennen | Loeschen
    +-- Klick auf leere Flaeche? -> Menue: Hinzufuegen
    |
    v
Aktion gewaehlt
    |
    +-- Hinzufuegen -> QInputDialog -> category_manager.add_category()
    +-- Umbenennen -> QInputDialog -> category_manager.rename_category()
    +-- Loeschen -> QMessageBox Confirm -> category_manager.remove_category()
    |
    v
FilterPanel.set_categories(category_manager.all_categories())
    |
    v
Chips werden neu erstellt (sauber, ohne Inline-Chaos)
```

---

## Datei-Liste

| Datei | Aenderung |
|-------|-----------|
| `anvil/widgets/filter_panel.py` | **NEU SCHREIBEN** - Inline-Editing entfernen, Dialog-Aufrufe |
| `anvil/widgets/filter_chip.py` | **VEREINFACHEN** - Nur Toggle, kein Double-Click/Context |
| `anvil/widgets/flow_layout.py` | **BEHALTEN** - Funktioniert fuer statische Chips |
| `anvil/core/categories.py` | **BEHALTEN** - CategoryManager ist OK |
| `anvil/mainwindow.py` | **ANPASSEN** - Nur Signal-Verbindungen aendern |

---

## Implementierungs-Reihenfolge

### Phase 1: FilterChip vereinfachen
1. Entferne `_click_timer`, `_pending_toggle`, `_pre_click_state`
2. Entferne `mouseDoubleClickEvent` Override
3. Entferne `contextMenuEvent` Override
4. Entferne `rename_started`, `context_menu_requested` Signals
5. Behalte nur: `chip_id`, `toggled` Signal

**Test:** Chips togglen ohne Timer-Delay

### Phase 2: FilterPanel neu bauen
1. Entferne `_cat_add_edit` (Inline-Input)
2. Entferne `_rename_edit`, `_rename_chip`, `_rename_confirmed`
3. Entferne `_start_inline_rename`, `_finish_inline_rename`, `_cancel_inline_rename`
4. Entferne `_start_inline_add`, `_confirm_add`
5. Entferne `eventFilter` (war nur fuer Inline-Input)
6. Behalte `set_categories()` aber vereinfache (nur Chips erstellen, kein Guard-Code)

**Test:** Chips werden bei Game-Wechsel korrekt aktualisiert

### Phase 3: Kontextmenue-Handling
1. `_on_cat_context_menu(pos)` implementieren
2. Bei Chip-Klick: Menue mit Umbenennen/Loeschen
3. Bei Leer-Klick: Menue mit Hinzufuegen
4. Dialoge aufrufen statt Inline-Input
5. Nach jeder Aenderung: `set_categories()` aufrufen

**Test:** Hinzufuegen/Umbenennen/Loeschen funktioniert via Dialog

### Phase 4: MainWindow anpassen
1. Entferne `category_add_requested` Signal-Verbindung
2. Entferne `category_rename_requested` Signal-Verbindung
3. Entferne `category_delete_requested` Signal-Verbindung
4. FilterPanel verwaltet alles selbst via CategoryManager-Referenz

**Test:** Gesamtablauf funktioniert

### Phase 5: Cleanup
1. Entferne toten Code
2. Aktualisiere Docstrings
3. Aktualisiere Uebersetzungen (tr-Keys)

---

## Testplan

### Nach Phase 1:
- [ ] Property-Chips togglen sofort (kein 200ms Delay)
- [ ] Kategorie-Chips togglen sofort
- [ ] Kein Double-Click-Handling mehr

### Nach Phase 2:
- [ ] Game wechseln: Chips werden korrekt aktualisiert
- [ ] Keine visuellen Glitches bei set_categories()
- [ ] Kein Inline-Input mehr sichtbar

### Nach Phase 3:
- [ ] Rechtsklick auf Chip zeigt Menue (Umbenennen/Loeschen)
- [ ] Rechtsklick auf leere Flaeche zeigt Menue (Hinzufuegen)
- [ ] Dialog oeffnet sich bei jeder Aktion
- [ ] Nach Hinzufuegen: Neuer Chip erscheint
- [ ] Nach Umbenennen: Chip-Text aktualisiert
- [ ] Nach Loeschen: Chip verschwindet

### Nach Phase 4:
- [ ] MainWindow startet ohne Fehler
- [ ] Filter-Signale fliessen korrekt
- [ ] Mod-Liste wird gefiltert

### Abschluss-Test:
- [ ] Instanz wechseln -> Kategorien werden geladen
- [ ] Kategorie hinzufuegen -> Chip erscheint
- [ ] Kategorie umbenennen -> Chip-Text aendert sich
- [ ] Kategorie loeschen -> Chip verschwindet
- [ ] Chips togglen -> Mod-Liste wird gefiltert
- [ ] Suchfeld tippen -> Mod-Liste wird gefiltert
- [ ] App schliessen, neu starten -> Kategorien noch da

---

## Offene Punkte

1. **CategoryManager-Referenz im FilterPanel:**
   FilterPanel braucht Zugriff auf CategoryManager.
   Entweder als Konstruktor-Parameter oder via MainWindow-Referenz.

2. **Game-spezifische Kategorien:**
   `BaseGame.get_default_categories()` existiert bereits.
   Bei neuer Instanz: Default-Kategorien vom Plugin laden.
   Cyberpunk-Kategorien als Referenz nehmen.

3. **Uebersetzungen:**
   Neue tr-Keys fuer Dialoge:
   - `dialog.add_category`
   - `dialog.rename_category_prompt`
   - `context.rename`
   - `context.delete`
   - `context.add`

---

**BEREIT ZUR IMPLEMENTIERUNG. Warte auf GO.**
