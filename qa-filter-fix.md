# QA Report: Filter-State Fix (Commit 11aaf60)

**Datum:** 2026-02-19  
**Geprueft von:** QA Claude  
**Commit:** 11aaf6029b1d987c9e332e77c51015d364b63069

## Zusammenfassung

**ERGEBNIS: NEEDS FIXES**

Der Filter-State wird pro Instanz gespeichert und geladen. Die Grundfunktionalitaet ist korrekt implementiert, jedoch gibt es **zwei kritische Luecken**:

1. **BG3-Instanzen laden den Filter-State nicht** (Zeile 777 kehrt vor dem Load zurueck)
2. **Beim Beenden der App wird der Filter-State nicht gespeichert**

---

## Detailpruefung

### 1. filter_panel.py - restore_state()

**Status: PASS**

Die Methode ist korrekt implementiert (Zeilen 266-285):

```python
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

**Pruefpunkte:**
- [x] Signale werden blockiert waehrend der Wiederherstellung (verhindert cascade)
- [x] Search-Text wird gesetzt
- [x] Property-Chips werden nach ID geprueft
- [x] Kategorie-Chips werden nach ID geprueft
- [x] filter_changed wird EINMAL am Ende emittiert

**Kein Problem gefunden.**

---

### 2. mainwindow.py - _save_filter_state()

**Status: PASS (mit Anmerkung)**

```python
def _save_filter_state(self) -> None:
    """Save current filter state to instance directory."""
    if not self._current_instance_path:
        return

    state_file = self._current_instance_path / ".filter_state.json"
    data = {
        "search_text": self._filter_panel.search_text(),
        "active_properties": list(self._filter_panel.active_property_ids()),
        "active_categories": list(self._filter_panel.active_category_ids()),
    }
    try:
        state_file.write_text(json.dumps(data, indent=2))
    except OSError:
        pass  # Ignore write errors
```

**Pruefpunkte:**
- [x] Fruehe Rueckkehr wenn keine Instanz geladen
- [x] Pfad korrekt: `<instance>/.filter_state.json`
- [x] Alle drei Filter-Typen werden gespeichert
- [x] OSError wird abgefangen (Schreibschutz, volle Disk, etc.)

**Anmerkung:** Das stille Ignorieren von Schreibfehlern ist OK fuer einen nicht-kritischen State, aber ein Logging waere besser.

---

### 3. mainwindow.py - _load_filter_state()

**Status: PASS**

```python
def _load_filter_state(self, instance_path: Path) -> None:
    """Load filter state for instance, or reset if none exists."""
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
    except (json.JSONDecodeError, TypeError, OSError):
        self._filter_panel.reset_all()
```

**Pruefpunkte:**
- [x] Fehlende Datei: reset_all() aufgerufen
- [x] Korrupte JSON: reset_all() aufgerufen (Exception-Handler)
- [x] Fehlende Keys: Defaults verwendet (.get mit Fallback)
- [x] set() Konvertierung fuer die IDs

**Kein Problem gefunden.**

---

### 4. .filter_state.json Handling

**Status: PASS**

**Speicherort:** `<instances>/<instance_name>/.filter_state.json`

**Beispiel-Format:**
```json
{
  "search_text": "armor",
  "active_properties": [-1, -3],
  "active_categories": [1, 5, 12]
}
```

**Pruefpunkte:**
- [x] Datei im Instanz-Ordner (nicht global)
- [x] Versteckte Datei (Punkt-Prefix)
- [x] JSON mit indent=2 (lesbar)
- [x] Property-IDs sind negativ (PROP_ENABLED=-1 etc.)
- [x] Kategorie-IDs sind positiv (aus CategoryManager)

---

### 5. Filter-Speicherung beim Instanz-Wechsel

**Status: PASS**

In `switch_instance()` (Zeile 700-712):
```python
def switch_instance(self, instance_name: str) -> None:
    # Save current filter state before switching
    self._save_filter_state()

    self.instance_manager.set_current_instance(instance_name)
    self._apply_instance(instance_name)
