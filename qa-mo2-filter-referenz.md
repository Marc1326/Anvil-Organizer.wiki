# QA Report: MO2 Filter-Referenz

**Datum:** 2026-02-19
**Status:** Analyse abgeschlossen

## Zusammenfassung

MO2 verwendet einen **komplett anderen Ansatz** als Anvil für Filter:

| Aspekt | MO2 | Anvil |
|--------|-----|-------|
| **Widget-Typ** | QTreeWidget + QTreeWidgetItem | FlowLayout + QPushButton (Chips) |
| **Speicherung** | ModOrganizer.ini (QSettings) | .filter_state.json |
| **Filter-States** | 3 (Inactive/Active/Inverted) | 2 (On/Off) |
| **AND/OR Toggle** | Ja, User-konfigurierbar | Nein, fest verdrahtet |
| **Löschung** | `QTreeWidget::clear()` | `deleteLater()` |

## MO2 Patterns die Anvil übernehmen könnte

### 1. setUpdatesEnabled() für Batch-Updates

```cpp
ui->games->setUpdatesEnabled(false);
// ... Layout-Änderungen ...
ui->games->setUpdatesEnabled(true);
```

**Verhindert Flicker bei mehreren Widget-Änderungen.**

### 2. QPointer für sichere Widget-Referenzen

```cpp
QPointer<QWidget> m_topLevel;  // Wird automatisch nullptr wenn Widget zerstört
```

### 3. State-Preserve Pattern

```cpp
void FilterList::refresh() {
    const auto oldSelection = selectedCriteria();  // State merken
    ui->filters->clear();                          // Alles löschen
    // ... Items neu erstellen ...
    setSelection(oldSelection);                    // State wiederherstellen
}
```

**Anvil macht das bereits mit `restore_state()`.**

## Warum MO2 kein Overlay-Problem hat

MO2 verwendet `QTreeWidget` statt custom FlowLayout:
- `QTreeWidget::clear()` entfernt alle Items sauber
- Keine manuelle Widget-Löschung nötig
- Qt handhabt den Lifecycle automatisch

**Anvil's FlowLayout + Chips ist ein modernerer Ansatz**, aber erfordert sorgfältiges Widget-Management.

## Fehlende Features in Anvil (nice-to-have)

| Feature | Beschreibung |
|---------|--------------|
| Tri-State Filter | "Zeige alle Mods OHNE Kategorie X" |
| AND/OR Toggle | User kann zwischen AND und OR umschalten |
| OR-Suche | `term1 || term2` Syntax |

## Empfehlungen für Anvil

### Sofort umsetzbar (Low Effort)

1. **setUpdatesEnabled()** bei set_categories():
```python
self._cat_container.setUpdatesEnabled(False)
# ... Chips löschen und neu erstellen ...
self._cat_container.setUpdatesEnabled(True)
```

### Mittelfristig

2. **Rename-Check vor set_categories()**: Prüfen ob `_rename_edit` aktiv ist und dann abbrechen

### Langfristig (Feature-Requests)

3. Tri-State Filter (Inactive/Active/Inverted)
4. AND/OR Toggle für Kategorien

## Fazit

Anvil's aktuelle Implementierung (nach Revert des Pool-Patterns) ist **korrekt und funktional**. Die Unterschiede zu MO2 sind hauptsächlich **Feature-Unterschiede, keine Bugs**.

Das Pool-Pattern war eine Optimierung die mehr Probleme verursacht hat als gelöst. Die einfache "Löschen und Neu-Erstellen" Methode ist robuster.
