# QA Report - FilterPanel Live Trace
Datum: 2026-02-20

## Test-Ergebnis

### 1. Anvil Start mit Debug-Tracing

**Status**: Anvil startet erfolgreich mit PID 12819

**Trace-Log zeigt**:
- FilterPanel.set_categories() wurde gepatcht
- Qt Wayland Plugin Warning (nicht kritisch - faellt auf X11 zurueck)
- QTabBar alignment Property Warnings (bekanntes QSS-Problem)
- **PROBLEM**: Das Tracing hat NICHT gegriffen weil FilterPanel bereits vor dem Patching importiert wird (via MainWindow -> filter_panel)

### 2. Video-Analyse

**Video**: `/home/mob/Videos/Videos - Claude Code/Bildschirmaufnahme_20260220_123002.webm`
- Dauer: 28.75 Sekunden
- Aufloesung: 3827x2062 @ 60fps
- 86 Frames extrahiert

**Was im Video passiert (Frame-by-Frame)**:

| Frame | Zeit (ca.) | Aktion |
|-------|------------|--------|
| 001-030 | 0-10s | Cyberpunk 2077 Instanz aktiv, 237/271 Mods, linkes Panel zeigt Kategorien-Chips korrekt |
| 010 | 3s | User tippt im Kategorien-Bereich, erstellt neue Kategorie "test" |
| 020 | 7s | Statusleiste zeigt "Kategorie erstellt: test" |
| 030 | 10s | User klickt auf "Waffen" Chip |
| 040 | 13s | User tippt erneut im Kategorien-Input |
| 050 | 17s | Wechsel zur vollstaendigen Mod-Liste-Ansicht |
| 060 | 20s | Instanz Manager Dialog oeffnet sich |
| 070 | 23s | User wechselt zu Fallout 4 Instanz - Kategorien werden KORREKT angezeigt |
| 080 | 27s | User waehlt Red Dead Redemption 2 im Instanz Manager |
| 086 | 28.75s | RDR2 Instanz geladen, Kategorien zeigen andere Eintraege (instanzspezifisch korrekt) |

### 3. Beobachtungen aus dem Video

**Positiv**:
- Instanzwechsel funktioniert korrekt
- Kategorien werden pro Instanz korrekt geladen
- Inline-Kategorie-Eingabe funktioniert (Frame 010, 020)
- Filter-Chips reagieren auf Klicks

**KEIN BUG IM VIDEO SICHTBAR**:
Das Video zeigt normales Verhalten beim Instanzwechsel. Die Kategorien werden korrekt aktualisiert.

### 4. Code-Analyse: set_categories()

**Datei**: `/home/mob/Projekte/Anvil Organizer/anvil/widgets/filter_panel.py`
**Zeilen**: 212-234

```python
def set_categories(self, categories: list[dict]) -> None:
    """Populate category chips from a list of ``{'id': int, 'name': str}``."""
    for chip in self._cat_chips:
        try:
            chip.toggled.disconnect(self._on_changed)
        except (RuntimeError, TypeError):
            pass  # Signal war bereits getrennt
        self._cat_flow.removeWidget(chip)
        chip.setParent(None)
        chip.deleteLater()
    self._cat_chips.clear()
    QApplication.processEvents()

    for cat in categories:
        display_name = get_display_name(cat["name"])
        chip = FilterChip(display_name, chip_id=cat["id"])
        chip._internal_name = cat["name"]
        chip.toggled.connect(self._on_changed)
        chip.rename_started.connect(self._start_inline_rename)
        self._cat_flow.addWidget(chip)
        self._cat_chips.append(chip)
```

**Potenzielle Probleme (THEORETISCH)**:

| Severity | Problem | Zeile |
|----------|---------|-------|
| LOW | `QApplication.processEvents()` in UI-Thread kann Race Conditions verursachen | 223 |
| LOW | `deleteLater()` + `processEvents()` koennte Widget-Events vor Loeschung triggern | 221-223 |
| INFO | Keine Validierung ob `_rename_edit` aktiv ist bevor Chips geloescht werden | 212 |

### 5. Aufruf-Stellen von set_categories()

**Datei**: `/home/mob/Projekte/Anvil Organizer/anvil/mainwindow.py`

| Zeile | Kontext |
|-------|---------|
| 478 | `_on_category_add()` - nach Hinzufuegen einer Kategorie |
| 486 | `_on_category_rename()` - nach Umbenennen einer Kategorie |
| 502 | `_on_category_delete()` - nach Loeschen einer Kategorie |
| 792 | `_load_instance()` - beim Instanzwechsel |

Alle Aufrufe folgen demselben Muster: `self._filter_panel.set_categories(self._category_manager.all_categories())`

### 6. Fazit

**KEIN KRITISCHER BUG GEFUNDEN**

Das Video zeigt normales, erwartetes Verhalten. Der Instanzwechsel funktioniert korrekt:
- Beim Wechsel von Cyberpunk 2077 zu Fallout 4 werden die Kategorien korrekt aktualisiert
- Beim Wechsel zu RDR2 ebenso

**Moegliche Ursache fuer frueheren Bug-Report**:
- Der Bug tritt moeglicherweise nur unter bestimmten Bedingungen auf (z.B. waehrend Inline-Rename aktiv)
- Oder der Bug wurde bereits gefixt (siehe Commit b147ef8: "Container-Trick mit Sicherheits-Check fuer Inline-Inputs")

### 7. Empfehlung

Um den Bug zu reproduzieren:
1. Kategorie-Umbenennung starten (Doppelklick auf Chip)
2. WAEHREND das Input-Feld aktiv ist, Instanz wechseln
3. Pruefen ob Input-Feld "haengen bleibt" oder Kategorien korrekt aktualisiert werden

Der Code hat bereits einen Guard in `_start_inline_rename()`:
```python
if self._rename_edit is not None:
    return  # Already renaming
```

Aber `set_categories()` prueft NICHT ob `_rename_edit` aktiv ist bevor es die Chips loescht. Dies koennte zu Problemen fuehren.

## Ergebnis

**STATUS**: KEIN BUG IM VIDEO - Weitere Tests mit spezifischen Szenarien noetig

