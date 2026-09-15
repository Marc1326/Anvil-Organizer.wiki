# Anvil Organizer — Architektur-Dokumentation

**Letzte Aktualisierung:** 2026-09-15
**Zweck:** Diese Datei beschreibt wie Anvil aufgebaut ist. Sie ist die verbindliche Referenz für alle Entwickler (CC, Claude, Agents). Bevor Code geändert wird, muss diese Datei gelesen werden.

---

## 1. Was ist Anvil?

Anvil Organizer ist ein nativer Linux Mod Manager, inspiriert von MO2 (Mod Organizer 2). Er verwaltet Mods für mehrere Spiele (Cyberpunk 2077, Fallout 4, Witcher 3, RDR2, BG3).

**Grundprinzip wie MO2:** Mods werden NIEMALS direkt ins Game-Verzeichnis kopiert. Sie liegen in einem eigenen Verzeichnis (`.mods/`) und werden beim Spielstart per Symlink ins Game-Verzeichnis verlinkt. Nach dem Spielende werden die Symlinks entfernt. Das Game-Verzeichnis bleibt sauber.

---

## 2. Unterschied MO2 vs Anvil

| Aspekt | MO2 (Windows) | Anvil (Linux) |
|--------|---------------|---------------|
| Deploy-Mechanismus | USVFS (Virtual File System, DLL-Injection) | Physische Symlinks + JSON-Manifest |
| Dateien im Game-Dir | Nie (nur virtuell) | Symlinks (zeigen auf `.mods/`) |
| Frameworks (CET, F4SE) | User installiert manuell | Anvil kopiert direkt ins Game-Dir |
| Nach Game-Ende | VFS wird automatisch beendet | Symlinks bleiben bis Purge |

**WICHTIG:** Anvil kann kein USVFS nutzen (Linux). Stattdessen werden physische Symlinks erstellt. Das Ergebnis ist äquivalent — das Game sieht die Mod-Dateien im richtigen Verzeichnis.

---

## 3. Verzeichnisstruktur

### Anvil-Instanz (pro Spiel)
```
~/.anvil-organizer/instances/<Spielname>/
├── .anvil.ini                    # Instanz-Konfiguration
├── .mods/                        # ALLE Mods liegen hier
│   ├── ModName1/                 # Jede Mod = ein Ordner
│   │   ├── archive/pc/mod/       # Mod-Dateien in korrekter Struktur
│   │   │   └── mod_datei.archive
│   │   └── meta.ini              # Mod-Metadaten
│   ├── ModName2/
│   │   ├── r6/scripts/           # Script-Mods
│   │   │   └── script.reds
│   │   └── meta.ini
│   ├── naked_separator/          # Separator (Trenner)
│   │   └── meta.ini
│   └── ...
├── .profiles/                    # Profile
│   ├── modlist.txt               # GLOBALE Mod-Reihenfolge (für alle Profile)
│   ├── Default/
│   │   └── active_mods.json      # Welche Mods aktiv sind (pro Profil)
│   ├── Vanilla/
│   │   └── active_mods.json
│   └── ...
├── .downloads/                   # Heruntergeladene Archive
├── .overwrite/                   # (Placeholder, noch nicht funktional)
├── .deploy_manifest.json         # Tracking aller erstellten Symlinks
├── .modindex.json                # Zwischengespeicherte Dateilisten je Mod
└── categories.json               # Kategorien
```

### Game-Verzeichnis (z.B. Cyberpunk 2077)
```
~/.local/share/Steam/steamapps/common/Cyberpunk 2077/
├── archive/pc/mod/               # Hier landen Symlinks für .archive-Dateien
│   └── mod_datei.archive → ../../.mods/ModName/archive/pc/mod/mod_datei.archive
├── r6/scripts/                   # Hier landen Symlinks für Scripts
│   └── script.reds → ../../.mods/ModName/r6/scripts/script.reds
├── bin/x64/plugins/              # Frameworks (ECHTE KOPIEN, nicht Symlinks)
│   └── cyber_engine_tweaks.asi   # CET — direkt kopiert
├── red4ext/                      # RED4ext — direkt kopiert
└── ...                           # Original-Spieldateien
```

---

## 4. Mod-Ordner Struktur (KRITISCH)

**Jede Mod in `.mods/` MUSS die gleiche Ordnerstruktur haben wie sie im Game-Verzeichnis landen soll.**

Beispiel für eine Cyberpunk-Mod:
```
.mods/Blur Begone/
├── archive/pc/mod/           # ← DIESE Struktur ist PFLICHT
│   └── blur_begone.archive
└── meta.ini
```

Der Deployer erstellt einen Symlink:
```
Game-Dir/archive/pc/mod/blur_begone.archive → .mods/Blur Begone/archive/pc/mod/blur_begone.archive
```

**FALSCH wäre:**
```
.mods/Blur Begone/
├── blur_begone.archive       # ← FALSCH! Datei liegt direkt im Root
└── meta.ini
```
Das würde einen Symlink direkt im Game-Root erstellen — das zerstört das Game-Verzeichnis.

