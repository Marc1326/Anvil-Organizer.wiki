# QA Report -- Profil-Dialog Eingabefeld Bug

**Datum:** 2026-02-19  
**Status:** BUG CONFIRMED  
**Severity:** MEDIUM  
**Komponente:** `anvil/widgets/profile_bar.py`

---

## Problem-Beschreibung

Das Inline-Eingabefeld fuer neue Profile (und Rename) schliesst sich NICHT korrekt, wenn der User ausserhalb des Eingabefelds klickt. Das Eingabefeld bleibt sichtbar und aktiv.

---

## Betroffene Dateien

| Datei | Status |
|-------|--------|
| `/home/mob/Projekte/Anvil Organizer/anvil/widgets/profile_bar.py` | BUG |

---

## Root Cause Analyse

### Problem 1: `editingFinished` Signal wird nicht bei Klick ausserhalb emittiert

**Zeilen 489-490 und 566-567:**

```python
# Zeile 489-490 (_start_inline_create):
edit.returnPressed.connect(lambda: self._finish_inline_create(edit))
edit.editingFinished.connect(lambda: self._cancel_inline_create(edit))

# Zeile 566-567 (_start_inline_rename):
edit.returnPressed.connect(lambda: self._finish_inline_rename(edit, tab, old_name))
edit.editingFinished.connect(lambda: self._cancel_inline_rename(edit, tab))
```

**Warum das nicht funktioniert:**

Das `editingFinished` Signal von `QLineEdit` wird nur in bestimmten Faellen emittiert:
1. Wenn Enter/Return gedrueckt wird
2. Wenn das Widget den Focus verliert UND die Eingabe sich geaendert hat
3. NICHT wenn man auf eine leere Flaeche klickt (da kein anderes Widget den Focus uebernimmt)

Das Problem: Wenn der User auf eine **leere Flaeche** im `ProfileBar` klickt:
- Die leere Flaeche ist KEIN fokussierbares Widget
- Das QLineEdit behaelt den Focus
- `editingFinished` wird NICHT emittiert
- Das Eingabefeld bleibt sichtbar

### Problem 2: Kein Click-Outside Handler

Es gibt keinen `eventFilter` oder `mousePressEvent` der auf Klicks ausserhalb des QLineEdit reagiert.

Der existierende `eventFilter` (Zeilen 647-685) behandelt NUR Drag&Drop fuer die Tabs, nicht das Inline-Eingabefeld.

### Problem 3: Parent-Widget nicht fokussierbar

Das `ProfileBar` Widget und der `_tabs_widget` haben keine `setFocusPolicy()` gesetzt, die einen Focus-Wechsel erzwingen wuerden.

---

## Vergleich mit funktionierender Implementierung

In `anvil/widgets/filter_panel.py` (Zeilen 373-416) existiert ein aehnliches Inline-Rename fuer Kategorien:

```python
# filter_panel.py, Zeile 373:
edit = QLineEdit(chip)  # Parent = chip
```

Dort wird das QLineEdit als Kind des `chip` erstellt, was die Event-Propagation aendert. Allerdings hat auch diese Implementierung das gleiche Problem.

---

## Fix-Vorschlag

### Option A: Application-weiter Event Filter (EMPFOHLEN)

Einen `eventFilter` auf `QApplication.instance()` installieren, der auf MousePress-Events reagiert:

