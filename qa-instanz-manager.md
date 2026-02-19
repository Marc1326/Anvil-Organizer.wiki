# QA Report: Instanz-Manager

**Datum:** 2026-02-19  
**Feature:** Instance Manager Dialog + Create Instance Wizard  
**Status:** NEEDS FIXES

---

## Zusammenfassung

| Bereich | Status |
|---------|--------|
| InstanceManagerDialog | Teilweise implementiert |
| CreateInstanceWizard | Teilweise implementiert |
| i18n (6 Sprachen) | VOLLSTAENDIG |
| Code-Qualitaet | Gut mit Anmerkungen |

**Gesamturteil:** Die Grundstruktur ist vorhanden und das UI entspricht weitgehend der Spec. Es fehlen jedoch mehrere Backend-Implementierungen (mit `pass` oder Stub-Kommentaren markiert) sowie einige Features aus der Spec.

---

## Feature-Checkliste

### InstanceManagerDialog

| Feature | Spec | Implementiert | Status |
|---------|------|---------------|--------|
| QSplitter Layout | Ja | Ja | PASS |
| Filter QLineEdit | Ja | Ja | PASS |
| QListView + QStandardItemModel | Ja | Ja | PASS |
| QSortFilterProxyModel | Ja | Ja | PASS |
| Aktive Instanz markiert (Bullet) | Ja | Ja | PASS |
| Game-Icons vor Instanznamen | Ja | Ja | PASS |
| Details-Panel rechts | Ja | Ja | PASS |
| Name editierbar (inaktive) | Ja | Teilweise* | MEDIUM |
| Typ-Anzeige (Global/Portable) | Ja | Hardcoded "Global" | MEDIUM |
| Location + Explore Button | Ja | UI vorhanden, Action Stub | MEDIUM |
| Base Directory + Explore | Ja | UI vorhanden, Action Stub | MEDIUM |
| Game Name | Ja | Ja | PASS |
| Game Location + Explore | Ja | UI vorhanden, Action Stub | MEDIUM |
| Button: Neue Instanz | Ja | Ja | PASS |
| Button: Umbenennen | Ja | Stub (`pass`) | FAIL |
| Button: Loeschen | Ja | Stub (`pass`) | FAIL |
| Button: Wechseln | Ja | Ja | PASS |
| Button: OK/Schliessen | Ja | Ja | PASS |
| Loesch-Dialog mit Dateiliste | Ja | Nicht implementiert | FAIL |
| Geometrie speichern | Ja | Ja | PASS |
| Splitter-State speichern | Ja | Ja | PASS |

*Name-Edit ist ReadOnly gesetzt, aber die Logik zum tatsaechlichen Umbenennen fehlt.

### CreateInstanceWizard

| Feature | Spec | Implementiert | Status |
|---------|------|---------------|--------|
| QStackedWidget (nicht QWizard) | Ja | Ja | PASS |
| Page 1: IntroPage | Ja | Ja | PASS |
| Page 2: TypePage (Global/Portable) | Ja | Ja | PASS |
| Page 3: GamePage mit Filter | Ja | Ja | PASS |
| Page 4: VariantsPage | Ja | Stub (leer) | FAIL |
| Page 5: NamePage mit Validierung | Ja | Ja | PASS |
| Page 6: ProfilePage | Ja | Ja | PASS |
| Page 7: PathsPage | Ja | Ja | PASS |
| Page 8: ConfirmationPage | Ja | Ja | PASS |
| Skip-Intro Checkbox | Ja | Ja | PASS |
| Skip-Intro in Settings | Ja | Ja | PASS |
| Variants ueberspringen wenn keine | Ja | Ja (stub _has_variants) | PASS |
| Duplikat-Warnung bei Name | Ja | Ja | PASS |
| Pfad-Preview | Ja | Ja | PASS |
| Instanz erstellen | Ja | Ja | PASS |
| App-Neustart nach Erstellung | Nein* | Nein | TODO |
| Geometrie speichern | Ja | Ja | PASS |

*Die Spec erwaehnt App-Neustart, der Wizard setzt aber nur `created_instance` und der Dialog-Caller ist verantwortlich.

### Core-Erweiterungen (instance_manager.py)