**Die `_flatten_single_subfolder()`-Funktion darf NIEMALS die Mod-Ordnerstruktur verändern wenn sie Game-relevante Unterordner enthält (archive/, bin/, r6/, red4ext/, mods/, engine/).**

---

## 5. Deploy-Mechanismus

**⚠️ SCHUTZREGEL: Der Deploy-Mechanismus (Symlinks, Kopien, Manifest, Purge) darf NICHT ohne ausdrückliche Zustimmung von Marc geändert werden. Jede Änderung am Deployer muss vorher besprochen und genehmigt werden.**

### Ablauf beim Game-Start
1. `silent_purge()` — Entfernt alle alten Symlinks (liest Manifest)
2. `silent_deploy()` — Erstellt neue Symlinks für alle aktiven Mods
3. Spiel wird gestartet

### Deploy-Logik (`mod_deployer.py`)
```
Für jede aktive Mod (reversed, höchste Priorität zuletzt):
  Für jede Datei in .mods/ModName/:
    Berechne relativen Pfad (z.B. archive/pc/mod/datei.archive)
    Gleiche die Schreibweise an (CaseIndex)
    Ziel = Game-Dir + relativer Pfad
    Wenn Ziel eine echte Datei ist → ÜBERSPRINGE (Safety Rule, AUSSER Frameworks)
    Wenn Ziel ein Symlink ist → Entferne (niedrigere Priorität)
    Prüfe ob Pfad in GameCopyDeployPaths liegt → JA: Kopiere (shim_copy) / NEIN: Symlink
    Erstelle Symlink oder Kopie: Ziel → Quelle in .mods/
```

**Hinweis:** Es gibt keinen Whitelist-Filter für Ordnernamen. Alle Dateien aus aktivierten Mods werden deployed (wie in v0.1.0). Metadata-Dateien (`meta.ini`, `codes.txt`) werden übersprungen.

### Groß-/Kleinschreibung im Zielpfad (`case_paths.py`, seit 28.08.2026)
Unter Windows sind `meshes` und `Meshes` derselbe Ordner, auf ext4 zwei
verschiedene. Bringt eine Mod beide Schreibweisen mit — etwa aus zwei Optionen
eines FOMOD-Installers — oder schreiben zwei Mods denselben Ordner
unterschiedlich, liegen im Spiel zwei Ordner nebeneinander und die Hälfte der
Dateien bleibt unsichtbar.

`CaseIndex` gleicht den **Zielpfad** an, bevor er ins Manifest geht: Für jede
Ebene gilt die Schreibweise, die im Ziel schon liegt; gibt es sie noch nicht,
bleibt die gewünschte und wird für die nächste Mod vorgemerkt. Der Index hält
die Namen je Ordner im Speicher — ohne das wäre die Auflösung quadratisch.

**Wo `CaseIndex` benutzt wird** (nicht nur der Deployer):

| Stelle | Wogegen wird aufgelöst |
|---|---|
| `mod_deployer.py` | Spielordner bzw. Trenner-Zielpfad |
| `overlay_staging.py` | erst Spielordner, dann die Schicht |
| `mod_deployer._write_archive_load_order` / `overlay_deployer` | Ordner der Archiv-Ladeliste |
| `fomod_parser.assemble_fomod_files` | der frisch angelegte Zielordner |
| `ba2_packer._stage_mod_files` | die beiden Staging-Ordner |
| `mainwindow._path_matches` / `_fw_uninstall` | Spielordner (Framework-Erkennung) |

Wichtige Festlegungen:
- **Bestehende Mod-Ordner werden nicht verändert.** In `.mods/` wird nichts
  verschoben, umbenannt oder gelöscht — ein Fehler hier kann keine Dateien
  kosten (Regel 2 in Abschnitt 9 bleibt gültig). Nebeneffekt: bereits kaputt
  installierte Mods sind ohne Neuinstallation repariert.
  **Ausnahme:** `assemble_fomod_files` gleicht beim Zusammenbau an. Dort
  entsteht der Ordner in diesem Aufruf gerade erst; ohne die Angleichung
  landen zwei Optionen, die dieselbe Datei unterschiedlich schreiben, beide
  im Mod — und welche im Spiel gilt, entschiede das Dateisystem statt der
  FOMOD-Priorität.
- **Bei Frameworks weicht nur der Dateiname zurück, nie der Ordner.** Bei
  Cyberpunk stehen alle Loader in `GameDirectInstallMods`; ohne Angleichung
  entstünden `RED4ext/` und `red4ext/` nebeneinander. Weicht nur die
  Schreibweise des **Dateinamens** ab und zeigt sie auf eine echte
  Spieldatei, gilt der Name aus dem Archiv: Ein `version.dll`, das auf ein
  vorhandenes `Version.dll` gezogen wird, kostet beim Zurückschreiben die
  Originaldatei des Spiels. Den ganzen Pfad zurückzunehmen wäre falsch —
  das zerreißt das Framework auf zwei Ordner.