```python
# In ProfileBar.__init__ hinzufuegen:
from PySide6.QtWidgets import QApplication

class ProfileBar(QWidget):
    def __init__(self, parent=None):
        super().__init__(parent)
        # ... existing code ...
        
        # Install application-wide event filter
        QApplication.instance().installEventFilter(self)
    
    def eventFilter(self, obj, event: QEvent) -> bool:
        # Handle click outside inline input
        if event.type() == QEvent.Type.MouseButtonPress:
            if self._inline_input is not None:
                # Check if click is outside the input
                if obj != self._inline_input:
                    click_pos = event.globalPosition().toPoint()
                    input_rect = self._inline_input.rect()
                    input_global = self._inline_input.mapToGlobal(input_rect.topLeft())
                    global_rect = QRect(input_global, input_rect.size())
                    
                    if not global_rect.contains(click_pos):
                        self._cancel_inline_create(self._inline_input)
                        return False  # Event weiterleiten
            
            if self._rename_input is not None:
                if obj != self._rename_input:
                    click_pos = event.globalPosition().toPoint()
                    input_rect = self._rename_input.rect()
                    input_global = self._rename_input.mapToGlobal(input_rect.topLeft())
                    global_rect = QRect(input_global, input_rect.size())
                    
                    if not global_rect.contains(click_pos):
                        self._cancel_inline_rename(self._rename_input, self._rename_tab)
                        return False
        
        # Continue with existing drag&drop handling...
        # ... rest of existing eventFilter code ...
```

### Option B: FocusOut Event auf QLineEdit

Einen eigenen `focusOutEvent` Handler implementieren:

```python
# Neue Klasse vor ProfileBar definieren:
class InlineEditWidget(QLineEdit):
    """QLineEdit that cancels on focus loss."""
    
    cancel_requested = Signal()
    
    def focusOutEvent(self, event):
        super().focusOutEvent(event)
        # Nur abbrechen wenn Focus wirklich verloren geht
        if event.reason() != Qt.FocusReason.PopupFocusReason:
            self.cancel_requested.emit()

# Dann in _start_inline_create:
edit = InlineEditWidget()  # statt QLineEdit()
edit.cancel_requested.connect(lambda: self._cancel_inline_create(edit))
```

### Option C: Escape-Key Handler zusaetzlich (MINIMAL FIX)

Mindestens Escape sollte funktionieren:

```python
# In _start_inline_create, nach edit.returnPressed.connect:
edit.installEventFilter(self)  # Fuer Escape-Key

# Im eventFilter hinzufuegen:
if event.type() == QEvent.Type.KeyPress:
    if event.key() == Qt.Key.Key_Escape:
        if obj == self._inline_input:
            self._cancel_inline_create(self._inline_input)
            return True
        if obj == self._rename_input:
            self._cancel_inline_rename(self._rename_input, self._rename_tab)
            return True
```

---

## Risiko-Einschaetzung

| Aspekt | Bewertung |
|--------|-----------|
| User-Impact | MEDIUM - Verwirrend, aber kein Datenverlust |
| Fix-Komplexitaet | LOW - Einfacher Event-Handler |
| Regressions-Risiko | LOW - Isolierte Aenderung |
| Test-Aufwand | MEDIUM - Manuelle UI-Tests noetig |

---

## Acceptance Criteria

- [ ] Klick auf leere Flaeche im ProfileBar schliesst Eingabefeld
- [ ] Klick auf anderen Tab schliesst Eingabefeld
- [ ] Klick ausserhalb ProfileBar schliesst Eingabefeld
- [ ] Enter bestaetigt weiterhin die Eingabe
- [ ] Escape bricht ab und schliesst Eingabefeld
- [ ] Doppelklick auf Tab startet weiterhin Rename

---

## Empfohlene Loesung

**Option A (Application Event Filter)** ist die robusteste Loesung:
- Faengt alle Klicks ausserhalb ab
- Funktioniert auch bei Klicks in anderen Widgets
- Konsistent mit Qt Best Practices

**Implementierungs-Schritte:**
1. Import `QRect` hinzufuegen (Zeile 20)
2. In `__init__` den App-weiten EventFilter installieren
3. `eventFilter` erweitern um Click-Outside-Detection
4. Testen: Neues Profil erstellen, Klick daneben, Enter, Escape

---

## Ergebnis

**NEEDS FIXES**

Der Bug ist bestaetigt und reproduzierbar. Die vorgeschlagene Loesung (Option A) erfordert ca. 30-40 Zeilen zusaetzlichen Code in `profile_bar.py`.