| Methode | Spec | Implementiert | Status |
|---------|------|---------------|--------|
| make_unique_name() | Ja | ZU PRUEFEN | - |
| rename_instance() | Ja | ZU PRUEFEN | - |
| get_objects_for_deletion() | Ja | ZU PRUEFEN | - |
| is_portable() | Ja | ZU PRUEFEN | - |
| get_instance_type() | Ja | ZU PRUEFEN | - |

**Hinweis:** Die Core-Datei `instance_manager.py` wurde nicht explizit angefordert zu pruefen, daher ist unklar ob diese Methoden existieren.

---

## Gefundene Probleme

### KRITISCH

Keine kritischen Bugs gefunden.

### HOCH

#### [HIGH-001] _on_rename ist Stub
- **Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/widgets/instance_manager_dialog.py:331-333`
- **Problem:** Die Methode `_on_rename()` besteht nur aus `pass` - keine Implementierung
- **Fix:** Implementierung mit InputDialog zum Umbenennen inaktiver Instanzen

#### [HIGH-002] _on_delete ist Stub
- **Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/widgets/instance_manager_dialog.py:335-337`
- **Problem:** Die Methode `_on_delete()` besteht nur aus `pass` - keine Implementierung
- **Fix:** Implementierung mit Loesch-Dialog laut Spec (mit Dateiliste und Groessen)

#### [HIGH-003] _on_explore ist Stub
- **Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/widgets/instance_manager_dialog.py:347-349`
- **Problem:** Die Methode `_on_explore()` besteht nur aus `pass` - Explore-Buttons funktionieren nicht
- **Fix:** `QDesktopServices.openUrl(QUrl.fromLocalFile(path))` fuer jeden Pfadtyp

#### [HIGH-004] VariantsPage nicht implementiert
- **Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/widgets/instance_wizard.py:623-635`
- **Problem:** `_populate_variants()` ist leer, `_has_variants()` gibt immer False zurueck
- **Fix:** Game-Varianten-Erkennung implementieren (Skyrim SE/VR/LE, Fallout 4/VR)

### MITTEL

#### [MEDIUM-001] Instanz-Typ hardcoded
- **Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/widgets/instance_manager_dialog.py:307`
- **Problem:** `self._type_label.setText(tr("instance.type_global"))` - immer "Global"
- **Fix:** `instance_manager.get_instance_type(name)` aufrufen

#### [MEDIUM-002] Keine Portable-Instanz-Unterstuetzung
- **Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/widgets/instance_wizard.py`
- **Problem:** TypePage existiert, aber die Auswahl wird bei `_on_create()` ignoriert
- **Fix:** Portable-Logik im Backend implementieren

#### [MEDIUM-003] Name-Edit ReadOnly ohne Rename-Logik
- **Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/widgets/instance_manager_dialog.py:303-304`
- **Problem:** `setReadOnly()` wird gesetzt, aber `editingFinished` Signal ist nicht verbunden
- **Fix:** Signal-Verbindung und Rename-Logik hinzufuegen

### GERING

#### [LOW-001] ProfilePage: Auto-Archive Option
- **Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/widgets/instance_wizard.py:346-352`
- **Problem:** `_auto_archive_cb` existiert, wird aber bei Erstellung nicht verwendet
- **Fix:** Wert an `create_instance()` weitergeben

#### [LOW-002] PathsPage Werte nicht verwendet
- **Datei:** `/home/mob/Projekte/Anvil Organizer/anvil/widgets/instance_wizard.py:372-382`
- **Problem:** `_mods_path_edit`, `_downloads_path_edit`, `_overwrite_path_edit` existieren aber werden nicht ausgelesen
- **Fix:** Bei `_on_create()` die Werte an den InstanceManager uebergeben

---

## i18n Status

### Uebersicht

| Sprache | instance.* Keys | wizard.* Keys | Status |
|---------|-----------------|---------------|--------|
| de.json | 19/19 | 53/53 | VOLLSTAENDIG |
| en.json | 19/19 | 53/53 | VOLLSTAENDIG |
| es.json | 19/19 | 53/53 | VOLLSTAENDIG |
| fr.json | 19/19 | 53/53 | VOLLSTAENDIG |
| it.json | 19/19 | 53/53 | VOLLSTAENDIG |
| pt.json | 19/19 | 53/53 | VOLLSTAENDIG |

### Verwendete Keys