- **Beide Deploy-Wege, an derselben Stelle und mit derselben Regel.** Symlink
  (`mod_deployer.py`) und OverlayFS (`overlay_staging.py`) gleichen **vor** der
  Archiv-Nummerierung an, sonst entstünden `001_x.pak` und `001_X.pak`. Beim
  Overlay wird gegen den echten Spielordner aufgelöst und erst danach gegen die
  Schicht: Der Kernel legt nur buchstabengleiche Ordner zusammen.
- **Ein Ziel, ein Eintrag.** Bringt eine Mod dieselbe Datei in zwei
  Schreibweisen mit, zeigen beide auf dasselbe Ziel. Sie darf nur einmal
  verbucht werden — sonst räumt die Zähler-Bereinigung
  (`_drop_superseded_numbered` bzw. der `nummerierte`-Block im Staging) genau
  die Datei weg, die gerade entstanden ist. Dafür sorgen
  `_drop_duplicate_links()` und das `gelegt`-Set.
- Alles, was **nach** der Angleichung auf dem Pfad arbeitet, muss
  schreibweise-unabhängig vergleichen: `GameCopyDeployPaths`, der
  Konflikt-Scanner und beide Schreiber der Archiv-Ladeliste tun das.
- `apply_data_path()` erkennt das Data-Präfix ebenfalls unabhängig von der
  Schreibweise und setzt die Fassung aus der Spiel-Konfiguration durch, sonst
  landet ein Archiv mit `data/` unter `Data/data/`.
