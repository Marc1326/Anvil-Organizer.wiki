# QA Report: Fundus Filter-Referenz für Anvil

**Datum:** 2026-02-19
**Status:** Analyse abgeschlossen

## Vergleich der Ansätze

| Aspekt | Fundus 1.0 (Vanilla JS) | Fundus 2.0 (React) | Anvil (PySide6/Qt) |
|--------|-------------------------|-------------------|-------------------|
| **Container leeren** | `innerHTML = ""` | Virtual DOM Diff | `deleteLater()` + `setUpdatesEnabled()` |
| **Filter anwenden** | DOM-Manipulation | State → Re-Render | `QSortFilterProxyModel.invalidateFilter()` |
| **Overlay-Problem** | Möglich bei async | Unmöglich (by design) | Möglich bei falschem Timing |
| **Widget-Lifecycle** | Browser GC | React Reconciler | Manuell (deleteLater) |

## Warum React KEIN Overlay-Problem hat

React's deklaratives Paradigma eliminiert das Problem by design:

```tsx
// React: Deklarativ - Klasse ist Funktion des States
className={`chip ${activeFilter === chipId ? 'active' : ''}`}

// NICHT: Imperativ (fehleranfällig)
chip.classList.toggle('active')
```

Der DOM ist immer eine **reine Funktion des States**. Es gibt konzeptionell kein "altes Element das vergessen wurde zu entfernen".

## Qt-Äquivalente zu Web-Patterns

| Web Pattern | Qt Äquivalent |
|-------------|---------------|
| `innerHTML = ""` | `beginResetModel()` / `endResetModel()` |
| React Virtual DOM | `QSortFilterProxyModel` |
| `element.remove()` | `widget.deleteLater()` (mit Signal-Disconnect!) |
| Batched Updates | `setUpdatesEnabled(False/True)` |

## Empfehlung für Anvil

**Fundus-Patterns sind NICHT direkt übertragbar** - sie sind Web-spezifisch.

**Qt hat eigene, bessere Patterns:**
- Für Listen: `QSortFilterProxyModel` (Anvil nutzt das bereits)
- Für Widgets: `setUpdatesEnabled()` + individuelle Updates
- Für Model-Reset: `beginResetModel()`/`endResetModel()`

**Der "Container zerstören und neu erstellen" Ansatz ist valide für Qt**, wenn:
- Das FlowLayout Widgets nicht sauber entfernen kann
- Die Alternative zu komplex wäre
- Performance kein kritischer Faktor ist (bei <50 Chips irrelevant)

## Anvil Git Status

**Aktueller Stand:** `6186126` (nach git reset)

**Empfehlung:** Der Reset auf `6186126` war korrekt. Dieser Commit ist VOR:
- Den Overlay-Bug Fix-Versuchen
- Dem Pool-Pattern
- Den Filter-pro-Instanz Änderungen

## Fazit

1. **Fundus 1.0 (Vanilla JS):** `innerHTML = ""` ist das Web-Äquivalent zu "Container zerstören"
2. **Fundus 2.0 (React):** Deklaratives Rendering verhindert Overlay-Probleme
3. **Anvil:** "Container zerstören und neu erstellen" ist ein valider Qt-Workaround

Der geplante Fix (ganzen `_cat_container` zerstören und neu erstellen) folgt konzeptionell dem `innerHTML = ""`-Pattern aus Fundus 1.0 und ist für Qt akzeptabel.