**instance.* Namespace (InstanceManagerDialog):**
- `instance.manager_title`
- `instance.welcome_hint`
- `instance.filter_placeholder`
- `instance.details_header`
- `instance.label_name`
- `instance.label_type`
- `instance.label_location`
- `instance.label_base`
- `instance.label_game`
- `instance.label_game_path`
- `instance.type_global`
- `instance.type_portable`
- `instance.explore_location`
- `instance.explore_base`
- `instance.explore_game`
- `instance.btn_new`
- `instance.btn_rename`
- `instance.btn_delete`
- `instance.btn_switch`

**wizard.* Namespace (CreateInstanceWizard):**
- Alle 53 Keys vorhanden in allen 6 Sprachen

**Zusaetzlich verwendete Keys:**
- `button.ok`
- `button.cancel`
- `error.install_failed_title`

---

## Code-Qualitaet

### Positiv

1. **Saubere Struktur:** Klare Trennung von UI-Setup und Business-Logik
2. **Konsistente Benennung:** `_on_*` fuer Slots, `_*` fuer private Methoden
3. **Type Hints:** Verwendung von `str | None` und anderen Type Hints
4. **Dokumentation:** Docstrings fuer alle Methoden
5. **Qt Best Practices:** 
   - Widgets als `self._widget` gespeichert (kein GC-Problem)
   - QSettings fuer Geometrie-Persistenz
   - Proper Parent-Hierarchie durch QSplitter/QWidget
6. **i18n:** Alle sichtbaren Strings mit `tr()` versehen

### Verbesserungswuerdig

1. **Stub-Methoden:** Mehrere `pass`-only Methoden sollten NotImplementedError werfen
2. **Magic Strings:** Einige Styles inline statt in separater Datei
3. **Kein Error Handling:** Bei `_on_create()` nur ein generisches `except Exception`

---

## Checkliste aus der Spec

| Kriterium | Status |
|-----------|--------|
| Keine UnboundLocalError moeglich | PASS |
| Alle Widgets als self._widget | PASS |
| Signal-Verbindungen korrekt | PASS |
| Error Handling vorhanden | TEILWEISE |
| Keine hardcoded Pfade | PASS |
| tr() fuer alle sichtbaren Strings | PASS |
| Parent-Hierarchie korrekt | PASS |
| setMenuRole(NoRole) | N/A (kein Menu) |
| Kein toter Code / Debug-Prints | PASS |
| Cover-Bilder und Icons NICHT angefasst | PASS |

---

## MO2-Vergleich

| Aspekt | MO2 | Anvil | Unterschied |
|--------|-----|-------|-------------|
| Wizard-Typ | QDialog + QStackedWidget | QDialog + QStackedWidget | Gleich |
| Splitter | QSplitter | QSplitter | Gleich |
| Loesch-Dialog | Mit Dateiliste + Groessen | Nicht implementiert | Fehlt |
| Portable Detection | INI im App-Ordner | Nicht implementiert | Fehlt |
| Game Variants | Automatische Erkennung | Stub | Fehlt |
| App-Neustart | Ja, nach Wechsel | Im Caller | Korrekt delegiert |

---

## Empfehlungen

### Prioritaet 1 (Blocker fuer Release)
1. `_on_delete()` mit Loesch-Dialog implementieren
2. `_on_rename()` implementieren
3. `_on_explore()` implementieren

### Prioritaet 2 (Wichtig)
1. Instanz-Typ korrekt auslesen (nicht hardcoded "Global")
2. Portable-Instanz-Unterstuetzung im Backend
3. Game-Variants-Erkennung fuer Skyrim/Fallout

### Prioritaet 3 (Nice-to-have)
1. ProfilePage-Werte an Backend weitergeben
2. PathsPage-Werte an Backend weitergeben
3. Besseres Error Handling mit spezifischen Exceptions

---

## Ergebnis

**NEEDS FIXES**

Die UI-Struktur ist solide und entspricht der MO2-Referenz. Alle i18n-Keys sind vorhanden. Es fehlen jedoch mehrere Backend-Implementierungen die als Stubs markiert sind. Die wichtigsten fehlenden Features sind:
- Rename-Funktion
- Delete-Dialog mit Dateiliste
- Explore-Buttons
- Game-Variants-Erkennung

Nach Implementierung dieser Features ist das Modul release-ready.