- Nebenwirkung: Bringt eine Mod eine Datei mit, die im Spiel bereits unter
  anderer Schreibweise als **echte Datei** liegt, greift jetzt die Schutzregel
  („niemals eine echte Spieldatei überschreiben"): die Datei wird übersprungen
  und über `skipped_real_files` gemeldet. Vorher wurde sie still in einen
  zweiten Ordner gelegt, wo das Spiel sie ohnehin nicht gefunden hätte.
  **Das weicht von der Referenz ab** — dort bekommt der Spielordner Priorität 0
  und Mods `priority + 1` (`directoryrefresher.cpp`), die Mod gewinnt also.
  Anvils Schutzregel (Abschnitt 9, Regel 1) wiegt hier schwerer; der
  Unterschied ist gewollt, nicht übersehen.
- Ordner-Mods (LML, REDmod) hängen als **ganzer Ordner** im Spiel und laufen an
  der Dateischleife vorbei. Ihr Zielordner wird deshalb einmal vor der
  Mod-Schleife angeglichen (`lml_rel` / `redmod_rel` in `mod_deployer.py`).

### GameCopyDeployPaths (neu seit 20.03.2026)
Manche Programme (z.B. CET's Lua VM) können Linux-Symlinks nicht durch Wine's S:-Drive folgen. Für diese Pfade werden Dateien als echte Kopien statt Symlinks deployed.

- Typ im Manifest: `shim_copy` (wird beim Purge entfernt)
- Konfiguration pro Game-Plugin: `GameCopyDeployPaths = ["bin/x64/plugins/cyber_engine_tweaks"]`
- Gleiche Purge-Logik wie der F4SE Proton Shim

### Priorität
- modlist.txt: Erste Mod = höchste Priorität (oben in GUI)
- Deployer reversed die Liste intern → "last wins"
- Bei Dateikonflikten gewinnt die Mod mit der höchsten Priorität

### Purge-Logik
- Liest `.deploy_manifest.json`
- Entfernt alle Symlinks die auf `.mods/` zeigen
- Entfernt `shim_copy`-Dateien (CET-Lua-Mods, Proton-Shims)
- Entfernt leere Verzeichnisse die beim Deploy erstellt wurden
- Framework-Kopien (type: "copy") werden NICHT entfernt

---

## 6. Frameworks (Direct-Install)

**⚠️ SCHUTZREGEL: Der Deploy-Mechanismus für Frameworks (Kopien, Erkennung, Installation) darf NICHT ohne ausdrückliche Zustimmung von Marc geändert werden.**

Frameworks (CET, RED4ext, ArchiveXL, etc.) werden ANDERS behandelt als normale Mods:

- Sie werden direkt ins Game-Verzeichnis KOPIERT (nicht per Symlink)
- Sie werden beim Purge NICHT entfernt
- Sie gehören NICHT in `.mods/`
- Sie gehören NICHT in die modlist.txt
- Sie werden im Downloads-Tab NICHT als "installiert" markiert wenn ein .mods/-Ordner existiert
- Sie werden im Frameworks-Bereich angezeigt (unten in der Mod-Liste)
- Die Erkennung ob ein Archiv ein Framework ist geschieht über `is_framework_mod()` mit Datei-Patterns
- Frameworks dürfen echte Dateien im Game-Verzeichnis überschreiben (Safety-Check wird bypassed)
- Der `root/`-Prefix (MO2 RootBuilder-Pattern) wird automatisch gestrippt
- Frameworks werden IMMER deployed, unabhängig von `active_mods.json` (über `GameDirectInstallMods`)
- Bei Neuinstallation eines Frameworks kommt ein Update-Dialog zur Bestätigung

**WICHTIG:** Die Framework-Erkennung muss VOR dem Flatten des Archivs stattfinden, weil Flatten die Patterns zerstören kann.

**WICHTIG:** Framework-Reinstall (`_fw_reinstall`) nutzt den konfigurierten Downloads-Pfad und durchsucht Unterordner (nicht nur `.downloads/`).

---

## 6b. Charakter-Presets

Ein Preset (z.B. ACU bei Cyberpunk) ist eine Einstellungsdatei, die ein
Framework einliest — keine Mod im ueblichen Sinn. Anvil baut daraus trotzdem
eine **gewoehnliche Mod** in `.mods/`, mit dem Zielpfad schon im Ordner:

```
.mods/ACU-Preset - Grace (female)/
  bin/x64/plugins/cyber_engine_tweaks/mods/
    AppearanceChangeUnlocker/character-presets/female/Grace.preset
```

Gruende: Der gewoehnliche Deploy bringt sie ohne Sonderweg an die richtige
Stelle, und ein Update des Frameworks wirft sie nicht weg — was passierte,
schriebe man sie in dessen Ordner hinein.

- Presets stehen in der **modlist.txt** und in **active_mods.json** wie jede
  andere Mod. Ohne Eintrag in der modlist.txt werden sie nie ausgerollt
  (`mod_deployer.deploy()` liest die Liste).
- **Nur die Anzeige** ist anders: sie werden aus der Mod-Liste herausgefiltert
  und in einem eigenen Bereich darunter gezeigt (Gegenstueck zum
  Frameworks-Bereich). Zustaendig ist `MainWindow._split_presets()`.
- Die **Erkennung entscheidet der Inhalt**, nicht der Name und nicht der
  Trenner: `character_presets.is_preset_mod()` verlangt, dass alle Dateien der
  Mod die Preset-Endung tragen UND unter dem Zielpfad der Preset-Art liegen.
  Eine Mod mit zusaetzlichem `.archive` greift ins Spiel ein und bleibt eine
  gewoehnliche Mod.
- Welche Preset-Arten ein Spiel kennt, sagt `plugin.get_preset_kinds()`. Leer
  heisst: der Bereich existiert dort gar nicht.
- Die Erkennung liest die **zwischengespeicherte Dateiliste** aus
  `.modindex.json` (siehe 10.6). Ist der Index leer oder veraltet, erscheint
  das Preset wieder in der Mod-Liste — ein bewusster, unschaedlicher Rueckfall.
- Von Anvil selbst angelegte Dateien (`meta.ini`, `codes.txt`,
  `fomod_choices.json`) und Punktdateien zaehlen bei der Erkennung nicht mit.
  Die Liste muss zu `mod_deployer._SKIP_FILES` passen; ein Test haelt beide
  Mengen gleich.
- Beim Umsortieren haengt ein Preset an seinem vorherigen **sichtbaren
  Vorgaenger** (`merge_hidden_order()`), nicht am Trenner. Zieht man
  ausgerechnet die Mod ueber ihm woanders hin, wandert es mit. Fuers
  Ausrollen folgenlos — Presets kollidieren mit nichts.
- Im Bereich gibt es nur **Ein/Aus, Ordner oeffnen und Loeschen**. Umbenennen,
  Eigenschaften, Kategorien und das Verschieben in der Reihenfolge sind fuer
  Presets nicht erreichbar. Bewusste Einschraenkung, kein Versehen.

---

## 7. modlist.txt

### Format (v2)
```
# Managed by Anvil Organizer v2
+wichtige Reihenfolge_separator
+Preem Fixes - Cloth
+Blur Begone
+Body_separator
+VTK Vanilla HD - Head
```

- Erste Zeile = höchste Priorität (oben in GUI, gewinnt Konflikte)
- Trenner stehen VOR ihren Mods (gleiche Reihenfolge wie GUI)
- `+` Prefix = Mod ist in der Liste (Aktiv-Status kommt aus active_mods.json)
- Frameworks stehen NICHT in der modlist.txt

### active_mods.json (pro Profil)
```json
["Blur Begone", "Preem Fixes - Cloth", "VTK Vanilla HD - Head"]
```
- Set von Mod-Ordnernamen die aktiv sind
- Muss bei JEDEM Rename und Delete in ALLEN Profilen aktualisiert werden

---

## 8. Separatoren

- Ordner in `.mods/` mit Suffix `_separator` (z.B. `naked_separator/`)
- Werden vom Deployer ÜBERSPRUNGEN (keine Symlinks)
- Können nicht aktiviert/deaktiviert werden
- Dienen nur zur visuellen Gruppierung in der GUI
- Beim Sortieren der Mod-Liste bleiben sie als Überschriften stehen; sortiert wird innerhalb ihres Blocks (siehe 8b)
- Kompatibel mit MO2-Format

---

## 8b. Mod-Liste und Seitenleiste: Sortieren, Spalten, Layout

Seit 14.09.2026 (#111, #112).

### Mod-Liste: Sortieren ist nur Anzeige (`mod_list.py`)

- Sortiert wird ausschließlich die Abbildung im `ModListProxyModel`.
  `ModListModel._rows`, Prioritäten, modlist.txt, active_mods.json und die
  Deploy-Reihenfolge ändern sich durch Sortieren **nie**. Das Quellmodell hat
  keine eigene `sort()`-Methode.
- **Natürliche Reihenfolge = Priorität aufsteigend.** Der Proxy steht dann auf
  `sortColumn() == -1` (Quellreihenfolge, kein `lessThan`). Das ist der Standard.
- **Sortiert wird innerhalb der Trenner-Blöcke.** Trenner bleiben in ihrer
  Reihenfolge als Überschriften stehen. Block = nächster Trenner **oberhalb** in
  Quellreihenfolge; Mods vor dem ersten Trenner bilden einen eigenen Block ganz
  oben. Die Regel gilt für jede Spalte, auch für Priorität absteigend — dort
  drehen sich nur die Mods im Block. Leere Werte stehen in beiden Richtungen am
  Ende des Blocks.
- **Gruppen als Einheit:** Eine Mod-Gruppe wird mit dem Wert ihres Gruppenkopfs
  einsortiert, die Mitglieder folgen direkt dahinter in Quellreihenfolge — aber
  nur im selben Block. Ein Mitglied in einem anderen Block wird dort nach seinem
  eigenen Wert einsortiert.
- Die Ränge baut `_build_ranks()` einmal je Sortierung aus
  `ModListModel.sort_value()`. Kein Plattenzugriff beim Sortieren.
- **Verschieben nur bei Priorität aufsteigend.** Die einzige Abfrage dafür ist
  `is_priority_order()` (Proxy, von `ModListView` durchgereicht). Liefert sie
  `False`, sind gesperrt: Ziehen (`_DropTreeView.startDrag` sendet
  `reorder_blocked` → Hinweis in der Statusleiste), Ablegen von Mod-Zeilen
  (`canDropMimeData`/`dropMimeData` im Proxy) und „In Trenner verschieben"
  (Menüpunkt ausgegraut, `_ctx_move_to_separator` bricht ab). Ein Archiv, das
  von außen auf die sortierte Liste fällt, wird normal installiert; die
  Ablagestelle wird ignoriert.
- Ansichtszeilen immer über `mapToSource` in Quellzeilen umrechnen —
  Ansichtszeile = Quellzeile gilt nur bei Priorität aufsteigend (Regel 9.10).
- **Einklappen** (`_DropTreeView._collapse_allowed()`): Bei Priorität
  aufsteigend gilt die Einstellung `ModList/collapsible_asc`, bei Priorität
  absteigend `ModList/collapsible_dsc`. Bei jeder anderen Spalte folgt das
  Einklappen der Einstellung für aufsteigend — die Blöcke bleiben ja erhalten.
- **Gespeichert** (global, nicht pro Instanz, `AnvilOrganizer.conf`):
  `modlist/sort_column` (stabiler Spaltenname, z. B. `version`),
  `modlist/sort_order` (`asc`/`desc`) und `modlist/column_visible/<name>`.
  Bewusst eigene Schlüssel statt `QHeaderView::saveState` (QTBUG-52436, siehe
  `persistent_header.py`).

### Mod-Liste: Spalten

- Rechtsklick auf den Kopf öffnet in beiden Designs das Spaltenmenü: „Nach
  Priorität sortieren" und je Spalte ein Häkchen. Schalter, Name und Priorität
  sind nicht ausblendbar — ohne Priorität gäbe es keinen Weg zurück in die
  Ordnung, in der man ziehen kann. Wird die gerade sortierte Spalte
  ausgeblendet, springt die Sortierung auf Priorität aufsteigend. Die
  Schalter-Spalte ist nicht sortierbar.
- Zusatzspalten hängen hinten an (die Nummern 0–6 bleiben stabil), sind
  standardmäßig aus und kosten keinen neuen Plattenzugriff:

| Spalte | Konstante | Datenquelle |
|---|---|---|
| Installiert am | `COL_INSTALLED_AT` | meta.ini `installDate` (`ModEntry.install_date`, beim Zeilenbau einmal in einen Zeitstempel umgerechnet) |
| Größe | `COL_SIZE` | `ModEntry.total_size` aus der ModIndex-Statistik (`.modindex.json`) |
| Download-Datum | `COL_DOWNLOAD_DATE` | Archiv laut meta.ini `installationFile`, ohne Treffer über den Archivnamen Rückfall auf den Mod-Ordner aus der Archiv-`.meta`; Werte aus dem ohnehin laufenden Downloads-Scan, nachgereicht per Signal `GamePanel.downloads_scanned` → `ModListModel.set_archive_stats()`; fehlt das Archiv, bleibt das Feld leer |
| Archivgröße | `COL_ARCHIVE_SIZE` | wie Download-Datum (beide lesen über `ModListModel.archive_info()`) |

- **Spaltenbreiten klassisch:** `PersistentHeader` speichert wie bisher unter
  `modlist/column_widths`. Eine eingeblendete Spalte bekommt mindestens ihre
  Standardbreite; gespeicherte Breiten `<= 0` werden beim Laden übersprungen.
  Für ausgeblendete Spalten bleibt die zuletzt gespeicherte Breite stehen (es
  wird keine 0 geschrieben).
- **Spaltenbreiten modern = reine Anzeige:** Der `PersistentHeader` der
  Mod-Liste wird modern weder gelesen noch geschrieben (wie `_ph_downloads` /
  `_ph_saves` in der Seitenleiste); klassisch gespeicherte Breiten bleiben
  unangetastet. Jede feste Spalte ist mindestens so breit wie ihr Kopftitel in
  der aktiven Sprache (Versalien) plus Sortierpfeil und Innenabstand —
  gemessen über `QFontMetrics`, neu bei Sprach- und Themewechsel.
- **Sortierpfeil modern** (`anvil/styles/header_arrow_style.py`): Die Köpfe
  haben modern keine Trennlinien, am Spaltenrand las sich der Pfeil als Pfeil
  der Nachbarspalte. `HeaderArrowStyle` (`QProxyStyle`) setzt ihn direkt neben
  den Titel; `apply_header_arrow_style()` hängt ihn modern an den Kopf der
  Mod-Liste und die vier Seitenleisten-Köpfe und nimmt ihn klassisch wieder ab.
  Der Stil ist **Kind des Kopfes** — stirbt er vorher, stürzt das Zeichnen ab.
  Die QSS-Regel für `::up-arrow`/`::down-arrow` gilt modern nur in Dialogen
  (`QDialog QHeaderView::…`): Hat eine Pfeil-Regel Geometrie, fragt Qt den Stil
  nicht mehr — eine allgemeine Regel setzt den Pfeil wieder an den Rand.
  Breiten dazu: `title_arrow_width()`.
- **BG3-Weiche:** `_apply_instance` ruft im BG3-Zweig direkt vor
  `_apply_bg3_instance` `set_view_features_enabled(False)` auf, im Standardpfad
  und im Pfad ohne Instanz `True`. In BG3-Instanzen: Kopf nicht klickbar, kein
  Pfeil, kein Spaltenmenü, Standardspalten, Priorität aufsteigend, nichts wird
  gespeichert. Die `bg3_*`-Dateien und `_apply_bg3_instance` selbst bleiben
  unberührt.
- Frameworks- und Presets-Bereich sind nicht sortierbar (Position = Ladeindex).

### Seitenleiste: Sortieren (`game_panel.py`)

- Spielstände, Daten, Downloads und Plugins sortieren per Klick auf den Kopf
  (Pfeil, zweiter Klick dreht). **Nicht gespeichert** — nach dem Neustart gilt
  der Standard. Kein Spaltenmenü.
- **Spielstände** (Standard: Datum absteigend) und **Daten** (Standard:
  Einfüge-Reihenfolge) sortieren über Rohwerte in `UserRole`
  (`_SortKeyTreeItem`: Zeitstempel, Bytes), nicht über den angezeigten Text.
  Im Daten-Tab stehen Ordner in jeder Spalte und Richtung vor Dateien.
- **Downloads:** keine Qt-Sortierung — die Ordner-Trennzeilen hängen per
  `setSpan` an ihrer Zeilennummer. `_sort_download_rows()` stellt die Archive
  **an Ort und Stelle innerhalb ihrer Ordner-Gruppe** um (Wurzel-Archive bleiben
  oben). Trennzeilen und Zeilen laufender Downloads (`_active_dl_rows`) bleiben
  stehen, Ausblenden und Einklappen wandern mit. Beim Neuaufbau
  (`refresh_downloads`) werden laufende Downloads nur zurückgeholt — und ein
  wartender Download, der erst nach einem Instanzwechsel startet, bekommt nur
  eine Zeile (`_on_dm_started`) —, wenn ihr Ziel (`save_path`) im aktuellen
  Download-Ordner liegt (`_in_downloads_folder`). Ist ein Speicherort der
  Instanz nicht erreichbar (z. B. Laufwerk nicht eingehängt), bekommt der
  `DownloadManager` den eigenen Download-Ordner nur, wenn es ihn gibt; sonst
  zeigt er auf keinen (`clear_downloads_dir()` — `set_downloads_dir()` legte ihn
  sonst unter dem Mountpunkt an), und ein Nexus-Download wird mit
  `status.no_downloads_folder` abgelehnt.
- **Plugins** (Standard: Index aufsteigend = Ladereihenfolge): sortiert nur per
  `sortItems`, kein `setSortingEnabled`. Index aufsteigend stellt die
  Ladereihenfolge über die beim Füllen gemerkte Position wieder her. In jeder
  anderen Sortierung ist Ziehen/Ablegen gesperrt (`order_locked`, Hinweis über
  `reorder_blocked`).
- **Feste Regel:** plugins.txt wird aus der **Reihenfolge des Baums**
  geschrieben. Deshalb bricht `_persist_plugin_tree_order()` in der ersten
  Zeile ab, solange nicht nach Index aufsteigend sortiert ist
  (`_plugins_in_load_order()`). Ohne diese Sperre überschreibt ein Drop in
  einer Namenssortierung die Ladereihenfolge (Regel 9.10).
- Feste Spalten (Plugins-Index; modern auch Spielstände-Datum und
  Downloads-Status) sind mindestens so breit wie Titel + Pfeil + Abstand in der
  aktiven Sprache.

### Layout: Hauptsplitter (`mainwindow.py`)

- Mod-Liste und rechte Seitenleiste teilt der Splitter `mainSplitter`
  (objectName; Stand in `splitter/state`). `_apply_splitter_locks()` läuft
  **nach** `restoreState`, weil der gespeicherte Stand Griffbreite und
  Zusammenklappbarkeit mitbringt.
- **Modern ist die Seitenleiste ziehbar:** Mindestbreite `PANEL_MIN_WIDTH = 340`
  (`game_panel.py`, einzige Quelle — deutsche Knopftexte), kein Maximum.
  Greiffläche 6 px (`_MAIN_HANDLE_MODERN`), sichtbar bleibt die 1-px-Linie
  (QSS `QSplitter#mainSplitter::handle:horizontal`, Hover `accent_soft`). Keine
  Seite klappt weg; beim Vergrößern des Fensters wächst nur die Mod-Liste.
- Ein gespeicherter Stand unter 340 px wird auf 340 geklemmt. Die Klemme liest
  die Konstante, nicht `minimumWidth()` — beim Live-Themewechsel läuft sie vor
  `GamePanel.apply_theme_metrics()`. Erststart modern ohne gespeicherten Stand:
  340 px.
- **Filter-Splitter modern fest:** Griff gesperrt, 1-px-Linie, wie bisher.
- Klassisch verhalten sich beide Splitter wie vorher: Griffbreite aus dem Stil,
  frei ziehbar, zusammenklappbar.
- Die allgemeine Regel `QSplitter::handle:horizontal` (1 px) trifft auch
  Dialog-Splitter — verbreitert wird nur über `#mainSplitter`.

---

## 9. Was NIEMALS passieren darf

1. **NIEMALS** Mod-Dateien direkt ins Game-Verzeichnis kopieren (nur Symlinks, außer Frameworks und GameCopyDeployPaths)
2. **NIEMALS** die Ordnerstruktur in `.mods/` verändern (Flatten nur für den obersten Wrapper-Ordner des Archivs, NICHT für Game-Verzeichnisse wie archive/, bin/, r6/). Gilt für **bestehende** Mod-Ordner; wie ein Mod beim Installieren erst zusammengebaut wird, regelt Abschnitt 5 (Groß-/Kleinschreibung)
3. **NIEMALS** Frameworks in `.mods/` oder modlist.txt ablegen
4. **NIEMALS** modlist.txt ändern ohne auch active_mods.json zu aktualisieren (bei Rename/Delete)
5. **NIEMALS** Legacy-API (per-Profile modlist.txt) verwenden — immer globale API
6. **NIEMALS** den Deploy-Mechanismus (Symlinks, Kopien, Manifest, Purge, Frameworks) ändern ohne ausdrückliche Zustimmung von Marc. Das schließt ein: mod_deployer.py, GameCopyDeployPaths, GameDirectInstallMods, install_framework(), die Purge-Logik, und alles was bestimmt wie Dateien ins Game-Verzeichnis gelangen.
7. **NIEMALS** die Mod-Ordnerstruktur durch Flatten zerstören
8. **NIEMALS** einen Eintrag, der nur aus der ANZEIGE genommen wird (gesperrte Frameworks, Presets), beim Umsortieren seine Position in der modlist.txt verlieren lassen — siehe `merge_hidden_order()`
9. **NIEMALS** Code ändern ohne vorher MO2-Referenz zu lesen (`/home/mob/Projekte/Fremd-Mod Manager/mo2-referenz/src/`)
10. **NIEMALS** eine Reihenfolge (modlist.txt, plugins.txt) aus einer sortierten Ansicht schreiben. Mod-Liste: Ansichtszeilen immer über `mapToSource` in Quellzeilen umrechnen, Verschieben nur solange `is_priority_order()` gilt. Plugins-Tab: `_persist_plugin_tree_order()` bricht in der ersten Zeile ab, solange nicht nach Index aufsteigend sortiert ist — diese Sperre darf nicht entfernt werden (siehe 8b)

---

## 10. Bekannte Unterschiede zu MO2 (bewusst anders)

1. **Physisches Deploy statt VFS** — Linux hat kein USVFS. Symlinks sind die Alternative.
2. **Getrennte Dateien** — modlist.txt (Reihenfolge) + active_mods.json (Aktiv-Status). Ermöglicht globale Reihenfolge mit profil-spezifischem Aktiv-Status.
3. **modlist.txt nicht invertiert** — Einfacher zu lesen. Deployer reversed intern.
4. **Framework Direct-Install** — MO2 verwaltet keine Frameworks. Anvil kopiert sie ins Game-Dir.
4b. **Eigene Bereiche statt einer Liste** — MO2 zeigt jede Mod in einer einzigen Liste und filtert hoechstens. Anvil zieht ganze Mod-Klassen (Frameworks, Charakter-Presets) in eigene Bereiche unter der Liste.
5. **Persistent Deploy** — Symlinks bleiben nach Game-Ende bestehen (kein VFS das beendet wird).
6. **Zwischengespeicherte Dateilisten** — MO2 liest den Mod-Baum bei jedem Refresh neu
   (`DirectoryRefresher::refresh()`). Anvil merkt sich die Dateiliste je Mod in
   `.modindex.json`, sonst dauert der Start bei mehreren hundert Mods zu lange.
   Ob eine Mod neu eingelesen werden muss, entscheidet ein Abdruck ueber alle
   Ordner der Mod (Pfad + Aenderungszeit, blake2b). Die Zeit des Wurzelordners
   allein genuegt nicht — eine Datei, die in einem Unterordner umbenannt wird,
   aendert sie nicht. Nicht erkannt wird ein an Ort und Stelle ueberschriebener
   Dateiinhalt; die Dateiliste stimmt dann trotzdem, nur die Groessenangabe nicht.
   Der Deployer prueft zusaetzlich vor jeder Mod (`ModIndex.refresh()`) und meldet
   ueber `DeployResult.missing_sources`, wenn eine Mod nicht vollstaendig ins Spiel
   gelangt ist. Das blockiert den Spielstart bewusst **nicht**.
7. **Zielpfade nach Schreibweise angeglichen** — kein Unterschied im Ansatz,
   sondern derselbe Mechanismus an anderer Stelle. Die Referenz loest die
   Schreibweise in ihrem virtuellen Baum auf (`directoryentry.cpp`,
   `getSubDirectory`) und liest den Spielordner zuerst ein
   (`directoryrefresher.cpp`) — `CaseIndex` macht beides genauso, nur auf dem
   echten Dateisystem, weil es unter Linux keinen virtuellen Baum gibt.
   Siehe Abschnitt 5.
8. **Sortieren ist nur Anzeige, Trenner bleiben stehen** — Die Referenz
   schaltet bei jeder Sortierung außer Priorität auf eine flache Liste und
   sortiert Trenner wie Mods mit (`modlistview.cpp`); Ablegen verbietet sie nur,
   wenn nicht nach der Prioritätsspalte sortiert ist (`modlistsortproxy.cpp`).
   Anvil sortiert innerhalb der Trenner-Blöcke, dreht bei Priorität absteigend
   nur die Mods im Block und sperrt Verschieben bei **jeder** Sortierung außer
   Priorität aufsteigend. Sortierung und Spaltenwahl liegen in eigenen
   Schlüsseln (`modlist/*`) statt im `QHeaderView::saveState`-Stand.
   Siehe Abschnitt 8b.
9. **Plugins-Tab: sichtbare Reihenfolge = Ladereihenfolge** — In der Referenz
   liegt die Ladereihenfolge im Modell, die Ansicht sortiert frei
   (`pluginlist.cpp`, `pluginlistsortproxy.cpp`). In Anvil ist der Baum selbst
   die Quelle für plugins.txt; deshalb die Schreibsperre in
   `_persist_plugin_tree_order()` (Regel 9.10). Spielstände sind sortierbar,
   obwohl die Referenz das verhindert (`savestab.cpp`: Zeilenindex =
   Listenindex) — in Anvil liest nichts die Spielstände über den Zeilenindex.

---

## 11. MO2-Referenz

Der MO2-Quellcode liegt in `/home/mob/Projekte/Fremd-Mod Manager/mo2-referenz/src/`. Wichtige Dateien:

| MO2-Datei | Anvil-Äquivalent | Beschreibung |
|-----------|-----------------|-------------|
| `modlist.cpp` | `mod_list_io.py` | modlist.txt lesen/schreiben |
| `modinforegular.cpp` | `mod_entry.py` | Mod-Metadaten, Rename |
| `modlistviewactions.cpp` | `mainwindow.py` | Kontextmenü-Aktionen |
| `usvfsconnector.cpp` | `mod_deployer.py` | Deploy-Mechanismus |
| `installationmanager.cpp` | `mod_installer.py` | Mod-Installation |
| `profile.cpp` | Profil-Logik in `mainwindow.py` | Profil-Verwaltung |
| `modlistsortproxy.cpp` | `mod_list.py` (`ModListProxyModel`) | Sortieren/Filtern der Mod-Liste |
| `pluginlistsortproxy.cpp` | `game_panel.py` (`_apply_plugins_sort`) | Sortieren im Plugins-Tab |

**REGEL: Bevor Code an Mod-Verwaltung, Deploy, oder modlist.txt geändert wird, MUSS die entsprechende MO2-Datei gelesen werden.**
