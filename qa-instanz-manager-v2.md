# QA Report v2: Instanz-Manager Backend-Implementierung

**Datum:** 2026-02-19  
**Feature:** Instance Manager Dialog + Create Instance Wizard (Backend)  
**Vorgaenger-Report:** qa-instanz-manager.md  
**Status:** READY FOR COMMIT

---

## Zusammenfassung

| Bereich | Status |
|---------|--------|
| instance_manager.py (4 neue Methoden) | VOLLSTAENDIG |
| instance_manager_dialog.py (3 Stubs gefuellt) | VOLLSTAENDIG |
| instance_wizard.py (2 Stubs + _on_create) | VOLLSTAENDIG |
| i18n (6 Sprachen) | VOLLSTAENDIG |
| Urspruengliche 5 Findings | 5/5 GEFIXT |

**Gesamturteil:** Alle Backend-Implementierungen sind vollstaendig und entsprechen der Feature-Spec. Die 5 Findings aus dem ersten QA-Report wurden alle behoben.

---

## Status der urspruenglichen 5 Findings

### [HIGH-001] _on_rename ist Stub - GEFIXT

- **Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/widgets/instance_manager_dialog.py:332-362`
- **Status:** VOLLSTAENDIG IMPLEMENTIERT
- **Implementierung:**
  - QInputDialog zum Eingeben des neuen Namens
  - Duplikat-Pruefung mit Warnung
  - Aufruf von `self._im.rename_instance(name, new_name)`
  - Refresh der Liste nach erfolgreichem Umbenennen

### [HIGH-002] _on_delete ist Stub - GEFIXT

- **Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/widgets/instance_manager_dialog.py:364-394`
- **Status:** VOLLSTAENDIG IMPLEMENTIERT
- **Implementierung:**
  - Aufruf von `self._im.get_objects_for_deletion(name)` fuer Dateiliste
  - Aufbau einer detaillierten Nachricht mit Pfaden und Groessen
  - QMessageBox.warning mit Yes/No
  - `_format_size()` Hilfsmethode fuer lesbare Groessenanzeige (B/KB/MB/GB)

### [HIGH-003] _on_explore ist Stub - GEFIXT

- **Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/widgets/instance_manager_dialog.py:415-427`
- **Status:** VOLLSTAENDIG IMPLEMENTIERT
- **Implementierung:**
  - `QDesktopServices.openUrl(QUrl.fromLocalFile(path))`
  - Unterstuetzung fuer "location", "base", "game" Pfadtypen
  - Pruefung auf leeren Pfad oder Unicode-Dash ("\u2014")

### [HIGH-004] VariantsPage nicht implementiert - GEFIXT

- **Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/widgets/instance_wizard.py:660-689`
- **Status:** VOLLSTAENDIG IMPLEMENTIERT
- **Implementierung:**
  - `GAME_VARIANTS` Dictionary mit Skyrim und Fallout Varianten
  - `_populate_variants()` erstellt QRadioButtons dynamisch
  - `_has_variants()` prueft ob Spiel Varianten hat
  - Sauberes Loeschen bestehender Buttons via `deleteLater()`

### [MEDIUM-001] Instanz-Typ hardcoded - GEFIXT

