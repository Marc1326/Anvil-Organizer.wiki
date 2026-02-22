## Agent 1: Overlay-Bug Reproduktion

Status: **nicht ausführbar in dieser Laufumgebung** (GUI-Live-Test blockiert).

Ausgeführt:

- `python -m anvil` gestartet wie angefordert -> Fehler in `/tmp/anvil-debug.log`:
  - `No module named anvil.__main__`
- Fallback `python main.py` -> Fehler:
  - `ModuleNotFoundError: No module named 'PySide6'`

Zusätzlich geprüft:

- `DISPLAY=:0` gesetzt.
- `xdotool`, `scrot`, `import` (ImageMagick), `gnome-screenshot`, `xwd`, `maim` sind nicht installiert.
- Kein laufender Anvil-Prozess vorhanden, den ich übernehmen könnte.

Folge:

- Die Schritte "Cyberpunk öffnen / TestBug anlegen / Overlay visuell prüfen / Screenshots" konnten hier nicht direkt reproduziert werden.

## Agent 2: Kategorie-Eingabe Bug Reproduktion

Status: **Live-Repro blockiert**, aber Eingabe-Flow belegbar analysiert.

Direkter Command aus Auftrag:

- `python -c "import anvil.widgets.filter_panel as fp ..."` -> scheitert sofort mit `ModuleNotFoundError: No module named 'PySide6'`.

Codepfad (belegt):

- Enter im Feld triggert `FilterPanel._confirm_add()` (`anvil/widgets/filter_panel.py:348`).
- Dort: `name = self._cat_add_edit.text().strip()` und bei nicht leer `self.category_add_requested.emit(name)` (`anvil/widgets/filter_panel.py:353`).
- Signal ist mit `MainWindow._on_category_add()` verbunden (`anvil/mainwindow.py:155`).
- `_on_category_add()` ruft `self._category_manager.add_category(name)` und danach immer `self._filter_panel.set_categories(...)` (`anvil/mainwindow.py:477`, `anvil/mainwindow.py:478`).

Wichtige Beobachtung:

- `CategoryManager.add_category()` liefert `0`, wenn Name bereits existiert (`anvil/core/categories.py:166`, `anvil/core/categories.py:168`).
- `_on_category_add()` ignoriert den Return-Wert und zeigt trotzdem "created"-Statusmeldung.
- Das kann im UI als "Text übernommen/Enter gedrückt, aber nichts passiert" wirken, obwohl der Add-Versuch technisch ausgeführt wurde.

## Agent 3: Systemweite Kategorien Bug Reproduktion

Status: **Dateisystem-Check erfolgreich**.

Befund aus `categories.json` je Instanz:

- `Cyberpunk 2077/categories.json` enthält u.a. `TestKategorie` (ID 18) und `test` (ID 19).
- `Fallout 4/categories.json` enthält **nicht** `TestKategorie`; dort endet die Liste bei `test` (ID 18).
- Weitere Instanzen haben jeweils eigene, teils abweichende Inhalte (z.B. `Red Dead Redemption 2` mit `Waffen1`, `Test`).

Hashes:

- Baldur's Gate 3: `ee13dce00119...`
- Cyberpunk 2077: `09dbe357283e...`
- Fallout 4: `ee13dce00119...`
- Red Dead Redemption 2: `debf2eaea072...`
- The Witcher 3: Wild Hunt: `a4d24dbd948a...`

`diff` Cyberpunk vs Fallout 4 zeigt konkret nur den CP2077-spezifischen Zusatz (`TestKategorie`) als Differenz.

Ergebnis Agent 3:

- Auf Dateisystemebene sind Kategorien **instanzlokal gespeichert**; ein persistenter "systemweit gleiche Kategorien"-Bug ist damit nicht belegt.
- Falls im UI trotzdem fremde Kategorien erscheinen, ist es eher ein Refresh-/UI-State-Problem als Speicherlayout.

## Agent 4: set_categories() Call-Trace

Status: **Runtime-Trace nicht ausführbar** (gleicher Qt-Blocker).

Exakt ausgeführter Trace-Start aus Auftrag:

- `python -c "... from anvil.widgets.filter_panel import FilterPanel ..." 2>&1 | tee /tmp/anvil-trace.log`
- Ergebnis in `/tmp/anvil-trace.log`:
  - `ModuleNotFoundError: No module named 'PySide6'`

Statische Call-Chain (belegt):

- `MainWindow._on_category_add()` -> `set_categories(...)` (`anvil/mainwindow.py:478`)
- `MainWindow._on_category_rename()` -> `set_categories(...)` (`anvil/mainwindow.py:486`)
- `MainWindow._on_category_delete()` -> `set_categories(...)` (`anvil/mainwindow.py:502`)
- `MainWindow.switch_instance()` (Standardpfad) -> `set_categories(...)` + `reset_all()` (`anvil/mainwindow.py:792`, `anvil/mainwindow.py:793`)

## Root Cause (basierend auf Live-Tests)

1. Harte Test-Umgebungsursache:
- In dieser Session fehlt `PySide6`; daher keine GUI-Live-Reproduktion/Tracing möglich.
- Zusätzlich kein Internetzugriff zum Installieren (`pip install -r requirements.txt` scheitert mit DNS/Index-Fehlern).

2. Wahrscheinliche funktionale Ursache für Ghost/Overlay (Codefluss + Symptom passend):
- `set_categories()` entfernt Kategoriechips mit `removeWidget` + `setParent(None)` + `deleteLater()` (`anvil/widgets/filter_panel.py:219-221`).
- Gleichzeitig existiert ein Inline-Rename-Overlay als `QLineEdit` **als Child des Chips** (`anvil/widgets/filter_panel.py:375`), das ebenfalls mit `deleteLater()` abgeräumt wird.
- Wenn `set_categories()` während/kurz nach Inline-Rename oder Add-Interaktion feuert, kann durch asynchrones `deleteLater()` temporär verwaiste/überlagerte UI entstehen (Ghost-Eindruck), bis Eventloop sauber drainiert ist.

3. Kategorie-Eingabe-Symptom (separat):
- Doppelte Namen werden in `add_category()` abgewiesen, aber der UI-Handler behandelt den Rückgabewert nicht.
- Das kann als "Enter funktioniert nicht" wahrgenommen werden.

## Empfohlener Fix-Plan

1. Runtime zuerst stabilisieren:
- Testumgebung mit funktionierendem `PySide6` sicherstellen (lokale venv oder System-Python mit Qt).
- Danach denselben 4-Agenten-Live-Lauf erneut durchführen (inkl. Screenshots).

2. Overlay-Ghosting gezielt entschärfen:
- In `set_categories()` vor dem Chip-Rebuild aktive Inline-Editoren (`_rename_edit`, ggf. Add-Edit) explizit schließen/sofort entfernen.
- Beim Entfernen von Chips konsistentes Cleanup: keine halb-offenen Overlay-Children zwischen Parent-Wechsel und Delete.
- Nach Rebuild explizites Layout-Reflow (`invalidate/activate/updateGeometry`) zentral und einmalig.

3. Kategorie-Add UX korrigieren:
- Rückgabewert von `add_category()` prüfen; bei `0` klare Meldung "Kategorie existiert bereits" statt "created".

4. Verifikation nach Fix:
- Repro-Skript: Kategorie add/delete mehrfach, schneller Instanzwechsel CP2077 <-> Fallout 4, Rename während Refresh.
- Check: keine doppelten/überlagerten Chip-Widgets, keine fremden Instanzkategorien im UI.
