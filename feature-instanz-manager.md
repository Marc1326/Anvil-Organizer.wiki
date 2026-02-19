# Feature-Spec: Instanz-Manager (Neubau nach MO2-Vorbild)

**Status:** Finalisiert - Bereit für Implementierung
**Erstellt:** 2026-02-19
**Referenz:** MO2 Quellcode `/home/mob/Projekte/mo2-referenz/`

---

## Übersicht

Der bestehende Instanz-Manager wird komplett neu gebaut. Der alte Code ist seit Anfang kaputt und wird nicht repariert, sondern ersetzt.

**Ziel:** 1:1 MO2-Verhalten für Instanz-Verwaltung in Anvil.

---

## Betroffene Dateien

### Zu ersetzen (komplett neu schreiben):
- `anvil/widgets/instance_manager_dialog.py`
- `anvil/widgets/instance_wizard.py`

### Anzupassen:
- `anvil/core/instance_manager.py` (Core-Logik erweitern)
- `anvil/mainwindow.py` (Restart statt Hot-Reload)
- `anvil/widgets/toolbar.py` (falls nötig)

### NICHT anfassen:
- Cover-Bilder
- Icons
- Anderer Code

---

## Feature 1: InstanceManagerDialog

### Aufruf
- Menü: `Datei → Instanzen verwalten...`
- Toolbar: Instances-Button

### Layout (wie MO2)
```
┌─────────────────────────────────────────────────────────┐
│ Instanzen verwalten                              [X]    │
├─────────────────────────────────────────────────────────┤
│ ┌─────────────────┬───────────────────────────────────┐ │
│ │ [Filter...]     │  Details                          │ │
│ │                 │                                   │ │
│ │ ● Instanz 1     │  Name:     [Instanz 1         ]   │ │
│ │   Instanz 2     │  Typ:      Global                 │ │
│ │   Instanz 3     │  Location: /path/to/instance      │ │
│ │                 │  Base:     /path/to/base    [📁]  │ │
│ │                 │  Game:     Baldur's Gate 3  [📁]  │ │
│ │                 │  Game Loc: /path/to/game    [📁]  │ │
│ │                 │                                   │ │
│ └─────────────────┴───────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ [Neue Instanz] [Umbenennen] [Löschen] [Wechseln] [OK]   │
└─────────────────────────────────────────────────────────┘
```

### Komponenten

**Linke Seite (QSplitter):**
- `QLineEdit` als Filter (wie MO2 FilterWidget)
- `QListView` mit `QStandardItemModel`
- `QSortFilterProxyModel` für Filterung
- Aktive Instanz markiert (●)
- Game-Icons vor Instanznamen

**Rechte Seite:**
- Name (editierbar nur bei inaktiven Instanzen)
- Typ: "Global" oder "Portable"
- Location mit Explore-Button [📁]
- Base Directory mit Explore-Button [📁]
- Game Name
- Game Location mit Explore-Button [📁]

### Buttons

| Button | Funktion | Bedingung |
|--------|----------|-----------|
| Neue Instanz | Öffnet CreateInstanceWizard | Immer aktiv |
| Umbenennen | Benennt Instanz um | Nur inaktive Instanzen |
| Löschen | Öffnet Lösch-Dialog | Nur inaktive Instanzen |
| Wechseln | Wechselt zu Instanz, App-Neustart | Nur inaktive Instanzen |
| OK/Schließen | Schließt Dialog | Immer aktiv |

### Explore-Buttons
Öffnen den jeweiligen Ordner im Dateimanager:
- Location: Instanz-Hauptordner
- Base: Base Directory
- Game: Spielinstallation

### Lösch-Dialog (wie MO2)
```
┌─────────────────────────────────────────────────────┐
│ Instanz "Name" löschen?                             │
├─────────────────────────────────────────────────────┤
│ Folgende Ordner/Dateien werden gelöscht:            │
│                                                     │
│ ☑ /path/to/instance/mods/           (150 MB)        │
│ ☑ /path/to/instance/downloads/      (2.3 GB)        │
│ ☑ /path/to/instance/profiles/       (12 KB)         │
│ ☑ /path/to/instance/overwrite/      (0 KB)          │
│ ☑ /path/to/instance/ModOrganizer.ini                │
│                                                     │
│ ⚠ Diese Aktion kann nicht rückgängig gemacht werden │
├─────────────────────────────────────────────────────┤
│                              [Abbrechen] [Löschen]  │
└─────────────────────────────────────────────────────┘
```

