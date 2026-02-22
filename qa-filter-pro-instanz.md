# QA Report: Filter werden systemweit fuer alle Games uebernommen

**Datum:** 2026-02-19  
**Analyst:** Claude Code (QA Pruefer)  
**Severity:** HIGH  
**Status:** BUG CONFIRMED

---

## Executive Summary

Filter im FilterPanel (Eigenschaften-Chips, Kategorie-Chips, Suchfeld) werden **nicht** pro Game/Instanz gespeichert. Beim Wechsel zwischen Instanzen (z.B. Cyberpunk 2077 -> BG3) bleiben die Filter-States im Speicher erhalten.

**Root Cause:** Das FilterPanel ist ein Singleton-Widget das beim App-Start erstellt wird und sein State nur im RAM haelt. Es gibt weder Speicherung noch Laden von Filter-States beim Instanz-Wechsel.

---

## Betroffene Dateien

| Datei | Zeilen | Rolle |
|-------|--------|-------|
| `/home/mob/Projekte/Anvil Organizer/anvil/widgets/filter_panel.py` | 1-535 | Filter-UI (FilterChips, Suchfeld) |
| `/home/mob/Projekte/Anvil Organizer/anvil/mainwindow.py` | 152-166, 700-869, 940-947, 2503-2504 | FilterPanel Instanziierung & Integration |
| `/home/mob/Projekte/Anvil Organizer/anvil/widgets/mod_list.py` | 131-234 | ModListProxyModel mit Filter-Logik |

---

## Detaillierte Analyse

### 1. Wie Filter aktuell funktionieren

**FilterPanel (`filter_panel.py`)**

Das FilterPanel speichert seinen State **nur im RAM**:
- `self._search` (QLineEdit) - Suchtext
- `self._prop_chips` (list[FilterChip]) - Property-Filter (Aktiviert/Deaktiviert/etc.)
- `self._cat_chips` (list[FilterChip]) - Kategorie-Filter

Relevante Methoden:
```python
# Zeile 233-243: State-Getter (nur RAM-Zugriff)
def search_text(self) -> str:
    return self._search.text().strip().lower()

def active_property_ids(self) -> set[int]:
    return {c.chip_id for c in self._prop_chips if c.isChecked()}

def active_category_ids(self) -> set[int]:
    return {c.chip_id for c in self._cat_chips if c.isChecked()}
```

**MainWindow Integration (`mainwindow.py`)**

```python
# Zeile 152-157: FilterPanel wird EINMAL erstellt (Singleton fuer alle Instanzen)
self._filter_panel = FilterPanel()
self._filter_panel.filter_changed.connect(self._on_filter_changed)
# ...

# Zeile 940-947: Filter werden an ModListProxyModel uebergeben
def _on_filter_changed(self) -> None:
    proxy = self._mod_list_view._proxy_model
    proxy.set_filter_state(
        self._filter_panel.search_text(),
        self._filter_panel.active_property_ids(),
        self._filter_panel.active_category_ids(),
    )
```

### 2. Was beim Instanz-Wechsel passiert

**`switch_instance()` (Zeile 700-709)**
```python
def switch_instance(self, instance_name: str) -> None:
    self.instance_manager.set_current_instance(instance_name)
    self._apply_instance(instance_name)
```

**`_apply_instance()` (Zeile 711-869)**
```python
# Zeile 791-793: Kategorien werden neu geladen, Filter werden ZURUECKGESETZT
self._filter_panel.set_categories(self._category_manager.all_categories())
self._filter_panel.reset_all()  # <-- Setzt alle Chips auf unchecked, loescht Suchtext
```

**Kritischer Befund:**  
`reset_all()` setzt zwar den Filter-State zurueck, aber:
1. Es gibt **keinen Save** des alten Filter-States vor dem Wechsel
2. Es gibt **keinen Load** eines gespeicherten Filter-States nach dem Wechsel
3. Der State wird einfach geloescht statt pro Instanz verwaltet

### 3. Was NICHT gespeichert wird

**`_save_ui_state()` (Zeile 2484-2514)**
```python
# Zeile 2503-2504: Nur Panel-Offen/Zu und Splitter-Position werden gespeichert
s.setValue("view/filter_panel_open", self._filter_panel.is_open())
s.setValue("view/filter_splitter_state", self._filter_splitter.saveState())
# FEHLT: Filter-State (aktive Chips, Suchtext) wird NICHT gespeichert!
```

---

## Root Cause

Der Filter-State wird behandelt als **globaler UI-State** statt als **instanz-spezifischer Daten-State**.

MO2-Vergleich: Mod Organizer 2 speichert Filter pro Profil. Anvil hat keine entsprechende Implementierung.

---

## Fix-Vorschlag

### Option A: Filter pro Instanz in JSON speichern (EMPFOHLEN)

**Speicherort:** `<instance_path>/.filter_state.json`

