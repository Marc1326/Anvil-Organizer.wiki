# QA Report: Filter-Overlay Bug v3

**Datum:** 2026-02-19
**Severity:** HIGH
**Status:** ROOT CAUSE GEFUNDEN
**Agents:** 8 parallele QA-Pruefer

---

## ROOT CAUSE (QA3)

**Problem:** `self._cat_flow.update()` hat KEINEN EFFEKT!

`FlowLayout` erbt von `QLayout`, nicht von `QWidget`. Layouts haben keine `update()` Methode die etwas bewirkt.

**Betroffene Stelle:** `filter_panel.py:224-226`

```python
# FALSCH:
self._cat_flow.invalidate()
self._cat_flow.update()  # QLayout hat kein update()!
self.update()            # Aktualisiert nicht _cat_container
```

**FIX:**
```python
self._cat_flow.invalidate()
self._cat_container.updateGeometry()  # Layout-System informieren
self._cat_container.update()          # Repaint auf dem RICHTIGEN Widget
```

---

## QA1: FlowLayout Analyse

| Frage | Antwort |
|-------|---------|
| Items in `_items` gespeichert? | Einfache Python-Liste mit QLayoutItem Objekten |
| Interner Cache/Paint-Buffer? | **NEIN** - FlowLayout ist QLayout, kein QWidget |
| `removeWidget()` bereinigt `_items`? | **JA** - nutzt QLayout.removeWidget() -> takeAt() |
| Eigenes `paintEvent()`? | **NEIN** - Layouts zeichnen nicht |
| `_do_layout()` cached Positionen? | **NEIN** - wird bei jedem Aufruf neu berechnet |

**Wichtig:** `_do_layout()` Zeile 88-89 ueberspringt versteckte Widgets:
```python
if wid and not wid.isVisible():
    continue
```

---

## QA2: set_categories() Analyse

| Frage | Antwort |
|-------|---------|
| processEvents() noetig? | **NEIN** - waere sogar schaedlich (Re-Entrancy) |
| Event-Loop fuer deleteLater()? | Nicht kritisch - setParent(None) entfernt sofort visuell |
| Reihenfolge korrekt? | **JA** - removeWidget() -> setParent(None) -> deleteLater() ist Standard |

---

## QA3: Paint Analyse

| Frage | Antwort |
|-------|---------|
| FlowLayout.paintEvent()? | **NEIN** - Layouts zeichnen nicht |
| Cached Positionen? | **NEIN** |
| update() auf Parent noetig? | **JA - DAS IST DER BUG!** |
| FilterChip.paintEvent()? | **NEIN** - erbt von QPushButton |

---

## QA4: Codebase Search

5 verschiedene Patterns gefunden:

| Pattern | Beschreibung |
|---------|--------------|
| 1 | removeWidget() + setParent(None) + deleteLater() (Best Practice) |
| 2 | takeAt() + deleteLater() |
| 3 | Custom Layout mit takeAt() + invalidate() |
| 4 | Direkt deleteLater() + Layout-Rebuild |
| 5 | QThread Worker-Cleanup |

**Keine kritischen Probleme** an anderen Stellen gefunden.

---

## QA5: QLayout Ownership

| Frage | Antwort |
|-------|---------|
| FlowLayout korrekt abgeleitet? | **JA** - von QLayout |
| takeAt() Ownership? | Korrekt - Caller ist fuer Cleanup verantwortlich |
| Explizites Loeschen nach takeAt()? | **JA** - wird gemacht |
| removeWidget() Delegation? | Korrekt - erbt QLayout-Implementation |

---

## QA6: sip.delete()

`sip.delete()` ist PyQt-spezifisch. In PySide6 ist `setParent(None) + deleteLater()` der korrekte Weg.

---

## QA7: _items Synchronisation

| Frage | Antwort |
|-------|---------|
| _items Liste vorhanden? | **JA** (Zeile 19) |
| Synchron mit Widget-Tree? | **JA** wenn removeWidget() verwendet wird |
| removeWidget() aktualisiert _items? | **JA** via takeAt() |
| Alte Referenzen in _items? | **NEIN** - wird korrekt bereinigt |

**Minor Fix empfohlen:** Zeile 88 defensiver machen:
```python
# Alt:
if wid and not wid.isVisible():
# Neu (defensiver):
if not wid or not wid.isVisible():
```

---

## QA8: Alternative Loesung (Pool-Pattern)

Statt Chips loeschen/neu erstellen - Chips nur UPDATEN:

1. **UPDATE:** Bestehende Chips mit gleicher ID behalten
2. **HIDE:** Nicht benoetigte Chips in Pool verschieben (hide())
3. **CREATE/REUSE:** Neue Chips aus Pool nehmen oder erstellen

**Vorteil:** FlowLayout ueberspringt versteckte Widgets automatisch (Zeile 88-89).

---

## EMPFOHLENER FIX

**Minimaler Fix (2 Zeilen aendern):**

`/home/mob/Projekte/Anvil Organizer/anvil/widgets/filter_panel.py` Zeilen 224-226:

```python
# ALT (FALSCH):
self._cat_flow.invalidate()
self._cat_flow.update()
self.update()

# NEU (KORREKT):
self._cat_flow.invalidate()
self._cat_container.updateGeometry()
self._cat_container.update()
```

---

## Aufwand

- 2 Zeilen aendern
- Risiko: Sehr niedrig
- Test: Kategorie erstellen/umbenennen, pruefen ob Overlay weg ist