- **Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/widgets/instance_manager_dialog.py:306-308`
- **Status:** VOLLSTAENDIG IMPLEMENTIERT
- **Implementierung:**
  - Aufruf von `self._im.get_instance_type(name)`
  - Dynamischer tr()-Aufruf: `tr(f"instance.type_{inst_type}")`

---

## Neue Backend-Methoden in instance_manager.py

### 1. rename_instance() - Zeile 147-172

```python
def rename_instance(self, old_name: str, new_name: str) -> bool:
```

| Aspekt | Status |
|--------|--------|
| Pfad-Validierung | PASS - Prueft `old_dir.is_dir()` und `new_dir.exists()` |
| Error Handling | PASS - OSError wird gefangen, gibt False zurueck |
| .current Update | PASS - Aktualisiert wenn umbenannte Instanz aktiv war |
| Return Value | PASS - bool fuer Erfolg/Misserfolg |

### 2. get_objects_for_deletion() - Zeile 205-233

```python
def get_objects_for_deletion(self, name: str) -> list[tuple[str, int]]:
```

| Aspekt | Status |
|--------|--------|
| Subdir-Iteration | PASS - Iteriert ueber _SUBDIRS |
| Groessenberechnung | PASS - `sum(f.stat().st_size for f in sub_path.rglob("*") if f.is_file())` |
| INI-Datei | PASS - Fuegt .anvil.ini zur Liste hinzu |
| Nicht existierende Instanz | PASS - Gibt leere Liste zurueck |

### 3. is_portable() - Zeile 237-254

```python
def is_portable(self, name: str) -> bool:
```

| Aspekt | Status |
|--------|--------|
| INI-Lesen | PASS - Liest aus "General/portable" |
| QSettings Verwendung | PASS - Korrekte Gruppen-Handhabung |
| Default-Wert | PASS - False wenn nicht gesetzt |
| Fehlende INI | PASS - Gibt False zurueck |

### 4. get_instance_type() - Zeile 256-265

```python
def get_instance_type(self, name: str) -> str:
```

| Aspekt | Status |
|--------|--------|
| Delegierung | PASS - Ruft is_portable() auf |
| Return Values | PASS - "portable" oder "global" |

---

## Erweiterungen create_instance()

Die `create_instance()` Methode wurde um folgende Parameter erweitert (Zeile 80-92):

- `portable: bool = False`
- `local_inis: bool = False`
- `local_saves: bool = False`
- `auto_archive: bool = False`
- `mods_path: str | None = None`
- `downloads_path: str | None = None`
- `overwrite_path: str | None = None`

Diese werden an `_write_ini()` durchgereicht und dort in die .anvil.ini geschrieben:
- `[General] portable = true/false`
- `[Profile] local_inis, local_saves, auto_archive`
- `[Paths] mods_directory, downloads_directory, overwrite_directory`

---

## Wizard _on_create() Implementierung

- **Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/widgets/instance_wizard.py:533-596`
- **Status:** VOLLSTAENDIG

| Aspekt | Status |
|--------|--------|
| Portable-Flag auslesen | PASS - `self._type_portable.isChecked()` |
| Profile-Optionen auslesen | PASS - local_inis, local_saves, auto_archive |
| Custom Paths (wenn advanced) | PASS - Nur wenn Checkbox aktiv und Feld nicht leer |
| create_instance() Aufruf | PASS - Alle Parameter werden uebergeben |
| Error Handling | PASS - try/except mit QMessageBox.critical |
| Erste Instanz auto-select | PASS - `set_current_instance()` wenn einzige |
| Skip-Intro speichern | PASS - QSettings bei Checkbox aktiv |

---

## i18n Status

### Neue Keys in allen 6 Sprachen vorhanden

**instance.* Namespace (2 neue Keys):**
- `instance.delete_confirm` - Mit {name} Placeholder
- `instance.delete_total` - Mit {size} Placeholder

**wizard.* Namespace (alle Keys aus v1 plus):**
- Alle 53 Keys vollstaendig in de, en, es, fr, it, pt

### Verifizierung

| Sprache | instance.delete_confirm | instance.delete_total | Status |
|---------|-------------------------|----------------------|--------|
| de.json | "Instanz \"{name}\" wirklich loeschen?..." | "Gesamt: {size}" | PASS |
| en.json | "Really delete instance \"{name}\"?..." | "Total: {size}" | PASS |
| es.json | "Eliminar realmente la instancia..." | "Total: {size}" | PASS |
| fr.json | "Voulez-vous vraiment supprimer..." | "Total : {size}" | PASS |
| it.json | "Eliminare davvero l'istanza..." | "Totale: {size}" | PASS |
| pt.json | "Eliminar realmente a instancia..." | "Total: {size}" | PASS |

---

## Code-Qualitaet Pruefung

### Checkliste