```

**Ablauf:**
1. ERST wird der aktuelle Filter-State gespeichert
2. DANN wird zur neuen Instanz gewechselt
3. `_apply_instance()` ruft `_load_filter_state()` auf

**Kein Problem gefunden fuer Standard-Instanzen.**

---

### 6. Neue Games - leere Filter

**Status: PASS**

Wenn `.filter_state.json` nicht existiert:
```python
if not state_file.exists():
    self._filter_panel.reset_all()
    return
```

**Verhalten:**
- Neue Instanzen starten mit leeren Filtern
- Kein Uebertrag von anderen Instanzen
- Korrekt implementiert

---

## Gefundene Probleme

### [SEVERITY: HIGH] BG3-Instanzen laden Filter-State nicht

**Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/mainwindow.py`  
**Zeile:** 776-780

```python
# ── BG3-specific path ─────────────────────────────────────
if short_name == "baldursgate3":
    self._apply_bg3_instance(instance_name, data, plugin, game_path)
    self._status_bar.update_instance(game_name, short_name, store)
    self._restore_ui_state()
    return  # <-- KEHRT VOR _load_filter_state() ZURUECK
```

**Problem:** 
- Standard-Pfad: `_load_filter_state(instance_path)` wird in Zeile 796 aufgerufen
- BG3-Pfad: `_apply_bg3_instance()` wird aufgerufen und kehrt sofort zurueck
- `_apply_bg3_instance()` ruft NICHT `_load_filter_state()` auf

**Auswirkung:**
- BG3-Instanzen behalten immer die Filter der vorherigen Instanz
- Oder sie starten mit den Filtern vom letzten reset_all()

**Fix:**
In `_apply_bg3_instance()` am Ende hinzufuegen:
```python
# Load filter state for BG3 instance
self._load_filter_state(instance_path)
```

---

### [SEVERITY: HIGH] Filter-State wird beim Beenden nicht gespeichert

**Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/mainwindow.py`  
**Zeile:** 2585-2589

```python
def closeEvent(self, event) -> None:
    # Purge deployed mods before closing
    self._game_panel.silent_purge()
    self._save_ui_state()
    super().closeEvent(event)
```

**Problem:**
- `_save_filter_state()` wird NICHT aufgerufen
- Aenderungen an Filtern gehen verloren wenn die App geschlossen wird
- Nur beim Instanz-Wechsel wird gespeichert

**Fix:**
```python
def closeEvent(self, event) -> None:
    self._save_filter_state()  # <-- HINZUFUEGEN
    self._game_panel.silent_purge()
    self._save_ui_state()
    super().closeEvent(event)
```

---

### [SEVERITY: LOW] Stilles Ignorieren von Schreibfehlern

**Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/mainwindow.py`  
**Zeile:** 965-966

```python
except OSError:
    pass  # Ignore write errors
```

**Problem:**
- Benutzer bekommt kein Feedback wenn das Speichern fehlschlaegt
- Debugging erschwert

**Empfehlung:**
```python
except OSError as e:
    # Optional: logging.warning(f"Could not save filter state: {e}")
    pass
```

---

## Acceptance Criteria

| Kriterium | Status |
|-----------|--------|
| Filter werden pro Instanz gespeichert | PASS |
| Filter werden beim Instanz-Wechsel geladen | PARTIAL (BG3 fehlt) |
| Neue Instanzen starten mit leeren Filtern | PASS |
| Filter ueberleben App-Neustart | FAIL (closeEvent fehlt) |
| Korrupte JSON werden behandelt | PASS |
| Signal-Blocking waehrend restore | PASS |

---

## Empfehlungen

1. **KRITISCH:** `_save_filter_state()` in `closeEvent()` aufrufen
2. **KRITISCH:** `_load_filter_state()` in `_apply_bg3_instance()` aufrufen
3. **OPTIONAL:** Logging fuer Schreibfehler hinzufuegen

---

## Ergebnis

**NEEDS FIXES**

Die Grundimplementierung ist solide, aber die zwei kritischen Luecken (BG3 + closeEvent) muessen behoben werden, bevor die Funktion als vollstaendig gilt.
