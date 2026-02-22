# Fix-Plan: FilterPanel Bugs

**Datum:** 2026-02-20
**Status:** BEREIT ZUR IMPLEMENTIERUNG
**QA-Beweis:** Video Frame 15-19 zeigt Overlay-Ghost

---

## Zusammenfassung

| Bug | Datei | Fix |
|-----|-------|-----|
| 1 - Overlay-Ghost | filter_panel.py:212-223 | `chip.hide()` + `processEvents()` entfernen |
| 2 - Duplikate ignoriert | mainwindow.py:473-479 | Return-Wert prüfen |
| 3 - BG3 ohne Kategorien | mainwindow.py:~770 | Kategorien VOR BG3-Split laden |

---

## Bug 1: Overlay-Ghost bei Kategorie-Erstellen

### Root Cause

`deleteLater()` ist asynchron. Das Paint-Event zeichnet alte + neue Chips bevor die alten tatsächlich gelöscht werden. `processEvents()` macht es schlimmer, da es Paint-Events während des Löschvorgangs triggert.

### Aktueller Code

**Datei:** `anvil/widgets/filter_panel.py:212-223`

```python
def set_categories(self, categories: list[dict]) -> None:
    """Populate category chips from a list of ``{'id': int, 'name': str}``."""
    for chip in self._cat_chips:
        try:
            chip.toggled.disconnect(self._on_changed)
        except (RuntimeError, TypeError):
            pass
        self._cat_flow.removeWidget(chip)
        chip.setParent(None)
        chip.deleteLater()          # ← ASYNCHRON
    self._cat_chips.clear()
    QApplication.processEvents()    # ← MACHT ES SCHLIMMER
```

### Vorgeschlagener Fix

```diff
 def set_categories(self, categories: list[dict]) -> None:
     """Populate category chips from a list of ``{'id': int, 'name': str}``."""
+    # Sicherheits-Check: Laufendes Rename/Add abbrechen
+    if self._rename_edit is not None:
+        self._rename_edit.hide()
+        self._rename_edit.deleteLater()
+        self._rename_edit = None
+        self._rename_chip = None
+        self._rename_confirmed = False
+
     for chip in self._cat_chips:
         try:
             chip.toggled.disconnect(self._on_changed)
         except (RuntimeError, TypeError):
             pass
+        chip.hide()                 # ← SOFORT verstecken
         self._cat_flow.removeWidget(chip)
         chip.setParent(None)
         chip.deleteLater()
     self._cat_chips.clear()
-    QApplication.processEvents()   # ← ENTFERNEN
```

### Begründung

1. `chip.hide()` macht den Chip **sofort** unsichtbar
2. `deleteLater()` wird im nächsten Event-Loop ausgeführt
3. Paint-Event sieht nur noch die **neuen** Chips
4. `processEvents()` entfernt - es triggert Paint während Löschung
5. `_rename_edit` Check verhindert hängende Inline-Inputs

---

## Bug 2: Kategorie-Eingabe ignoriert Duplikate

### Root Cause

`_on_category_add()` prüft den Return-Wert von `add_category()` nicht. Bei Duplikat gibt `add_category()` 0 zurück, aber das wird ignoriert.

### Aktueller Code

**Datei:** `anvil/mainwindow.py:473-479`

```python
def _on_category_add(self, name: str) -> None:
    """Inline add: create a new category and refresh chips."""
    if not self._current_instance_path:
        return
    self._category_manager.add_category(name)  # ← Return ignoriert!
    self._filter_panel.set_categories(self._category_manager.all_categories())
    self.statusBar().showMessage(tr("status.category_created", name=name), 3000)
```

### Vorgeschlagener Fix

```diff
 def _on_category_add(self, name: str) -> None:
     """Inline add: create a new category and refresh chips."""
     if not self._current_instance_path:
         return
-    self._category_manager.add_category(name)
+    cat_id = self._category_manager.add_category(name)
+    if cat_id == 0:
+        # Kategorie existiert bereits
+        self.statusBar().showMessage(
+            tr("status.category_exists", name=name), 3000
+        )
+        return
     self._filter_panel.set_categories(self._category_manager.all_categories())
     self.statusBar().showMessage(tr("status.category_created", name=name), 3000)
```

### Zusätzlich: Übersetzung hinzufügen

**Datei:** `anvil/i18n/de.json` (und andere Sprachen)

```json
"status.category_exists": "Kategorie '{name}' existiert bereits"
```

### Begründung

- `add_category()` gibt bereits 0 bei Duplikaten zurück (categories.py:166-169)
- User bekommt Feedback statt stiller Nicht-Aktion

---

## Bug 3: BG3 überspringt set_categories()

### Root Cause

In `mainwindow.py:777` steht ein `return` das den Standard-Pfad überspringt. Kategorien werden nur im Standard-Pfad geladen, nicht im BG3-Pfad.

### Aktueller Code

**Datei:** `anvil/mainwindow.py:770-793`

```python
# ── BG3-specific path ─────────────────────────────────────
if short_name == "baldursgate3":
    self._apply_bg3_instance(instance_name, data, plugin, game_path)
    self._status_bar.update_instance(game_name, short_name, store)
    self._restore_ui_state()
    return  # ← PROBLEM: Kategorien werden nie geladen!

# ── Standard path (non-BG3) ──────────────────────────────
# ...
self._category_manager.load(instance_path)
# ...
self._filter_panel.set_categories(self._category_manager.all_categories())
```

### Vorgeschlagener Fix

Kategorien IMMER laden, VOR dem BG3/Standard-Split:

```diff
+# Load categories for ALL games (vor dem BG3-Split)
+self._category_manager.load(instance_path)
+self._filter_panel.set_categories(self._category_manager.all_categories())
+self._filter_panel.reset_all()
+
 # ── BG3-specific path ─────────────────────────────────────
 if short_name == "baldursgate3":
     self._apply_bg3_instance(instance_name, data, plugin, game_path)
     self._status_bar.update_instance(game_name, short_name, store)
     self._restore_ui_state()
     return

 # ── Standard path (non-BG3) ──────────────────────────────
-self._category_manager.load(instance_path)
 # ...
-self._filter_panel.set_categories(self._category_manager.all_categories())
```

### Begründung

- BG3 ist ein Spiel wie jedes andere
- Kategorien sollten für ALLE Games funktionieren
- Code wird nicht dupliziert

---

## Implementierungs-Reihenfolge

1. **Bug 1** - Overlay-Ghost (CRITICAL)
   - filter_panel.py ändern
   - Testen: Kategorie erstellen → kein Overlay

2. **Bug 2** - Duplikate (MEDIUM)
   - mainwindow.py ändern
   - Übersetzung hinzufügen
   - Testen: Doppelten Namen eingeben → Meldung

3. **Bug 3** - BG3 Kategorien (HIGH)
   - mainwindow.py ändern
   - Testen: Zu BG3 wechseln → Kategorien laden

---

## Test-Protokoll nach Fix

```
[ ] Bug 1: Kategorie "Test" erstellen → KEIN Overlay
[ ] Bug 1: Kategorie umbenennen → KEIN Overlay
[ ] Bug 1: Schnell 5x Kategorie erstellen → KEIN Overlay
[ ] Bug 2: Existierende Kategorie nochmal erstellen → Meldung "existiert bereits"
[ ] Bug 3: Von Cyberpunk zu BG3 wechseln → Kategorien werden geladen
[ ] Bug 3: Von BG3 zu Fallout wechseln → Kategorien werden korrekt aktualisiert
```

---

**BEREIT ZUR IMPLEMENTIERUNG. Warte auf GO.**
