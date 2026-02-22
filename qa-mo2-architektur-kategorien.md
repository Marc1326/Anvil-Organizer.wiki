# QA Report: MO2 Architektur - Kategorien

**Datum:** 2026-02-20
**Zweck:** Referenz-Analyse für Anvil Organizer

---

## Executive Summary

| Aspekt | MO2 Verhalten |
|--------|---------------|
| Speicherort | Pro Instanz (`{dataPath}/categories.dat`) |
| Format | Pipe-separiert: `ID|Name|ParentID` |
| Hierarchie | Ja (Parent-Child) |
| Game-spezifisch | NEIN - universelle Defaults |
| Game-Wechsel | Kein Runtime-Wechsel (MO2 Neustart) |
| FilterPanel | Komplett neu bauen + State-Preservation |

---

## QA1: Kategorie-Speicherung

### Speicherformat

**Pipe-separiertes Textformat (.dat)**

```
# categories.dat Beispiel:
1|Animations|0
2|Armour|0
3|Audio|0
4|Body & Face|0
5|Face Parts|4
6|Hair|4
```

### Zwei Dateien pro Instanz

| Datei | Inhalt |
|-------|--------|
| `categories.dat` | Eigene Kategorien (ID, Name, ParentID) |
| `nexuscatmap.dat` | Nexus-zu-lokale Kategorie Mappings |

### Hierarchie

```cpp
// categories.cpp:159-173
void CategoryFactory::updateHasChildren()
{
    // Berechnet hasChildren Flag nach dem Laden
    // parentID = 0 bedeutet Root-Kategorie
    // Zykluserkennung mit std::set<int> seen
}
```

**Parent-Child wird unterstützt!** Anvil hat das nicht (flache Struktur).

### Relevante Code-Stellen

| Datei | Zeilen | Funktion |
|-------|--------|----------|
| `categories.cpp` | 38-40 | Dateipfad-Konstruktion |
| `categories.cpp` | 53-143 | Laden |
| `categories.cpp` | 182-224 | Speichern |
| `categories.cpp` | 159-173 | Parent-Berechnung |
| `categories.cpp` | 289-350 | Default-Kategorien |

---

## QA2: Game-Wechsel

### KEIN Runtime-Game-Wechsel in MO2!

```
MO2 Workflow:
1. MO2 starten
2. Instanz auswählen (oder neue erstellen)
3. MO2 läuft NUR für dieses Game
4. Game wechseln = MO2 schließen + neu starten
```

**Das ist fundamental anders als Anvil!** Anvil erlaubt Runtime-Game-Wechsel.

### Lade-Zeitpunkte

| Datei | Zeile | Zeitpunkt |
|-------|-------|-----------|
| `moapplication.cpp` | 301 | Beim Start nach Instance-Setup |
| `mainwindow.cpp` | 297 | Im MainWindow Konstruktor |
| `mainwindow.cpp` | 1301 | Bei Migration/First Start |

### Speicherort

```cpp
// categories.cpp:38-40
QString CategoryFactory::categoriesFilePath() {
    return qApp->property("dataPath").toString() + "/categories.dat";
}
// dataPath = instance.directory()
// z.B. ~/.local/share/ModOrganizer/BG3/
```

**Pro Instanz, NICHT pro Game-Typ.**

---

## QA3: Default-Kategorien

### Game-Plugins bringen KEINE Kategorien mit!

```cpp
// IPluginGame Interface - KEINE getCategories() Methode
class IPluginGame {
    QString gameName();
    QString gameNexusName();
    // ... aber KEINE Kategorien!
};
```

### Default-Kategorien sind HARDCODED

`categories.cpp:289-350` - Ca. 50 universelle Kategorien:

```cpp
static const std::vector<Category> s_defaultCategories = {
    {1, "Animations", 0},
    {2, "Armour", 0},
    {3, "Audio", 0},
    {4, "Body & Face", 0},
    {5, "Clothing", 0},
    {6, "Crafting", 0},
    {7, "Environment", 0},
    // ... ca. 50 Kategorien
};
```

### Kategorie-Quellen (Priorität)

```
1. categories.dat (User-definiert, pro Instanz)
      ↓ falls nicht vorhanden
2. Nexus API Import (empfohlen bei erstem Start)
      ↓ falls kein API-Key
3. Hardcoded Defaults (universell)
```

### Nexus-Import Dialog

Bei erstem Start zeigt MO2:
1. "Import from Nexus" - Holt Game-spezifische Kategorien via API
2. "Use Defaults" - Universelle Liste
3. "Skip" - Leere Liste

---

## QA4: FilterPanel bei Game-Wechsel

### Strategie: KOMPLETT NEU BAUEN