### Geometrie
- Dialog-Größe und Position speichern via `QSettings`
- Splitter-Position speichern
- Beim nächsten Öffnen wiederherstellen

---

## Feature 2: CreateInstanceWizard

### Seiten (8 Seiten, MO2 hat 9 aber ohne Nexus)

| # | Seite | Beschreibung |
|---|-------|--------------|
| 1 | IntroPage | Willkommen, überspringbar |
| 2 | TypePage | Global vs Portable |
| 3 | GamePage | Spiel auswählen + Browse |
| 4 | VariantsPage | Game-Edition (wenn verfügbar) |
| 5 | NamePage | Instanzname eingeben |
| 6 | ProfilePage | Local INIs, Local Saves |
| 7 | PathsPage | Mods/Downloads/Profiles Ordner |
| 8 | ConfirmationPage | Zusammenfassung |

### Seite 1: IntroPage
```
┌─────────────────────────────────────────────────────┐
│ Neue Instanz erstellen                              │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Willkommen beim Instanz-Assistenten!               │
│                                                     │
│  Dieser Assistent führt Sie durch die Erstellung    │
│  einer neuen Mod-Instanz.                           │
│                                                     │
│  ☐ Diese Seite nicht mehr anzeigen                  │
│                                                     │
├─────────────────────────────────────────────────────┤
│                              [Abbrechen] [Weiter >] │
└─────────────────────────────────────────────────────┘
```

### Seite 2: TypePage
```
┌─────────────────────────────────────────────────────┐
│ Instanz-Typ                                         │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Wo soll die Instanz gespeichert werden?            │
│                                                     │
│  ◉ Global                                           │
│    Instanz wird in ~/.local/share/AnvilOrganizer/   │
│    gespeichert. Empfohlen für die meisten Nutzer.   │
│                                                     │
│  ○ Portable                                         │
│    Instanz wird im Anvil-Programmordner gespeichert.│
│    Nützlich für USB-Sticks oder Backups.            │
│                                                     │
├─────────────────────────────────────────────────────┤
│                    [< Zurück] [Abbrechen] [Weiter >]│
└─────────────────────────────────────────────────────┘
```

### Seite 3: GamePage
```
┌─────────────────────────────────────────────────────┐
│ Spiel auswählen                                     │
├─────────────────────────────────────────────────────┤
│ [Filter...]                                         │
│ ┌─────────────────────────────────────────────────┐ │
│ │ [Icon] Baldur's Gate 3                          │ │
│ │ [Icon] Cyberpunk 2077                           │ │
│ │ [Icon] Skyrim Special Edition                   │ │
│ │ [Icon] Fallout 4                                │ │
│ │ ...                                             │ │
│ └─────────────────────────────────────────────────┘ │
│                                                     │
│ [Durchsuchen...] Spiel manuell auswählen            │
│                                                     │
├─────────────────────────────────────────────────────┤
│                    [< Zurück] [Abbrechen] [Weiter >]│
└─────────────────────────────────────────────────────┘
```

### Seite 4: VariantsPage (nur wenn Spiel Varianten hat)
```
┌─────────────────────────────────────────────────────┐
│ Spiel-Edition                                       │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Mehrere Editionen von "Skyrim" gefunden.           │
│  Bitte wählen Sie die gewünschte Edition:           │
│                                                     │
│  ◉ Skyrim Special Edition                           │
│    /home/user/.steam/steamapps/common/Skyrim SE     │
│                                                     │
│  ○ Skyrim VR                                        │
│    /home/user/.steam/steamapps/common/SkyrimVR      │
│                                                     │
├─────────────────────────────────────────────────────┤
│                    [< Zurück] [Abbrechen] [Weiter >]│
└─────────────────────────────────────────────────────┘
```

### Seite 5: NamePage
```
┌─────────────────────────────────────────────────────┐
│ Instanzname                                         │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Name: [Baldur's Gate 3                         ]   │
│                                                     │
│  ⚠ Eine Instanz mit diesem Namen existiert bereits. │
│    (nur anzeigen wenn Duplikat)                     │
│                                                     │
├─────────────────────────────────────────────────────┤
│                    [< Zurück] [Abbrechen] [Weiter >]│
└─────────────────────────────────────────────────────┘
```