| Kriterium | Status | Notiz |
|-----------|--------|-------|
| Keine UnboundLocalError moeglich | PASS | Alle Variablen vor Verwendung initialisiert |
| Alle Widgets als self._widget | PASS | Konsistent in beiden Dialogen |
| Signal-Verbindungen korrekt | PASS | Alle Buttons verbunden |
| Error Handling vorhanden | PASS | try/except in _on_create, _on_delete |
| Keine hardcoded Pfade | PASS | Alle Pfade ueber InstanceManager |
| tr() fuer alle sichtbaren Strings | PASS | Neue delete_confirm/delete_total mit tr() |
| Parent-Hierarchie korrekt | PASS | QSplitter und QStackedWidget als Container |
| setMenuRole(NoRole) | N/A | Kein Menu in diesen Dialogen |
| Kein toter Code / Debug-Prints | PASS | Kein print(), kein auskommentierter Code |
| Cover-Bilder und Icons NICHT angefasst | PASS | Nur Code-Dateien geaendert |

### Potenzielle Probleme

#### [ZU PRUEFEN] _on_switch setzt current_instance nicht

- **Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/widgets/instance_manager_dialog.py:407-413`
- **Beobachtung:** `_on_switch()` setzt nur `self.switched_to = name` und ruft `accept()` auf
- **Erwartung:** Sollte auch `self._im.set_current_instance(name)` aufrufen?
- **Bewertung:** KEIN BUG - Die mainwindow.py ist verantwortlich fuer den eigentlichen Wechsel inkl. App-Restart. Der Dialog kommuniziert nur welche Instanz gewaehlt wurde.

#### [LOW] QSizePolicy Import ungenutzt

- **Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/widgets/instance_manager_dialog.py:10`
- **Problem:** `QSizePolicy` wird importiert aber nicht verwendet
- **Severity:** LOW - Kein funktionales Problem

#### [LOW] GAME_VARIANTS Keys lowercase

- **Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/widgets/instance_wizard.py:58-64`
- **Beobachtung:** Keys wie "skyrimse", "skyrimvr" muessen zum GameShortName passen
- **Verwendung:** `short.lower() in GAME_VARIANTS` (Zeile 673)
- **Status:** OK - .lower() wird verwendet, funktioniert korrekt

---

## MO2-Vergleich (Update)

| Aspekt | MO2 | Anvil | Unterschied |
|--------|-----|-------|-------------|
| Loesch-Dialog | Mit Dateiliste + Groessen | Mit Dateiliste + Groessen | JETZT GLEICH |
| Portable Detection | INI im App-Ordner | "portable" Flag in INI | Unterschiedlich aber funktional |
| Game Variants | Automatische Erkennung | Dictionary-basiert | Unterschiedlich aber erweiterbar |
| Rename | Ordner umbenennen | Ordner umbenennen | GLEICH |
| Explore-Buttons | xdg-open | QDesktopServices | Plattform-agnostisch besser |

---

## Acceptance Criteria

| Kriterium | Status |
|-----------|--------|
| Rename funktioniert fuer inaktive Instanzen | PASS |
| Delete zeigt Dateiliste mit Groessen | PASS |
| Explore-Buttons oeffnen Dateimanager | PASS |
| VariantsPage wird fuer Skyrim/Fallout angezeigt | PASS |
| Instanz-Typ (Global/Portable) korrekt angezeigt | PASS |
| ProfilePage-Werte werden gespeichert | PASS |
| PathsPage-Werte werden gespeichert (wenn advanced) | PASS |
| Alle Strings uebersetzt (6 Sprachen) | PASS |

---

## Ergebnis

**READY FOR COMMIT**

Alle 5 Findings aus dem ersten QA-Report wurden erfolgreich behoben. Die Backend-Implementierung ist vollstaendig und entspricht der Feature-Spec. Die neuen Methoden in `instance_manager.py` sind sauber implementiert mit korrektem Error-Handling. Die i18n-Keys sind in allen 6 Sprachen vorhanden.

### Minor Issues (optional zu fixen):
1. Ungenutzter `QSizePolicy` Import in instance_manager_dialog.py
