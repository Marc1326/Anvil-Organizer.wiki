# QA Report: Filter-Overlay Bug v2

**Datum:** 2026-02-19
**Severity:** HIGH
**Status:** ROOT CAUSE BESTÄTIGT

## Screenshot-Analyse

Im Screenshot sind klar ZWEI Reihen von Chips übereinander sichtbar:

**Alte Chips (grau, durchscheinend):**
- Animationen, Rüstung_Kleidung, Audio, Fehlerbehebungen

**Neue Chips (drüber):**
- Waffen

## Root Cause

**Problem:** `deleteLater()` löscht Widgets NICHT SOFORT!

Qt's `deleteLater()` plant die Löschung für den nächsten Event-Loop-Durchlauf. In der Zwischenzeit:
1. Das Widget ist noch ein Kind des Parents (`_cat_container`)
2. Das Widget ist noch SICHTBAR
3. Das Widget wird noch gezeichnet
4. Neue Widgets werden ÜBER die alten gezeichnet

**Betroffene Stelle:** `anvil/widgets/filter_panel.py:213-219`

```python
for chip in self._cat_chips:
    try:
        chip.toggled.disconnect(self._on_changed)
    except (RuntimeError, TypeError):
        pass
    self._cat_flow.removeWidget(chip)
    chip.deleteLater()  # ← Löscht NICHT sofort!
```

## Fix

**Lösung:** `chip.hide()` VOR `deleteLater()` aufrufen

```python
for chip in self._cat_chips:
    try:
        chip.toggled.disconnect(self._on_changed)
    except (RuntimeError, TypeError):
        pass
    chip.hide()  # ← SOFORT verstecken
    self._cat_flow.removeWidget(chip)
    chip.deleteLater()
```

`hide()` versteckt das Widget SOFORT, bevor es im nächsten Event-Loop gelöscht wird.

## Aufwand

- 1 Zeile hinzufügen
- Risiko: Sehr niedrig
- Test: Kategorie erstellen/umbenennen, prüfen ob Overlay weg ist