**Datenstruktur:**
```json
{
  "search_text": "",
  "active_properties": [-1, -3],
  "active_categories": [1, 5, 12]
}
```

**Aenderungen in `mainwindow.py`:**

```python
# Zeile 793 (nach reset_all) - LOAD Filter-State
def _apply_instance(self, instance_name: str) -> None:
    # ... bestehender Code ...
    
    # Zeile 792-793 anpassen:
    self._filter_panel.set_categories(self._category_manager.all_categories())
    self._load_filter_state(instance_path)  # NEU: Statt reset_all()

# NEUE Methode (~nach Zeile 940):
def _load_filter_state(self, instance_path: Path) -> None:
    """Load filter state for current instance."""
    state_file = instance_path / ".filter_state.json"
    if not state_file.exists():
        self._filter_panel.reset_all()
        return
    
    try:
        data = json.loads(state_file.read_text())
        self._filter_panel.restore_state(
            data.get("search_text", ""),
            set(data.get("active_properties", [])),
            set(data.get("active_categories", [])),
        )
    except (json.JSONDecodeError, TypeError):
        self._filter_panel.reset_all()

def _save_filter_state(self) -> None:
    """Save current filter state to instance."""
    if not self._current_instance_path:
        return
    
    state_file = self._current_instance_path / ".filter_state.json"
    data = {
        "search_text": self._filter_panel.search_text(),
        "active_properties": list(self._filter_panel.active_property_ids()),
        "active_categories": list(self._filter_panel.active_category_ids()),
    }
    state_file.write_text(json.dumps(data, indent=2))
```

**Aenderungen in `filter_panel.py`:**

```python
# NEUE Methode (~nach Zeile 264):
def restore_state(self, search: str, prop_ids: set[int], cat_ids: set[int]) -> None:
    """Restore filter state from saved data."""
    # Search text
    self._search.blockSignals(True)
    self._search.setText(search)
    self._search.blockSignals(False)
    
    # Property chips
    for chip in self._prop_chips:
        chip.blockSignals(True)
        chip.setChecked(chip.chip_id in prop_ids)
        chip.blockSignals(False)
    
    # Category chips
    for chip in self._cat_chips:
        chip.blockSignals(True)
        chip.setChecked(chip.chip_id in cat_ids)
        chip.blockSignals(False)
    
    self.filter_changed.emit()
```

**Wann speichern?**
- Bei jedem `filter_changed` Signal (debounced, 500ms)
- Oder: Beim Instanz-Wechsel / App-Close

### Option B: Filter in QSettings mit Instanz-Prefix

```python
# In _save_ui_state():
instance_name = self.instance_manager.current_instance() or ""
s.setValue(f"filter/{instance_name}/search", self._filter_panel.search_text())
s.setValue(f"filter/{instance_name}/props", list(self._filter_panel.active_property_ids()))
s.setValue(f"filter/{instance_name}/cats", list(self._filter_panel.active_category_ids()))
```

**Nachteil:** QSettings werden bei Instanz-Loeschung nicht bereinigt.

---

## Risiko-Einschaetzung

| Aspekt | Bewertung |
|--------|-----------|
| Implementierungs-Aufwand | Mittel (2-3h) |
| Regressions-Risiko | Niedrig (isolierte Aenderung) |
| User-Impact wenn nicht gefixt | Hoch (jeder Instanz-Wechsel loescht Filter) |
| Daten-Migration noetig | Nein (neues Feature) |

---

## Test-Plan

1. **Filter setzen in Instanz A** (z.B. Cyberpunk)
   - Suchtext eingeben
   - 2 Property-Chips aktivieren
   - 1 Kategorie-Chip aktivieren

2. **Zu Instanz B wechseln** (z.B. BG3)
   - Filter sollten NICHT uebertragen werden
   - Alle Filter sollten zurueckgesetzt sein

3. **Zurueck zu Instanz A wechseln**
   - Filter sollten WIEDERHERGESTELLT sein

4. **App schliessen und oeffnen**
   - Filter sollten beim Oeffnen wiederhergestellt sein

---

## Betroffene Signals/Slots

| Signal | Slot | Status |
|--------|------|--------|
| `filter_changed` | `_on_filter_changed` | OK (existiert) |
| - | `_load_filter_state` | FEHLT |
| - | `_save_filter_state` | FEHLT |

---

## Zusammenfassung

**Problem:** Filter werden global gehalten, nicht pro Instanz.

**Loesung:** 
1. `restore_state()` Methode in FilterPanel hinzufuegen
2. Filter-State in `.filter_state.json` pro Instanz speichern
3. Beim Instanz-Wechsel: alten State speichern, neuen laden
4. `reset_all()` nur aufrufen wenn keine gespeicherte State-Datei existiert

**Prioritaet:** HIGH - Beeintraechtigt Workflow bei Multi-Game-Nutzung erheblich.
