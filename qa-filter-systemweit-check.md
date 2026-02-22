# QA Report - Kategorien systemweit oder pro Instanz?
Datum: 2026-02-20

## Zusammenfassung

**Ergebnis: Kategorien werden PRO INSTANZ gespeichert - funktioniert korrekt (mit einem Bug bei BG3).**

## Gepruefte Dateien

| Datei | Status |
|-------|--------|
| `/home/mob/.anvil-organizer/instances/*/categories.json` | GEPRUEFT |
| `/home/mob/Projekte/Anvil Organizer/anvil/core/categories.py` | GEPRUEFT |
| `/home/mob/Projekte/Anvil Organizer/anvil/mainwindow.py` | GEPRUEFT |

## Beweis: Kategorien sind UNTERSCHIEDLICH pro Instanz

### MD5 Hashes (unterschiedliche Hashes = unterschiedliche Dateien)
```
bdf5215962c42e20986b4e5fd9786c88  Baldur's Gate 3/categories.json
4d8d383066069fee07e8a3e5c8a9dfd3  Cyberpunk 2077/categories.json
bdf5215962c42e20986b4e5fd9786c88  Fallout 4/categories.json
21ae479518a4ee56ea268fb490adee84  Red Dead Redemption 2/categories.json
cab6442f0fd0fe03b1b0b05fa71d956f  The Witcher 3: Wild Hunt/categories.json
```

### Anzahl Kategorien pro Instanz
| Instanz | Kategorien | Besonderheiten |
|---------|------------|----------------|
| Baldur's Gate 3 | 18 | Standard + "test" |
| Cyberpunk 2077 | 19 | Standard + "TestKategorie" + "test" |
| Fallout 4 | 18 | Standard + "test" |
| Red Dead Redemption 2 | 17 | "Test44", "Test1", fehlt "UI", "Weapons" |
| The Witcher 3 | 17 | Standard-Kategorien |

### Inhaltliche Unterschiede
- **Cyberpunk 2077**: Hat zusaetzlich "TestKategorie" (id: 18)
- **Red Dead Redemption 2**: Hat "Test44" und "Test1" statt "UI" und "Weapons"
- **Baldur's Gate 3 = Fallout 4**: Identischer Hash (gleiche Kategorien)

## Code-Analyse

### CategoryManager (categories.py)
```python
def load(self, instance_path: Path) -> None:
    self._path = instance_path / self.FILENAME  # categories.json
    # Liest aus dem jeweiligen Instance-Ordner
```
**STATUS: KORREKT** - Kategorien werden aus dem Instance-Pfad geladen.

### Instance-Wechsel (mainwindow.py)

#### Standard-Pfad (nicht-BG3):
```python
# Zeile 752-758
self._category_manager.load(instance_path)  # <-- LAEDT KORREKT
self._mod_list_view.source_model().set_category_manager(self._category_manager)
self._mod_list_view._proxy_model.set_category_manager(self._category_manager)
self._filter_panel.set_categories(self._category_manager.all_categories())
```
**STATUS: KORREKT**

#### BG3-Pfad (_apply_bg3_instance):
```python
# Zeile 2538-2585 - KEIN category_manager.load() Aufruf!
```
**STATUS: BUG** - BG3 laedt keine Kategorien beim Instance-Wechsel.

## Findings

### [SEVERITY: MEDIUM] BG3 Instance laedt keine Kategorien
- **Datei**: `/home/mob/Projekte/Anvil Organizer/anvil/mainwindow.py:2538-2585`
- **Problem**: Die Methode `_apply_bg3_instance()` ruft `self._category_manager.load(instance_path)` NICHT auf.
- **Auswirkung**: Beim Wechsel zu BG3 bleiben die Kategorien der vorherigen Instanz geladen. Das FilterPanel zeigt falsche Kategorien.
- **Fix**: In `_apply_bg3_instance()` hinzufuegen:
```python
# Nach Zeile 2549 (instance_path = self._current_instance_path)
self._category_manager.load(instance_path)
self._filter_panel.set_categories(self._category_manager.all_categories())
```

### [SEVERITY: LOW] BG3 und Fallout 4 haben identische Kategorien
- **Beobachtung**: Die MD5-Hashes sind identisch (`bdf5215962c42e20986b4e5fd9786c88`)
- **Grund**: Beide wurden wahrscheinlich gleichzeitig erstellt und nur "test" hinzugefuegt.
- **Kein Bug** - nur eine Beobachtung.

## Acceptance Criteria

- [x] Kategorien werden PRO INSTANZ in separaten `categories.json` gespeichert: **PASS**
- [x] `CategoryManager.load()` liest aus dem richtigen Instance-Pfad: **PASS**
- [x] Standard-Instanzen laden Kategorien beim Wechsel: **PASS**
- [ ] BG3-Instanzen laden Kategorien beim Wechsel: **FAIL**
- [x] Verschiedene Instanzen haben verschiedene Kategorien: **PASS** (bewiesen durch MD5-Hashes)

## MO2-Vergleich

MO2 speichert Kategorien ebenfalls pro Instanz in `categories.dat`. 
Anvil folgt diesem Muster korrekt mit `categories.json` pro Instance-Ordner.

## Ergebnis

**NEEDS FIX** - Ein Bug gefunden:
- BG3-Instanzen laden keine Kategorien beim Wechsel

Kategorie-System ist ansonsten korrekt implementiert.