```cpp
// filterlist.cpp:302-343
void FilterList::refresh() {
    const auto oldSelection = selectedCriteria();  // State merken

    ui->filters->clear();  // ALLES löschen

    // Kategorien neu aufbauen
    for (const auto& cat : categories) {
        addItem(cat);
    }

    setSelection(oldSelection);  // State wiederherstellen
}
```

### Kein Caching

- Bei jedem Refresh werden alle Mods durchiteriert
- Verwendete Kategorien werden neu ermittelt
- Keine In-Memory-Caches

### fixCategories() vor Refresh

```cpp
// mainwindow.cpp:2099-2111
void MainWindow::fixCategories() {
    // Entfernt Kategorie-Referenzen aus Mods
    // wenn die Kategorie nicht mehr existiert
}
```

**Wird VOR `refreshFilters()` aufgerufen.**

### Signal-Handling

```cpp
// organizercore.cpp:286
signal managedGameChanged;
// FilterList ist NICHT direkt verbunden
// Refresh passiert indirekt über Settings-Änderungen
```

---

## Vergleich: MO2 vs. Anvil

| Aspekt | MO2 | Anvil (aktuell) | Anvil (sollte) |
|--------|-----|-----------------|----------------|
| Format | .dat (Pipe) | .json | .json (OK) |
| Hierarchie | Ja (ParentID) | Nein (flach) | Optional |
| Pro Instanz | Ja | Ja | Ja (OK) |
| Game-Wechsel | Neustart | Runtime | Runtime (OK) |
| Game-Defaults | Nein (universell) | Vorbereitet aber kaputt | Universell (wie MO2) |
| FilterPanel | Neu bauen | Neu bauen | Neu bauen (OK) |
| Nexus-Import | Ja | Nein | Nice-to-have |

---

## Empfehlungen für Anvil

### 1. Game-spezifische Kategorien NICHT nötig

MO2 macht es auch nicht. Die universelle Liste reicht.

**Aktion:** `get_default_categories()` aus den Plugins entfernen oder ignorieren.

### 2. Nexus-Import als Feature (später)

MO2 empfiehlt Nexus-Import bei erstem Start. Das wäre ein gutes Feature für Anvil.

**Aktion:** Auf Backlog setzen, nicht jetzt.

### 3. FilterPanel-Strategie ist korrekt

Anvil macht es bereits wie MO2: Komplett neu bauen + State-Preservation.

**Aktion:** Keine Änderung nötig.

### 4. BG3-Bug fixen

Der `return` in `mainwindow.py:777` überspringt das Kategorie-Laden für BG3. Das ist ein Bug.

**Aktion:** `return` entfernen, Kategorien auch für BG3 laden.

### 5. Hierarchie optional

MO2 unterstützt Parent-Child, Anvil nicht. Kann später nachgerüstet werden.

**Aktion:** Auf Backlog setzen, nicht jetzt.

---

## Architektur-Diagramm: MO2

```
┌─────────────────────────────────────────────────────────────────┐
│                         MO2 WORKFLOW                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐    │
│  │ MO2 Start    │────▶│ Instanz      │────▶│ categories   │    │
│  │              │     │ auswählen    │     │ .dat laden   │    │
│  └──────────────┘     └──────────────┘     └──────────────┘    │
│                                                   │             │
│                                                   ▼             │
│                              ┌──────────────────────────────┐   │
│                              │ Existiert categories.dat?   │   │
│                              └──────────────────────────────┘   │
│                                    │              │             │
│                                   JA            NEIN            │
│                                    │              │             │
│                                    ▼              ▼             │
│                              ┌──────────┐  ┌──────────────┐    │
│                              │ Laden    │  │ Dialog:      │    │
│                              │          │  │ - Nexus      │    │
│                              └──────────┘  │ - Defaults   │    │
│                                    │       │ - Skip       │    │
│                                    │       └──────────────┘    │
│                                    │              │             │
│                                    ▼              ▼             │
│                              ┌──────────────────────────────┐   │
│                              │      FilterPanel refresh()   │   │
│                              │  1. oldSelection = selected  │   │
│                              │  2. clear()                  │   │
│                              │  3. addItems(categories)     │   │
│                              │  4. setSelection(old)        │   │
│                              └──────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                      GAME-WECHSEL IN MO2                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                    ╔═══════════════════════╗                    │
│                    ║  MO2 SCHLIESSEN       ║                    │
│                    ║  MO2 NEU STARTEN      ║                    │
│                    ║  ANDERE INSTANZ       ║                    │
│                    ╚═══════════════════════╝                    │
│                                                                 │
│  Es gibt KEINEN "Game wechseln" Button im laufenden MO2!       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Fazit

MO2 ist einfacher als gedacht:
- Universelle Kategorien für alle Games
- Keine Plugin-spezifischen Defaults
- Nexus-Import als optionales Feature
- Kein Runtime-Game-Wechsel

**Anvil kann das meiste beibehalten.** Der einzige echte Bug ist das übersprungene Kategorie-Laden bei BG3.