### Seite 6: ProfilePage
```
┌─────────────────────────────────────────────────────┐
│ Profil-Einstellungen                                │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Diese Einstellungen gelten für das Standard-Profil │
│  und können später geändert werden.                 │
│                                                     │
│  ☐ Lokale INI-Dateien verwenden                     │
│    INIs werden im Profil statt im Spielordner       │
│    gespeichert.                                     │
│                                                     │
│  ☐ Lokale Spielstände verwenden                     │
│    Saves werden im Profil statt im Standard-        │
│    Speicherort gespeichert.                         │
│                                                     │
├─────────────────────────────────────────────────────┤
│                    [< Zurück] [Abbrechen] [Weiter >]│
└─────────────────────────────────────────────────────┘
```

### Seite 7: PathsPage
```
┌─────────────────────────────────────────────────────┐
│ Ordner-Pfade                                        │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ☐ Erweiterte Einstellungen (Pfade anpassen)        │
│                                                     │
│  ─────────────────────────────────────────────────  │
│  (nur sichtbar wenn Checkbox aktiv)                 │
│                                                     │
│  Mods:                                              │
│  [/path/to/instance/mods                    ] [📁]  │
│                                                     │
│  Downloads:                                         │
│  [/path/to/instance/downloads               ] [📁]  │
│                                                     │
│  Profile:                                           │
│  [/path/to/instance/profiles                ] [📁]  │
│                                                     │
├─────────────────────────────────────────────────────┤
│                    [< Zurück] [Abbrechen] [Weiter >]│
└─────────────────────────────────────────────────────┘
```

### Seite 8: ConfirmationPage
```
┌─────────────────────────────────────────────────────┐
│ Zusammenfassung                                     │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Die Instanz wird mit folgenden Einstellungen       │
│  erstellt:                                          │
│                                                     │
│  Name:        Baldur's Gate 3                       │
│  Typ:         Global                                │
│  Spiel:       Baldur's Gate 3                       │
│  Location:    ~/.local/share/AnvilOrganizer/BG3     │
│  Mods:        ~/.local/share/AnvilOrganizer/BG3/mods│
│  Downloads:   ~/.local/share/AnvilOrganizer/BG3/... │
│  Profiles:    ~/.local/share/AnvilOrganizer/BG3/... │
│  Local INIs:  Nein                                  │
│  Local Saves: Nein                                  │
│                                                     │
│  Nach dem Erstellen wird Anvil neu gestartet.       │
│                                                     │
├─────────────────────────────────────────────────────┤
│                    [< Zurück] [Abbrechen] [Erstellen]│
└─────────────────────────────────────────────────────┘
```

### Wizard-Verhalten
- Abbruch: Zurück zum InstanceManagerDialog, nichts passiert
- Erfolg: Instanz erstellt, kompletter App-Neustart
- VariantsPage wird übersprungen wenn Spiel keine Varianten hat
- IntroPage kann dauerhaft übersprungen werden (Setting)

---

## Feature 3: Core-Erweiterungen (instance_manager.py)

### Neue Methoden

```python
class InstanceManager:
    # Bestehend erweitern:

    def make_unique_name(self, base_name: str) -> str:
        """Generiert eindeutigen Namen: 'Name', 'Name (2)', 'Name (3)'..."""

    def rename_instance(self, old_name: str, new_name: str) -> bool:
        """Benennt inaktive Instanz um. Nur Ordner, nicht aktive."""

    def get_objects_for_deletion(self, name: str) -> list[tuple[str, int]]:
        """Gibt Liste von (Pfad, Größe in Bytes) für Lösch-Dialog."""

    def is_portable(self, name: str) -> bool:
        """Prüft ob Instanz portabel ist."""

    def get_instance_type(self, name: str) -> str:
        """Gibt 'Global' oder 'Portable' zurück."""
```

### Portable Instanzen (wie MO2)

**Erkennung (wie MO2):**
- Portable Instanz = `AnvilOrganizer.ini` existiert im App-Ordner (`qApp->applicationDirPath()`)
- Global Instanz = INI liegt in `~/.local/share/AnvilOrganizer/instances/<name>/`

**Lock-Datei (wie MO2):**
- `portable.txt` im App-Ordner = User ist auf Portable-Modus "gelockt"
- Wenn `portable.txt` existiert: Kein Wechsel zu globalen Instanzen möglich
- Nützlich für USB-Stick-Installationen

**Implementierung:**
```python
def portable_instance_exists(self) -> bool:
    """Prüft ob portable Instanz existiert."""
    ini_path = Path(sys.executable).parent / "AnvilOrganizer.ini"
    return ini_path.exists()

def is_locked_to_portable(self) -> bool:
    """Prüft ob User nur portable nutzen kann."""
    lock_path = Path(sys.executable).parent / "portable.txt"
    return lock_path.exists()
```

---

## Feature 4: App-Neustart

### Wann Neustart?
1. Instanz gewechselt → Neustart
2. Neue Instanz erstellt → Neustart

### Implementierung
```python
def restart_app(self):
    """Startet Anvil komplett neu."""
    QApplication.quit()
    # Starte neuen Prozess mit gleichen Argumenten
    os.execv(sys.executable, [sys.executable] + sys.argv)
```

### KEIN Hot-Reload
Der bisherige Hot-Reload wird entfernt. Immer kompletter Neustart wie MO2.

---

## Technische Details

### Verwendete Qt-Klassen

| Komponente | Qt-Klasse |
|------------|-----------|
| Dialog | QDialog |
| Splitter | QSplitter |
| Liste | QListView + QStandardItemModel |
| Filter | QSortFilterProxyModel |
| Wizard | QDialog + QStackedWidget (NICHT QWizard) |
| Pfad-Auswahl | QFileDialog |
| Settings | QSettings |

### Warum kein QWizard?
- QWizard hat eingeschränkte Kontrolle über Navigation
- Eigener Dialog mit QStackedWidget wie MO2
- Einfacheres Überspringen von Seiten
- Bessere Kontrolle über Button-Texte

### Settings-Keys für Geometrie
```
[InstanceManagerDialog]
geometry=@ByteArray(...)
splitter_state=@ByteArray(...)

[CreateInstanceWizard]
geometry=@ByteArray(...)
skip_intro=false
```

---

## Nicht implementieren

- Nexus-Integration im Wizard (nur in Settings)
- Archive Invalidation (MO2-spezifisch für Bethesda-Spiele)
- Convert-Button (Global↔Portable umwandeln) - erstmal nicht
- Open INI Button (nicht nötig, INI ist intern)

---

## Abhängigkeiten

Keine neuen Abhängigkeiten. Alles mit PySide6 Bordmitteln.

---

## Test-Szenarien

1. **Neue globale Instanz erstellen** → Wizard durchlaufen → App startet neu
2. **Neue portable Instanz erstellen** → Wizard durchlaufen → INI im App-Ordner
3. **Instanz wechseln** → App startet neu mit anderer Instanz
4. **Instanz umbenennen** → Nur inaktive, Name ändert sich
5. **Instanz löschen** → Lösch-Dialog mit Dateiliste → Alle Dateien weg
6. **Wizard abbrechen** → Zurück zum Dialog, nichts passiert
7. **Dialog-Größe ändern** → Schließen → Öffnen → Größe wiederhergestellt
8. **Filter testen** → Nur passende Instanzen angezeigt

---

## Game-Varianten

### Spiele MIT Varianten (VariantsPage wird angezeigt):
- **Skyrim**: Legendary Edition (LE), Special Edition (SE), VR
- **Fallout 4**: Standard, VR

### Spiele OHNE Varianten (VariantsPage wird übersprungen):
- Baldur's Gate 3
- Cyberpunk 2077
- Alle anderen Spiele (vorerst)

### Erweiterbarkeit
Das System ist erweiterbar. Neue Varianten können in der Game-Definition hinzugefügt werden:

```python
# In game_definitions.py oder ähnlich
GAME_VARIANTS = {
    "skyrim": ["Legendary Edition", "Special Edition", "VR"],
    "fallout4": ["Standard", "VR"],
    # Weitere Spiele hier hinzufügen
}

def has_variants(game_id: str) -> bool:
    return game_id in GAME_VARIANTS and len(GAME_VARIANTS[game_id]) > 1
```

---

## Geklärt

- [x] **Portable-Erkennung:** Wie MO2 - INI im App-Ordner = portable. `portable.txt` = Lock-Datei.
- [x] **Game-Varianten:** Skyrim SE/VR/LE, Fallout 4/VR haben Varianten. Rest nicht. System erweiterbar.
- [x] **Microsoft Store:** Nicht relevant für Linux.
