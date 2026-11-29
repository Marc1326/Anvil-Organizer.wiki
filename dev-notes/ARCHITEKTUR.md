# Anvil Organizer — Architektur-Dokumentation

**Letzte Aktualisierung:** 2026-11-29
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
│   ├── FomodMod/
│   │   └── fomod_choices.json    # Gewählte Installer-Optionen (nur FOMOD-Mods)
│   └── ...
├── .profiles/                    # Profile
│   ├── modlist.txt               # GLOBALE Mod-Reihenfolge (für alle Profile)
│   ├── framework_state.json      # Frameworks: gesperrt / an-aus / Version (siehe 6)
│   ├── Default/
│   │   ├── active_mods.json      # Welche Mods aktiv sind (pro Profil)
│   │   ├── plugins.txt           # Plugin-Reihenfolge + an/aus (Bethesda-Spiele)
│   │   ├── groups.json           # Mod-Gruppen in Trennern
│   │   ├── shared_mods.json      # NUR in Default: Mods für andere Profile (siehe 6c)
│   │   ├── mod_owners.json       # NUR in Default: welche Mod welchem Profil gehört (siehe 6d)
│   │   └── game_settings/        # Kopie der Spiel-INIs des Profils (siehe 7c)
│   ├── Vanilla/
│   │   └── active_mods.json
│   └── ...
├── .downloads/                   # Heruntergeladene Archive
├── .backups/                     # Sicherungen backup_JJJJ_MM_TT_hh_mm_ss.zip (höchstens 10, siehe 7b)
├── .overwrite/                   # Schreibschicht im OverlayFS-Betrieb (beim Symlink-Deploy ungenutzt)
├── .deploy_manifest.json         # Tracking aller erstellten Symlinks
├── .modindex.json                # Zwischengespeicherte Dateilisten je Mod
├── categories.json               # Kategorien
└── properties.json               # Eigene Eigenschaften (Filter-Marker)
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

### Deploy-Logik (`ModDeployer.deploy()` in `anvil/core/_mod_deployer/deploy.py`)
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
| `_mod_deployer/deploy.py` | Spielordner bzw. Trenner-Zielpfad |
| `overlay_staging.py` | erst Spielordner, dann die Schicht |
| `ModDeployer._write_archive_load_order` (`_mod_deployer/load_order.py`) / `overlay_deployer` | Ordner der Archiv-Ladeliste |
| `fomod_parser.assemble_fomod_files` | der frisch angelegte Zielordner |
| `ba2_packer._stage_mod_files` | die beiden Staging-Ordner |
| `_mainwindow/helpers._path_matches` / `_mainwindow/framework_menu._fw_uninstall` | Spielordner (Framework-Erkennung) |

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
  (`_mod_deployer/deploy.py`) und OverlayFS (`overlay_staging.py`) gleichen **vor** der
  Archiv-Nummerierung an, sonst entstünden `001_x.pak` und `001_X.pak`. Beim
  Overlay wird gegen den echten Spielordner aufgelöst und erst danach gegen die
  Schicht: Der Kernel legt nur buchstabengleiche Ordner zusammen.
- **Ein Ziel, ein Eintrag.** Bringt eine Mod dieselbe Datei in zwei
  Schreibweisen mit, zeigen beide auf dasselbe Ziel. Sie darf nur einmal
  verbucht werden — sonst räumt die Zähler-Bereinigung
  (`_drop_superseded_numbered` in `_mod_deployer/load_order.py` bzw. der
  `nummerierte`-Block im Staging) genau die Datei weg, die gerade entstanden
  ist. Dafür sorgen `_drop_duplicate_links()` (`_mod_deployer/deploy.py`) und
  das `gelegt`-Set.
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
  Mod-Schleife angeglichen (`lml_rel` / `redmod_rel` in `_mod_deployer/deploy.py`).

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
- Frameworks in `.mods/` gehen unabhängig von `active_mods.json` ins Spiel (über `GameDirectInstallMods`) —
  **außer** sie sind in `framework_state.json` abgeschaltet (`active: false`): dann überspringt der
  Deployer ihre Mod-Ordner (`_refresh_skipped_mods()` → `set_skipped_mods()`). Von Hand ins Spiel
  kopierte Frameworks fasst der Schalter nicht an.
- Bei Neuinstallation eines Frameworks kommt ein Update-Dialog zur Bestätigung

**WICHTIG:** Die Framework-Erkennung muss VOR dem Flatten des Archivs stattfinden, weil Flatten die Patterns zerstören kann.

**WICHTIG:** Framework-Reinstall (`_fw_reinstall`) nutzt den konfigurierten Downloads-Pfad und durchsucht Unterordner (nicht nur `.downloads/`).

### framework_state.json (`anvil/core/framework_state.py`)
- Liegt im Profile-Ordner der Instanz (`.profiles/framework_state.json`, Ort aus `.anvil.ini`), gilt
  für alle Profile. Ein Eintrag je Framework-Name: `{"locked": bool, "active": bool, "version": str}`.
- Geschrieben bei der Installation ins Spiel (`install_framework()`: `locked: true`, `active: true`,
  Version aus der `.meta` des Archivs; Frameworks, die als Mod in `.mods/` kommen, haben erst nach
  dem ersten Umschalten einen Eintrag), beim Umschalten (`_fw_toggle_lock`, `_fw_toggle_active`, Haken in der Liste über
  `_sync_framework_active`) und von der Nexus-Update-Prüfung (`version`, wenn leer). Deinstallieren
  bzw. Löschen der Mod entfernt den Eintrag (`remove`).
- Ohne Eintrag liefert `get()` `locked: false`, die Oberfläche (`_build_fw_dict`,
  `_unlocked_framework_mods`) behandelt so ein Framework aber als **gesperrt**. Ausnahme: die
  BG3-Liste (`_mainwindow/bg3.py`) nimmt `get()` und zeigt es damit offen.
- `locked` ist ein Zeit-Zustand: Jedes Entsperren setzt `_unlock_box_expires_at` auf jetzt + 5 Minuten,
  `_fw_relock_tick` sperrt nach Ablauf. `lock_all()` läuft außerdem vor jedem Spielstart
  (`_auto_relock_instance`), beim Verlassen einer Instanz, beim Laden einer Instanz mit offenen
  Einträgen und beim Anvil-Start für alle Instanzen.
- Unlesbare Datei → `load()` liefert `{}` (Meldung auf stderr).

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
  (`ModDeployer.deploy()` liest die Liste).
- **Nur die Anzeige** ist anders: sie werden aus der Mod-Liste herausgefiltert
  und in einem eigenen Bereich darunter gezeigt (Gegenstueck zum
  Frameworks-Bereich). Zustaendig ist `MainWindow._split_presets()`
  (`anvil/_mainwindow/presets.py`).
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
  Die Liste muss zu `deploy_rules.SKIP_FILES` passen; ein Test haelt beide
  Mengen gleich.
- Beim Umsortieren haengt ein Preset an seinem vorherigen **sichtbaren
  Vorgaenger** (`merge_hidden_order()`), nicht am Trenner. Zieht man
  ausgerechnet die Mod ueber ihm woanders hin, wandert es mit. Fuers
  Ausrollen folgenlos — Presets kollidieren mit nichts.
- Im Bereich gibt es nur **Ein/Aus, Ordner oeffnen und Loeschen**. Umbenennen,
  Eigenschaften, Kategorien und das Verschieben in der Reihenfolge sind fuer
  Presets nicht erreichbar. Bewusste Einschraenkung, kein Versehen.

---

## 6c. Mods aus Default in anderen Profilen (`anvil/core/shared_mods.py`, seit 29.11.2026)

Im Profil **Default** gibt es per Rechtsklick „In Profilen aktivieren …“
(`_ctx_share_to_profiles` in `anvil/_mainwindow/shared.py`, Dialog
`anvil/dialogs/share_profiles_dialog.py`): je Profil ein Schiebe-Schalter wie in der
Mod-Liste (`CheckboxDelegate` in Spalte 0; eigene Daten stehen in Spalte 1, weil der
Schalter `ROLE_IS_SEPARATOR` = UserRole+1 in Spalte 0 als Trenner deutet), für eine
Mod oder einen Trenner. Die Leertaste schaltet die aktuelle Zeile, egal welche Spalte
den Fokus hat (`_Liste.keyPressEvent`); die Zeile ist sichtbar markiert
(`setAllColumnsShowFocus`). Der Schalter kennt nur an/aus: ein Profil, in dem nur ein Teil
der gewählten Mods geteilt ist, steht als „aus“ mit „(bei manchen der gewählten an)“ und
bleibt unverändert, solange man den Schalter nicht anfasst. In anderen Profilen gibt es den Menüpunkt nicht, in BG3 nirgends.

- **Datei** `.profiles/Default/shared_mods.json`: `mods` und `separators`
  (Name → Zielprofile), `applied` (Profil → was Anvil zuletzt dort eingeschaltet hat),
  `exceptions` (Mod → Profile, für die ihr geteilter Trenner nicht gilt, siehe 6d).
- **Trenner geteilt** = alles, was in der Reihenfolge unter ihm steht, auch Mods,
  die später dazukommen (`shared_names()`). **Frameworks** (`is_direct_install`) werden
  nie geteilt — sie fehlen in `_shared_order()` und im Menü (`_share_entries()`).
  Zum unsichtbaren Block (`_shared_block`) gehören sie aber, weil sie in der
  modlist.txt mitten darin stehen. Ein entsperrtes Framework unter einem geteilten
  Trenner steht im Zielprofil darum ebenfalls in „Aus Default“ — mit seinem echten
  An/Aus, ohne Zwang, eigenem Tooltip und **schaltbar** wie in der Liste
  (`shared_framework_toggled` → `_on_shared_framework_toggled` → `_sync_framework_active`,
  danach Konflikte neu wie beim Haken in der Liste). Die Leiste sagt dann „Mods nur im
  Profil Default änderbar, Frameworks hier“. Weil sein Haken je Profil anders ist, baut
  ein Profilwechsel die Liste neu auf, solange Frameworks im Bereich stehen.
- **Wirkung über active_mods.json:** `sync_profiles()` schreibt die geteilten Mods
  in die `active_mods.json` der Zielprofile und schaltet aus, was nicht mehr
  geteilt ist (Differenz zu `applied`). Deploy, Zähler, Konflikte und ältere
  Anvil-Versionen brauchen dadurch nichts davon zu wissen. Aufgerufen beim
  Laden der Liste, beim Profilwechsel, nach dem Umsortieren und nach dem Dialog.
  Hat das andere Profile geändert, lesen die Profilkarten (Aufbau mit Kästen)
  ihre Zahlen neu (`ProfileCards.refresh_counts()`).
  Der Abgleich ändert nie, *was* geteilt ist — eine leere Reihenfolge oder ein
  fehlender Mod-Ordner löscht keine Einstellung.
- **Anzeige im Zielprofil:** geteilte Mods und Trenner fehlen in der Mod-Liste
  und stehen im Bereich „Aus Default“ (`_split_shared()`, wie `_split_presets()`;
  Bereich `_sh_*` in `widgets/mod_list.py`, ganz unten im Splitter). Sie sind
  immer an; ein Klick auf den Schalter wird zurückgenommen
  (`shared_toggle_refused` → Toast). `_write_current_modlist()` hält sie an,
  auch bei „Alle deaktivieren“. Kein Eintrag ist je versteckt: ein geteilter
  Trenner ohne Mods bekommt eine eigene Zeile „(noch keine Mods)“, und eine
  zugeklappte Gruppe, deren Kopf geteilt ist, bleibt offen (`tree.py`,
  `_apply_separator_filter`).
- **Umsortieren im Zielprofil:** der Block eines geteilten Trenners
  (`separator_block_names()`, `_shared_block`) hängt am **nächsten** sichtbaren
  Nachbarn (`merge_hidden_order(..., anchor_next=...)`), sonst rutschte eine Mod,
  die man ans Ende des Trenners darüber zieht, unter den unsichtbaren Trenner.
  Einzeln geteilte Mods hängen wie Presets am **vorherigen** Nachbarn — wer die
  Mod direkt über ihr verschiebt, nimmt sie mit, für alle Profile. Was direkt
  hinter einem Block ausgeblendet ist, bleibt mit dem Block zusammen.
- **Installieren im Zielprofil:** die Einfügestelle wird vor einen direkt davor
  liegenden Block gezogen (`before_block()` in `install.py`).
- **„Trenner aufräumen“** (`_tidy_kandidaten`) lässt Geteiltes in Ruhe.
- **Profilwechsel** baut die Liste ohne neues Einlesen neu auf
  (`_refresh_shared_view()`), wenn sich die geteilten Einträge unterscheiden
  (`_shared_view_stale()` vergleicht mit `_shared_geteilt`, ohne Frameworks).
- **Umbenennen/Löschen:** `rename_mod_globally()` / `remove_mod_globally()` und
  `_on_profile_renamed()` / `_on_profile_deleted()` ziehen die Datei mit. Ein
  umbenannter Trenner behält seine Endung `_separator` (`_rename_mod_folder`);
  wird trotzdem ein Trenner zur Mod, wechselt sein Eintrag nach `mods`.
  `_on_profile_created()` und `_on_profile_renamed()` entfernen den neuen Namen
  vorher aus der Datei, damit ein Profil nichts von einem früheren gleichen Namens erbt.
- **Dialog bei Mehrfachauswahl:** ein Profil, in das alle gewählten Mods schon über
  ihren Trenner kommen, ist gesperrt. Für Mods, die über den Trenner kommen, legt „an“
  keinen eigenen Eintrag an, ein nicht angefasster Teilzustand ändert nichts, „aus“
  entfernt ihn — an bleiben sie trotzdem, das sagt ein Toast.
- **Trenner geteilt oder aufgehoben:** eigene Einträge der Mods direkt darunter
  (`separator_children()`) für die betroffenen Profile fallen weg — der Trenner regelt
  sie ab da allein, Aufheben schaltet sie also auch aus.
- `mod_list_io` importiert `shared_mods` erst beim Aufruf — andersherum wäre es
  ein Kreisimport.

---

## 6d. Profile trennen (`anvil/core/mod_owners.py`, seit 29.11.2026)

Schalter pro Instanz: `separate_profiles` in `.anvil.ini` (Einstellungen → Allgemein,
Profil-Standardeinstellungen), anfangs **aus**. Aus: alles wie vorher, jedes Profil zeigt alle Mods.
An: jedes Profil zeigt nur seine eigenen Mods; was aus Default geteilt ist, steht in „Aus Default“ (6c).

- **Datei** `.profiles/Default/mod_owners.json`: `owners` (Mod/Trenner → Profil; fehlt = Default),
  `known` (alle Mods beim letzten Abgleich) und `auto_shared` (was das Einschalten geteilt hat).
  Ein Besitzer-Profil, das es nicht gibt, zählt als Default (`load_owners()`; beim Umbenennen
  ungefiltert, `raw=True`, weil der alte Ordner dann schon weg ist). Frameworks (`is_direct_install`) gehören nie
  einem Profil (`_owner_keep()`), fremde Mods stehen nicht in der modlist.txt.
- **Einschalten** (`_apply_separation_change` → `auto_sort()`): nur in einem Profil an → gehört
  diesem; in mehreren an oder auch in Default an → Default, mit den anderen geteilt; nirgends an →
  Default; schon aus Default geteilt → Default. Eine passende alte Zuordnung bleibt. Ein Trenner
  gehört dem Profil, dem alle seine Mods gehören. Im Spiel ändert sich dadurch nichts.
- **Sicherheitsgurt:** Ohne `known` (noch nie sortiert) schaltet `enforce_owners()` nichts aus,
  und `adopt_new()` sortiert erst. Sonst wären beim ersten Laden alle Profile leer.
  **Ausschalten** (`forget_known()`) löscht `known` — beim nächsten Einschalten wird neu sortiert —
  und nimmt das Teilen aus `auto_shared` zurück (auch aus `applied`, damit die Mods an bleiben).
  Danach ist alles wie vor dem Einschalten; von Hand Geteiltes bleibt. Mods anderer Profile unter
  einem geteilten Default-Trenner bekommen dabei eine Ausnahme (`exceptions`) — sonst gälte der
  Trenner ohne Trennung für sie, und sie gingen in dessen Profilen an.
- **Reihenfolge der Schritte beim Laden:** erst `_adopt_new_mods()` (sortiert, falls nötig, und gibt
  Neues dem aktuellen Profil), dann Teilen abgleichen, dann ausblenden.
- **Fremdes ist aus:** `enforce_owners()` nimmt aus jeder `active_mods.json`, was einem anderen
  Profil gehört und nicht aus Default hierher geteilt ist — es stünde nicht in der Liste, ginge aber
  ins Spiel. `_write_current_modlist()` hält es zusätzlich im Speicher aus (`_owner_forbidden`),
  auch bei „Alle aktivieren“. Abgleich zusammen mit dem Teilen in `_sync_all_profiles()`.
- **Anzeige:** `_split_owned()` (am Ende von `_split_shared()`) nimmt die Mods anderer Profile aus
  der Liste (`visible_names()`): eigene Mods, Trenner des Profils und jeder Trenner mit eigener
  oder offener Framework-Mod darunter. Der Zähler „Aktiv x / y“ zählt nur Sichtbares. Ein Profil-
  wechsel baut die Liste immer neu auf (`_shared_view_stale()` ist bei Trennung immer wahr).
- **Umsortieren:** `apply_visible_move()` — bewegt wird nur, was gezogen wurde (das Modell merkt
  es sich in `_last_moved`; nur bei Erfolg, `dropMimeData` setzt es zurück), und zwar hinter seinen
  sichtbaren Vorgänger: eine Mod direkt dahinter, ein Trenner erst hinter die unsichtbaren Mods, die
  dem Vorgänger folgen (die gehören zu dessen Trenner). Ein gezogener Trenner nimmt alles mit, was
  in der Datei unter ihm steht, auch Unsichtbares. Landet ein Trenner mitten in einer Gruppe
  (gezogen oder neu angelegt, `_keep_group_after_new_separator`), holt `keep_hidden_in_group()`
  das Unsichtbare dahinter vor ihn — es bleibt in seiner alten Gruppe —, aber nur, wenn es mit keiner
  übersprungenen Mod in einem Profil zusammen an ist (`_together_fn(mit_aktuellem=True)`, das
  aktuelle Profil mit dem Stand im Speicher); sonst bliebe die
  Ladereihenfolge nicht gleich, und es bleibt stehen. **Sicherheitsnetz** `_keep_load_order()` am
  Ende von `apply_visible_move()` (zählt nur die anderen Profile, `together_net`: im aktuellen ordnet
  der Nutzer selbst, ein ausgeblendetes Preset wandert mit seinem Trenner): Hat eine nicht sichtbare Mod mit einer Mod, mit der sie in einem
  Profil zusammen an ist, die Reihenfolge getauscht (etwa weil ein gezogener Trenner sie
  mitgenommen hat), kommt sie an ihren alten Platz zurück: hinter ihren alten Vorgänger unter allem,
  was nicht bewegt wurde (auch nicht sichtbare Mods und Trenner) — auch wenn sie dann unter einem
  anderen Trenner steht. Nur das selbst Gezogene darf die Ladereihenfolge anderer Profile ändern.
  **Grenze:** Wird ein Trenner mitten in eine Gruppe gelegt, bleibt dort, was mit dem Gezogenen
  zusammen an ist, hinter ihm stehen (gehört dann zu ihm) — sonst änderte sich die Ladereihenfolge.
- **Teilen bleibt beim Umsortieren gleich:** Außerhalb von Default nimmt `_on_mods_reordered()` einen
  Zug zurück (Toast), der ändern würde, was aus Default geteilt ist (`_sharing_would_change()`:
  `shared_names()` aller Profile vorher/nachher, ohne Frameworks wie der Abgleich). Ebenso beim
  Anlegen eines Trenners. In Default ist das gewollt. Alles andere bleibt,
  wo es war — auch die Mods anderer Profile. **Installieren:** `before_block()` zieht die
  Einfügestelle vor ausgeblendete Trenner-Blöcke (`hidden_separator_blocks()`, `_owner_block`).
- **Neu installiert:** Was nicht in `known` steht, gehört dem aktuellen Profil (`adopt_new()`);
  in Default installiert bleibt es Default.
- **Verschieben** (`_ctx_move_to_profile` → `move(..., from_profile=…)`): im Profil „Nach Default
  verschieben“, in Default „In Profil verschieben ▸“. Ein Trenner ist der Griff für seine Mods —
  es wandern nur die, die dem aktuellen Profil gehören (Mods anderer Profile darunter bleiben), der
  Trenner selbst nur, wenn er ihm gehört. Das An/Aus wandert mit (alt aus, neu an). Wer Default
  verlässt, wird nicht mehr geteilt — auch nicht über einen geteilten Trenner: dafür trägt `move()`
  eine Ausnahme in `shared_mods.json` ein (`exceptions`: Mod → Profile), die auch nach dem
  Ausschalten gilt; zurück in Default fällt sie weg. Was Default im Zielprofil eingeschaltet hatte,
  wird aus `applied` genommen, damit es dort an bleibt.
- **Teilen bei Trennung:** In Default lässt sich nur teilen, was Default gehört (`_share_entries()`).
  `shared_names(..., exclude)` lässt aus, was nicht mehr Default gehört;
  `exceptions` gelten immer (6c-Datei).
- **Profil gelöscht:** seine Mods gehen nach Default (`remove_profile()`); in Default wird die Liste
  gleich neu aufgebaut. **Umbenannt:** zieht mit;
  ein früheres Profil gleichen Namens vererbt nichts. Mod umbenannt/gelöscht: `mod_list_io` zieht
  mit. Sicherung: `mod_owners.json` wie `shared_mods.json` (7b); beim Wiederherstellen fällt
  `known` weg — die alte Liste kennt spätere Mods nicht, ohne sie wird beim Laden neu sortiert
  (auch bei einer Sicherung ohne `mod_owners.json`: dann verliert die jetzige ihr `known`, sofern
  sie lesbar ist). Stammt die Sicherung aus getrennter Zeit (ihre `mod_owners.json` hatte `known`,
  `RestoreResult.getrennt`) und ist die Trennung jetzt aus, bringt `leave_separation()` das
  Mitgebrachte auf den Stand ohne Trennung (Ausnahmen für Mods anderer Profile unter geteilten
  Trennern, automatisches Teilen zurück) — auch nach einem teilweise gescheiterten Wiederherstellen.
  `auto_sort()` teilt nichts, was einem Profil gehört, über einen geteilten Trenner.
  `auto_sort()` behält dabei vorhandenes `auto_shared`, Umbenennen/Löschen von Mod und Profil
  ziehen es mit.
- **Neues Profil** bei Trennung: beginnt leer (die von Default kopierten Mods gehören Default und
  gehen aus); Gemeinsames teilt man aus Default.
- „Trenner aufräumen“ (`_tidy_kandidaten`) lässt die Mods anderer Profile in Ruhe.
- Der Schalter fehlt in den Einstellungen einer BG3-Instanz.
- BG3: aus (`_separation_on()` prüft `_bg3_installer`).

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

### Fehlende modlist.txt (`ensure_global_modlist`, seit 28.11.2026)
- `_apply_instance` ruft im Standardpfad `mod_list_io.ensure_global_modlist()`
  (BG3 kehrt vorher zurück). Fehlt `.profiles/modlist.txt`, wird sie aus allen
  Ordnern in `.mods/` angelegt, alphabetisch, Trenner eingeschlossen.
- Der Aktiv-Status bleibt bei `active_mods.json` — in einer leeren Liste gälten
  alle Mods als neu und damit als aktiv.
- Eine alte `.profiles/<Profil>/modlist.txt` wird dabei NICHT gelesen
  (Regel 9.5); die frühere Migration `migrate_to_global_modlist` ist entfernt,
  weil sie bei fehlender globaler Liste alte Profil-Dateien zurückholte und
  `active_mods.json` aller Profile überschrieb.
- Referenz: `profile.cpp` legt eine fehlende `modlist.txt` leer an (Z. 129–131)
  und hängt nicht gelistete Mods deaktiviert in Mod-Reihenfolge an
  (`refreshModStatus`). Anvil schreibt die Liste gleich vollständig, den
  Aktiv-Status übernimmt `active_mods.json`.

### active_mods.json (pro Profil)
```json
["Blur Begone", "Preem Fixes - Cloth", "VTK Vanilla HD - Head"]
```
- Set von Mod-Ordnernamen die aktiv sind
- Muss bei JEDEM Rename und Delete in ALLEN Profilen aktualisiert werden

---

## 7b. Sicherungen (`backup_io.py`)

Seit 28.11.2026. „Sicherung erstellen" / „Sicherung wiederherstellen" rufen
`MainWindow._create_backup()` / `_restore_backup()` (`anvil/_mainwindow/backup.py`). Die Dateiarbeit
liegt Qt-frei in `anvil/core/backup_io.py` (`create_backup_zip`, `restore_backup_zip`); Meldungen,
Auswahldialog (`backup_dialog.py`) und Neuladen bleiben im MainWindow (`_mainwindow/backup.py`).

### Ablage
- Ordner: `InstancePaths.backups` — Config-Schlüssel `path_backups_directory`, Vorgabe `.backups/` im Instanzordner
- Dateiname `backup_JJJJ_MM_TT_hh_mm_ss.zip`; nach jedem Anlegen werden die ältesten gelöscht, bis höchstens 10 übrig sind

### Inhalt der ZIP
| Eintrag in der ZIP | Quelle |
|---|---|
| `anvil-backup.json` | Formatkennung `{"version": 2}` (auch wenn es noch keine Reihenfolge gibt) |
| `profiles/modlist.txt` | globale Reihenfolge `.profiles/modlist.txt` |
| `profiles/framework_state.json` | Framework-Zustand `.profiles/framework_state.json` |
| `profiles/<Profil>/active_mods.json` | Aktiv-Status **jedes** Profils; verlinkte oder ungültige Profilordner werden ausgelassen (`safe_profile_directory()`) — gilt für alle Profil-Einträge |
| `profiles/<Profil>/plugins.txt` | Plugin-Reihenfolge und An/Aus des Profils |
| `profiles/<Profil>/groups.json` | Mod-Gruppen des Profils |
| `profiles/Default/shared_mods.json` | Mods aus Default für andere Profile (6c) |
| `profiles/Default/mod_owners.json` | Profile trennen: welche Mod welchem Profil gehört (6d) |
| `profiles/<Profil>/game_settings/<Datei>` | Kopie der Spiel-Einstellungen des Profils („Lokale INIs", Abschnitt 7c) |
| `categories.json` | Kategorien der Instanz |
| `properties.json` | eigene Eigenschaften der Instanz |
| `mods/<Mod>/meta.ini` | meta.ini jeder Mod und jedes Trenners (verlinkte Mod-Ordner bekommen beim Wiederherstellen keine) |
| `mods/<Mod>/fomod_choices.json` | gewählte FOMOD-Optionen der Mod (wie meta.ini) |

Nicht enthalten: Mod-Dateien, Downloads, `.anvil.ini` (Pfade), Fenster- und Filter-Zustand
(QSettings), Trenner-Zustand pro Profil (`ui_state.json`), Caches (`.modindex.json`,
`nexus_categories.json`, `nexus_requirements.json`, `framework_cache.json`), die echten Spiel-INIs im Dokumente-Ordner des Spiels
(`gameDocumentsDirectory()`, z. B. „My Games" im Prefix — nur die Kopien in den Profilen), die
BG3-eigenen Dateien (`bg3_modstate.json`, `bg3_separators.json`, `.data_overrides`) und
`profiles_order.json`.

### Wiederherstellen
1. Erst wird die ganze ZIP gelesen — jede JSON-Datei, die geschrieben würde, muss gültig sein und den
   Typ haben, den ihre Lese-Funktion erwartet (`_JSON_TYPEN`: `active_mods.json`, `categories.json`,
   `properties.json` Liste; `groups.json`, `fomod_choices.json`, `framework_state.json`,
   `shared_mods.json`, `mod_owners.json` Objekt;
   INIs in `game_settings/` werden nicht geprüft) — und der neue
   Stand samt jetziger Reihenfolge und Aktiv-Listen ausgerechnet, dann geschrieben. Reihenfolge und
   Aktiv-Listen werden nach dem Schreiben nachgelesen (`mod_list_io` fängt Schreibfehler selbst ab). Scheitert das Lesen (`BadZipFile`, `zlib.error`, `OSError`, `ValueError`,
   `TypeError`, `RuntimeError`, `NotImplementedError`), ist nichts verändert → Meldung `toast.backup_restore_failed`.
   Scheitert erst das Schreiben, wird trotzdem neu geladen → Meldung `toast.backup_restore_partial`.
   Beides kommt als `RestoreError` (mit `teilweise` und `einstellungen`). Erfolg liefert
   `RestoreResult` (`mit_reihenfolge`, `einstellungen` = Profil → Namen der Spiel-Einstellungen,
   die aus der Sicherung in die Kopie geschrieben wurden; auch bei einem Fehler mittendrin). Geschrieben werden nur Einträge, die in der ZIP stehen — ältere Sicherungen ohne die
   neuen Dateien lassen diese unberührt. Ausnahme: Die jetzige `mod_owners.json` verliert ihr
   `known`, auch wenn die Sicherung keine enthält (6d).
2. Reihenfolge und Aktiv-Status werden über `mod_list_io` geschrieben (`write_global_modlist`,
   `write_active_mods`), nie als Rohkopie.
3. Mods, die erst nach der Sicherung dazukamen, bleiben hinter ihrem bisherigen Vorgänger (meist also
   unter ihrem Trenner; hat der Vorgänger den Trenner gewechselt, wandert der Mod mit) und behalten in
   jedem Profil ihren An/Aus-Zustand (`_merge_order`).
   Enthält die Sicherung keine Reihenfolge (Instanz war beim Sichern neu), bleiben jetzt aktive Mods an;
   was in der Sicherung an war, geht zusätzlich an.
4. Profile und Mods, die es nicht mehr gibt (gelöscht, umbenannt), werden übersprungen — sie kommen
   weder in die modlist.txt noch in eine active_mods.json zurück (sonst meldet der Deployer sie als
   „folder missing"), und es werden keine Ordner für sie angelegt. ZIP-Namen mit `""`, `.` oder `..`
   als Teil werden übergangen.
5. `groups.json`, `properties.json`, `fomod_choices.json`, `shared_mods.json` kommen 1:1 zurück,
   `mod_owners.json` ohne `known` (6d) — fehlt sie in der Sicherung, verliert die jetzige ihr `known`
   (Ziele in `shared_mods.json` für Profile, die es nicht mehr gibt, wirken nie: ein Profil
   dieses Namens, neu angelegt oder umbenannt, räumt sie vorher weg, 6c). Die Gruppen des
   **aktuellen** Profils verlieren danach Mitglieder, deren Mod es nicht mehr gibt (`cleanup_orphans()`
   schreibt die Datei über `save()` neu und löst leer gewordene Gruppen auf — auch durch eine
   verlinkte `groups.json`, wie bei jedem Wechsel); andere Profile räumt erst der nächste Wechsel
   dorthin auf.
   `plugins.txt` wird wie die Reihenfolge zusammengeführt (`_merge_plugins`): gesicherte Zeilen in
   gesicherter Reihenfolge mit gesichertem `*`; Plugins, die nur jetzt drinstehen, kommen hinter ihren
   bisherigen Vorgänger (ohne Vorgänger vor den ersten Eintrag) und behalten ihr `*`. Vergleich ohne
   Groß-/Kleinschreibung. Ohne neue Plugins kommt die gesicherte Datei byte-gleich zurück; beim
   Zusammenführen bleiben Zeilen und BOM erhalten, das Zeilenende wird einheitlich (das der Sicherung;
   hat sie keinen Umbruch, das der jetzigen Datei)
   und am Schluss steht ein Umbruch. Plugins aus der Sicherung,
   deren Mod es nicht mehr gibt, bleiben in der Datei — `backup_io` kennt weder Spiel noch
   Plugin-Ordner; `PluginsTxtWriter.read_entries()` wirft sie beim nächsten Einlesen hinaus.
   `game_settings/` wird nur **überschrieben**, nie gelöscht: Dateien, die in der Sicherung fehlen,
   bleiben in der Kopie (atomar über tmp + `os.replace`).
   Symlinks werden nicht beschrieben: verlinkter `game_settings`-Ordner, verlinkte INI darin,
   verlinkte `plugins.txt`, `groups.json`, `framework_state.json`, `properties.json`,
   `fomod_choices.json`, `shared_mods.json`, `mod_owners.json` werden in `backup_io` nicht beschrieben. Bei `meta.ini` werden nur
   verlinkte Mod-Ordner übersprungen; eine verlinkte `meta.ini` in einem echten Ordner und eine
   verlinkte `categories.json` werden wie bisher durchgeschrieben (`write_bytes` folgt dem Link).
6. `framework_state.json`: nur für Frameworks, die jetzt installiert sind
   (`get_installed_frameworks()`, vom MainWindow als `frameworks=` übergeben), und nur `active`.
   `locked` und `version` beschreiben die jetzigen Dateien und bleiben; ein Framework ohne jetzigen
   Eintrag bekommt `locked: true` (wie frisch installiert). Alle anderen Einträge, auch
   `_unlock_box_expires_at`, bleiben, wie sie sind. Ist die jetzige Datei unlesbar oder kein Objekt,
   gilt sie wie in `framework_state.load()` als leer.
7. Vor dem Spiel: Kategorien, Eigenschaften und Gruppen neu laden, Filter zurücksetzen, Liste neu laden.
8. Echte Spiel-Einstellungen (nur `_restore_backup` → `_restore_live_settings`, nicht `backup_io`):
   Besitzer der echten Dateien bestimmt `live_owner()` (Marker-Pfad; ohne Marker das aktuelle Profil
   wie in `_switch`; Marker `-`/leer → niemand, dann bleibt das Spiel unberührt). Andere Profile
   bekommen nur ihre Kopie. Für den Besitzer gehen **nur die Dateien aus der Sicherung** ins Spiel —
   `restore_from_profile()` bekommt nur diese, sonst löschte es echte Dateien, die in der Kopie fehlen.
   Nichts im Spiel wird gelöscht; ungespeicherte Änderungen in den überschriebenen echten Dateien gehen
   verloren (anders als beim Wechsel wird vorher nicht beim Besitzer gespeichert), es wird auch kein
   Marker geschrieben. Ablauf: `silent_purge()` → `_purge_left_clean_settings()` →
   `restore_from_profile()` (rollt bei Fehler zurück).
   - „Lokale INIs" aus → Spiel unberührt, keine Meldung.
   - Spiel läuft (oder ist nicht auszuschließen) → Spiel unberührt, Erfolgsmeldung + Hinweis
     `dialog.backup_settings_game_running`.
   - Aufräumen nicht sauber oder Schreibfehler → **keine** Erfolgsmeldung, Hinweis
     `dialog.backup_settings_not_written`.
   - In beiden Fällen landet der alte Stand aus dem Spiel später wieder in der Kopie des Besitzers
     (Abschnitt 7c): nach einem über Anvil gestarteten Spiel (`save_to_owner()`, nur mit Marker und
     ohne „Mods dauerhaft im Spiel"), schon beim nächsten Spielstart, wenn der Marker ein anderes als
     das aktuelle Profil nennt (`_switch` speichert beim Besitzer), sonst beim nächsten Profilwechsel.
     Deshalb raten beide Hinweise, die Sicherung noch einmal zurückzuspielen.
   - Auch bei `teilweise` gehen die schon geschriebenen Kopien ins Spiel.
   Bei BG3 läuft derselbe Weg, obwohl der BG3-Profilwechsel (`profiles.py`, BG3-Weiche) weder purgt
   noch ausrollt — er tauscht die INIs ohne Purge (`purge=None`).
9. Danach: Plugin-Tab neu einlesen (`set_instance_path`), Trenner-Zielpfade und
   Nummerierungs-Ausnahmen aus den meta.ini übernehmen, `_do_redeploy()`. Weil `_do_redeploy()` bei BG3
   nie ausrollt, rollt `_restore_backup` dort nach dem Aufräumen für die INIs selbst wieder aus
   (`silent_deploy()`, nur mit „Mods dauerhaft im Spiel"). Vorbild ist der normale Profilwechsel
   (`keeps_mods_deployed()` → `silent_deploy()` nach dem Purge); der BG3-Profilwechsel hat diesen
   Schritt nicht, weil er nicht purgt.
10. Sicherungen bis v1.9.0 enthalten nur die alte Profil-`modlist.txt`. Die wird NICHT zurückgeschrieben
   (Regel 9.5); die Reihenfolge bleibt wie sie ist, Meldung `toast.backup_restored_no_order`.

---

## 7c. Spiel-Einstellungen pro Profil (`anvil/core/profile_settings.py`, #114)

Seit v1.9.0. Schalter „Lokale INIs" pro Instanz (`local_inis` in `.anvil.ini`,
`local_inis_enabled()`). Fehlt der Schlüssel (ältere Instanzen), gilt er als an; der
Instanz-Assistent schreibt ihn immer, sein Häkchen ist standardmäßig aus — neue Instanzen haben die
Option also aus. Welche Dateien, sagt das Spiel-Plugin: `profileSettingsFiles()` — Skyrim SE,
Fallout 4, Starfield die `iniFiles()` im Dokumente-Ordner, BG3 `graphicSettings.lsx`, `config.lsf`,
`inputconfig_p1.json` (nie `modsettings.lsx` oder Spielstände). Alle anderen Spiele: keine.
- Kopie je Profil in `<Profil>/game_settings/<Dateiname>`.
- Neben den echten Dateien liegt der Marker `.anvil_settings_owner` mit dem (aufgelösten) Pfad des
  Profils, dem die echten Dateien gerade gehören. `-` = niemand (Option aus, `clear_owner()`); kein
  Marker = noch nie getauscht (oder der Marker konnte nach dem Tausch nicht geschrieben werden und
  wurde gelöscht) → gehört dem aktuellen Profil. Wer nie das Profil wechselt, hat nie einen Marker.
- Profilwechsel (`_swap_profile_settings` → `switch_profile_settings` → `_switch`): nur wenn das Spiel
  nicht läuft und das Aufräumen sauber war (`_purge_left_clean_settings`: Purge erfolgreich und die
  Custom-INI ohne Anvil-Archive). Erst die echten Dateien beim Besitzer speichern (`save_to_profile`;
  nur wenn der Besitzer aus dem Marker kommt, mit `prune`: im Spiel gelöschte Dateien fliegen aus
  dessen Kopie), dann die Kopie des neuen Profils
  einspielen (`restore_from_profile`: Dateien, die dem neuen Profil fehlen, werden im Spiel gelöscht;
  bei Fehler Rückbau), dann Marker schreiben. Ein neues Profil ohne Kopie startet mit dem jetzigen Stand.
  Ist ein Besitzer-Ordner weg, wird nichts gespeichert. Option aus → `clear_owner()`.
- Vor dem Spielstart: `_swap_profile_settings(aktuell, aktuell)` holt einen ausgelassenen Tausch nach
  (nur wenn der Marker ein anderes Profil nennt; sonst tut `_switch` nichts und schreibt auch keinen
  Marker).
- Nach dem Spiel (`_purge_after_game` → `_store_profile_settings` → `save_to_owner()`) landen die
  Änderungen sofort beim Besitzer — nur mit Marker (`save_to_owner()` nutzt `read_owner()`), mit
  sauberem Aufräumen und ohne „Mods dauerhaft im Spiel" (dann kehrt `_purge_after_game` sofort zurück).
  Sonst holt erst der nächste Wechsel den Stand ins Profil.
- Profil umbenennen → `rename_owner()`. Sicherung: Abschnitt 7b.8.
- Die Referenz legt profil-eigene INIs direkt in den Profilordner und lenkt das Spiel per VFS dorthin;
  `profile.cpp` (`absoluteIniFilePath`) rechnet nur den Zielpfad aus, das Einblenden selbst steht
  nicht in `mo2-referenz/src` (Spiel-Plugins). Die echten Dateien schreibt sie nicht. Ohne VFS muss
  Anvil die echten Dateien tauschen — daher Marker, Spiel-läuft-Prüfung und die Sonderbehandlung
  beim Zurückspielen.

---

## 8. Separatoren

- Ordner in `.mods/` mit Suffix `_separator` (z.B. `naked_separator/`)
- Werden vom Deployer ÜBERSPRUNGEN (keine Symlinks)
- Können nicht aktiviert/deaktiviert werden
- Dienen nur zur visuellen Gruppierung in der GUI
- Beim Sortieren der Mod-Liste bleiben sie als Überschriften stehen; sortiert wird innerhalb ihres Blocks (siehe 8b)
- Kompatibel mit MO2-Format

---

## 8b. Mod-Liste und Spiel-Reiter: Sortieren, Spalten, Layout

Seit 14.09.2026 (#111, #112).

### Mod-Liste: Sortieren ist nur Anzeige (`anvil/widgets/_mod_list/`: `proxy.py`, `tree.py`, `columns.py`)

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
  (Menüpunkt ausgegraut, `_ctx_move_to_separator` in `_mainwindow/mod_actions.py`
  bricht ab). Ein Archiv, das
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

Die Konstanten stehen in `anvil/models/_mod_list_model/constants.py` (über `mod_list_model` importierbar).

- **Spaltenbreiten = reine Anzeige:** Die Breiten der Mod-Liste werden weder
  gespeichert noch gelesen (`_widen_visible_columns()` in `widgets/_mod_list/columns.py`); einen Schlüssel
  `modlist/column_widths` gibt es nicht mehr. Nur Frameworks- und
  Presets-Bereich behalten ihren `PersistentHeader` (`frameworks`, `presets`), ebenso
  „Aus Default“ (`shared_mods`).
  Jede feste Spalte ist mindestens so breit wie ihr Kopftitel in der aktiven
  Sprache (Versalien) plus Sortierpfeil und Innenabstand bzw. ein typischer
  Wert (`_standard_width()`) — gemessen über `QFontMetrics`, neu bei Sprach-
  und Themewechsel. In der Seitenleiste speichern Downloads und Spielstände
  ihre Breiten ebenfalls nicht (`_ph_downloads` / `_ph_saves` sind aus).
- **Sortierpfeil** (`anvil/styles/header_arrow_style.py`): Die Köpfe haben
  keine Trennlinien, am Spaltenrand las sich der Pfeil als Pfeil der
  Nachbarspalte. `HeaderArrowStyle` (`QProxyStyle`) setzt ihn direkt neben den
  Titel; `apply_header_arrow_style()` hängt ihn an den Kopf der Mod-Liste und
  die vier Seitenleisten-Köpfe (ein Kopf mit schon gesetztem Stil bleibt, wie er ist).
  Der Stil ist **Kind des Kopfes** — stirbt er vorher, stürzt das Zeichnen ab.
  Die QSS-Regel für `::up-arrow`/`::down-arrow` gilt nur in Dialogen
  (`QDialog QHeaderView::…`): Hat eine Pfeil-Regel Geometrie, fragt Qt den Stil
  nicht mehr — eine allgemeine Regel setzt den Pfeil wieder an den Rand.
  Breiten dazu: `title_arrow_width()`.
- **BG3-Weiche:** `_apply_instance` (`_mainwindow/instances.py`) ruft im BG3-Zweig direkt vor
  `_apply_bg3_instance` `set_view_features_enabled(False)` auf, im Standardpfad
  und im Pfad ohne Instanz `True`. In BG3-Instanzen: Kopf nicht klickbar, kein
  Pfeil, kein Spaltenmenü, Standardspalten, Priorität aufsteigend, nichts wird
  gespeichert. Die `bg3_*`-Dateien, `_mainwindow/bg3.py` und `_apply_bg3_instance`
  selbst bleiben unberührt.
- Frameworks-, Presets- und „Aus Default“-Bereich sind nicht sortierbar (Position = Ladeindex).

### Spiel-Reiter (Seitenleiste bzw. oben links): Sortieren (`anvil/widgets/_game_panel/`: `data_tabs.py`, `downloads.py`, `plugins.py`, `items.py`)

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
  eine Zeile (`_on_dm_started`, `_game_panel/download_actions.py`) —, wenn ihr Ziel (`save_path`) im aktuellen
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
  geschrieben. Deshalb bricht `_persist_plugin_tree_order()` (`_game_panel/plugins.py`) in der ersten
  Zeile ab, solange nicht nach Index aufsteigend sortiert ist
  (`_plugins_in_load_order()`). Ohne diese Sperre überschreibt ein Drop in
  einer Namenssortierung die Ladereihenfolge (Regel 9.10).
- Feste Spalten (Plugins-Index, Spielstände-Datum, Downloads-Status) sind
  mindestens so breit wie Titel + Pfeil + Abstand in der aktiven Sprache.

### Layout: zwei Aufbauten, gebunden an das Design (`anvil/styles/layout_mode.py`, seit 28.11.2026)

| Design | Aufbau | Bau | Größen in QSettings |
|---|---|---|---|
| Anvil Dunkel, Anvil Hell | **gewohnt** (`classic`) | `layout_classic.py`, `menus_classic.py` | `splitter/state`, `view/menubar_visible`, `view/toolbar_visible`, `view/toolbar_icon_size` |
| Anvil Cyberpunk | **Kästen** (`boxes`, Entwurf A) | `layout.py`, `menus.py` (☰/?) | `layout/main_splitter`, `layout/v_splitter`, `layout/top_splitter` |

- Gewählt wird **nur beim Start**: `MainWindow.__init__` liest `style/theme`,
  `layout_for_theme()` → `self._layout_mode`, `self._classic_layout`, und
  `set_active_layout()` (modulweit, für `dark_theme` und den Einstellungsdialog).
  Die Farben wechseln weiter live; der Aufbau bleibt bis zum Neustart.
- **Gemeinsamer Kern:** alle Mixins (Mod-Liste, Deploy, Profile, Downloads, BG3 …) sind
  dieselben. Unterschiede nur an Weichen mit `self._classic_layout`: Bau
  (`_build_classic_layout`/`_build_layout`, `_build_classic_menu_bar`/`_build_menu_bar`,
  `create_toolbar(classic=…)`, `GamePanel(classic=…)`), Größen (`_layout_splitters()`,
  `_apply_splitter_locks()`, Speichern/Wiederherstellen), Spielsperre (`_lock_ui`:
  `_splitter` + Menüleiste bzw. `_v_splitter` + Fenster-Aktionen), Alt-Taste
  (`eventFilter`), Glocken-Symbol (`_update_title_theme_btn`), Mod-Details
  (`_connect_details_panel` nur bei Kästen). `ProfileBar` und `ProfileCards` haben
  dieselben Signale und Namen — `self._profile_bar` ist je nach Aufbau das eine oder das andere.
- **Reiter des GamePanels:** `GamePanel(classic=True)` = Seitenleiste mit Plugins · Daten ·
  Spielstände · Downloads (Knöpfe über/unter den Listen, Reiter mittig);
  `classic=False` = Kasten oben links mit Downloads · Spielstände · Daten · Plugins.
  Indizes immer über `panel.tab_plugins`, `tab_data`, `tab_saves`, `tab_downloads`
  (`_game_panel/tabs.py`); `TAB_*` in `_game_panel/helpers.py` gelten nur für den Kasten.
- **Wechsel der Familie** (Einstellungen → OK oder Hell/Dunkel-Knopf):
  `_offer_layout_restart()` (`layout_switch.py`) zeigt einen nicht blockierenden Hinweis
  mit „Jetzt neu starten“ / „Später“; zurück zur eigenen Familie schließt ihn wieder.
  „Jetzt neu starten“ → `restart.request_restart()`, Fenster schließen (closeEvent:
  Deploy aufräumen, Größen speichern), `app.quit()`. Danach in `anvil/main.py`:
  `SingleInstance.release()` (Socket weg, sonst hält der neue Start den alten Prozess für
  eine laufende Instanz und beendet sich) und `restart.exec_restart()` = `os.execv` mit
  gleicher PID (bleibt in der Flatpak-Sandbox bzw. im eingehängten AppImage). nxm-Links und
  `--launch-instance` werden dabei nicht noch einmal übergeben.

#### Gewohnter Aufbau (`anvil/_mainwindow/layout_classic.py`)

```
┌ Menüleiste: Datei · Ansicht · Werkzeuge · Hilfe   Instanz-Auswahl   Hell · Benachrichtigungen ┐
├ Werkzeugleiste: Instanzen · Ordner · Profile · Plugins · Aktualisieren · Sicherung · Einst. … ＋ Mod installieren · Aktiv x/y ┤
├ Profil-Reiter (ProfileBar) ──────────────────┐┌ GamePanel ─────────┐   mainSplitter
│ Filter │ Suche                               ││ Cover, Starten ▾   │
│ Panel  │ Mod-Liste                           ││ Plugins · Daten ·  │
│        │ Presets / Frameworks                ││ Spielstände · DLs  │
└──────────────────────────────────────────────┘└────────────────────┘
Log · Statusleiste
```

- Stand wie vor dem Umbau (Commit d9d05bc), Code aus der Git-Geschichte zurückgeholt.
  Titelzeile = `TitleBarSpan` (`instance_dropdown.py`) über der Menüleiste.
  Seitenleiste ziehbar ab `PANEL_MIN_WIDTH`, Griff 6 px (`_MAIN_HANDLE_MODERN`),
  beim Vergrößern wächst nur die Mod-Liste.
- `anvil-layout.qss` wird hier **nicht** angehängt (`boxes_active()` in
  `_load_modern_theme`) — ihre Regeln für Starten und Filter-Panel würden ihn ändern.

#### Aufbau mit Kästen (`anvil/_mainwindow/layout.py`, Design Cyberpunk)

```
┌ Werkzeugleiste: ☰ · Instanzen · Ordner · Plugins · Aktualisieren · Sicherung … Instanz · Hell/Dunkel · Glocke · ? ┐
├ Downloads · Spielstände · Daten · Plugins ─────────────┐┌ Frameworks ─────────┐   layoutTopSplitter
├ Profile ┐┌Filter┐┌ Mods (Kopf + Suche) ──────────────┐┌ Mod-Details ──┐          mainSplitter
│ Karten  ││ »    ││ Liste                              ││ Reiter         │
│ Einst.  ││ ✓ ✕  ││ Presets                            ││                │
│ STARTEN ││ ▲ ⚠  ││                                    ││                │
└─────────┘└──────┘└────────────────────────────────────┘└────────────────┘
Log (CollapsibleSectionBar) · Statusleiste
```

- `_LayoutMixin._build_layout()` baut alles unterhalb der Werkzeugleiste. Kästen sind
  `PanelBox` (`anvil/widgets/panel_box.py`, objectName `panelBox`, Titel `panelBoxTitle`).
- **GamePanel bleibt Steuerobjekt** (Spiel, Downloads, Start, Deploy), steht aber
  unsichtbar im Fenster (`_game_panel.hide()`, Eltern = zentrales Widget, damit Dialoge
  das Hauptfenster finden). Seine Reiter `_tabs` ziehen in den Kasten oben links,
  `_start_btn`, `_exe_btn`, `_exe_hint` und `_link_btn` (Verknüpfung) in die Profil-Spalte.
  Cover und Spielname im Panel werden nicht mehr gezeigt (`_game_label.text()` liefert
  weiter den Namen für `game_started`). Reiter-Reihenfolge über `TAB_DOWNLOADS`,
  `TAB_SAVES`, `TAB_DATA`, `TAB_PLUGINS` bzw. `panel.tab_*` — nie feste Zahlen.
- **Frameworks:** `ModListView.detach_frameworks()` löst den Bereich aus dem Splitter
  unter der Liste; der Kasten oben rechts zeigt ihn immer offen (Leiste versteckt),
  Titel aus `frameworks_changed(int, str)`, ohne Frameworks ist der Kasten weg.
  `_lower_sections()` zählt nur Bereiche, die noch im Splitter stecken.
- **Profile:** `ProfileCards` (`anvil/widgets/profile_cards.py` + `_profile_cards/`) mit
  denselben Signalen und Namen wie früher die Profil-Leiste (`_tabs`, `_active_profile`,
  `set_profiles`, `update_active_count` …). Anzahl Mods je Karte über
  `set_count_provider()` (liest `active_mods.json`), die aktive Karte live aus
  `update_active_count`. Löschen per Knopf fragt nach, per Rechtsklick wie bisher nicht.
- **Filter:** `FilterStrip` schaltet dieselben Chips wie das Filter-Panel
  (`FilterPanel.set_property_checked`). Panel an/aus läuft immer über
  `_on_toggle_filter_panel()`, das Menü-Aktion, Filter-Knopf und Leiste angleicht
  (`_sync_filter_controls`).
- **Mod-Details:** `ModDetailsPanel` nutzt die Reiter-Bausteine des Detail-Dialogs
  (über `anvil.dialogs.mod_detail_dialog`), baut einen Reiter erst, wenn er sichtbar
  wird, und folgt der Auswahl (120 ms entprellt). Daten liefert
  `_mod_detail_args(ordner)` — dieselbe Funktion wie für den Dialog. Trenner und BG3
  zeigen nichts.
- **Keine Menüleiste:** Alle Aktionen sind `QAction`s am Fenster (`_window_action`,
  `self.addAction`) — so wirken die Kürzel ohne Menü. ☰ (`_main_menu`) enthält alles
  außer Hilfe, ? (`_help_menu`) die Hilfe. Beim laufenden Spiel sperrt `_lock_ui()` den
  `_v_splitter`, die Werkzeugleiste **und** die Fenster-Aktionen (`_locked_actions`).
- **Größen:** `layout/main_splitter`, `layout/v_splitter`, `layout/top_splitter`
  (`_layout_splitters()` in `view_state.py`). `_apply_splitter_locks()` läuft **nach**
  `restoreState`: Griffe 6 px (`LAYOUT_GAP`), nichts klappt weg, beim Vergrößern wächst
  nur die Mitte bzw. der untere Teil. Mindestbreiten: Profile 200 px
  (`PROFILE_MIN_WIDTH`), Mod-Details 260 px (`DETAILS_MIN_WIDTH`).
  **Filter-Splitter fest:** Griff gesperrt, 1-px-Linie.
- **Optik:** `anvil/styles/modern/anvil-layout.qss` wird angehängt, solange dieser Aufbau
  läuft — auch nach einem Live-Wechsel zu Dunkel/Hell bis zum Neustart (gleiche Selektoren
  gewinnen dort), Cyberpunk-Zusätze in `anvil-cyberpunk.qss`, die des Aufbaus (STARTEN,
  Kastenkanten, Mod-Kopf) in `anvil-cyberpunk-layout.qss` — auch die nur bei Kästen.
  Keine `setStyleSheet()`-Aufrufe in den neuen Widgets.

### Layout: Bereiche unter der Mod-Liste (`anvil/widgets/_mod_list/sections.py`, Maße in `common.py`)

- Ein senkrechter Splitter teilt Mod-Liste, Presets, Frameworks und „Aus Default“
  (6c, ganz unten, damit die Griffe 1 und 2 bleiben). Die
  Bereiche haben je eine `CollapsibleSectionBar` (34 px,
  `_SECTION_BAR_HEIGHT`). Zugeklappt ist der Bereich genau so hoch wie seine
  Leiste.
- **Fenstergröße:** Wächst das Fenster, bekommt nur die Mod-Liste den Platz
  (Stretch 1/0/0/0) – die Bereiche behalten ihre Höhe. Schrumpft es, gibt zuerst
  die Mod-Liste nach, aber nie unter 120 px (`_MOD_LIST_MIN`, Mindesthöhe der
  Liste im Splitter); danach die Bereiche.
- **Grundregel: offen heißt sichtbar.** `_TREE_MIN_VISIBLE` = 90 px ist eine
  Sicherheitsgrenze (Leiste + Spaltenkopf + eine Zeile ergeben höchstens 88 px).
  Klick und Ziehen lassen einen offenen Bereich bei 90 px oder weniger nie
  stehen: Er bleibt oder wird zu. Nur Qt selbst kann einen offenen Bereich so
  stauchen (kleiner werdendes Fenster – schon bei der Mindestgröße 1000×650 möglich, wenn der
  Nachbar hochgezogen ist) – dann verschwindet nur die Liste und kommt
  mit mehr Platz zurück. Geprüft wird bei jeder Größenänderung des Bereichs
  (`eventFilter`, Resize).
- **Ziehen an der Leiste** (`_drag_section`): Der Platz kommt nur aus der
  Mod-Liste, nie vom Nachbarbereich; sie behält mindestens 120 px. Ein Zug nach
  oben macht nie kleiner. Eine zugeklappte Leiste klappt nur
  auf, wenn sie wirklich Platz gewinnt.
- **Ziehen am Splittergriff:** Hier verteilt Qt selbst (die 120 px der
  Mod-Liste gelten auch hier), und Qt schiebt auch den entfernteren Bereich mit (bei zugeklappten Presets
  bewegt Griff 1 in Wahrheit die Frameworks).
- **Loslassen** (`_settle_after_drag`): Für Leiste und Griff gilt dieselbe Regel.
  Ein offener Bereich mit 90 px oder weniger klappt zu, sonst wird seine Höhe
  gemerkt. Am Griff (`_on_handle_released`, nur linke Maustaste) wird nur
  ausgewertet, was sich seit dem Drücken verändert hat – ein Klick ohne Zug
  ändert nichts. Gemerkt wird nur bei den zwei Bereichen am Griff; ein
  mitgeschobener Bereich klappt höchstens zu und behält seine alte Höhe.
- **Klick zum Aufklappen** (`_open_section`): Qt hebt nur die Höchstgrenze auf
  und ließe den Bereich auf Leistenhöhe stehen. Darum setzt Anvil die Höhen
  selbst. Ziel ist die gemerkte Höhe, sonst 220 px (`_SECTION_OPEN_HEIGHT`). Den
  Platz gibt zuerst die Mod-Liste bis auf ihre 120 px. Reicht das nicht, gibt
  ein offener Nachbar ab, aber nur so weit, dass seine Liste sichtbar bleibt.
  Reicht es dann nur für weniger als das Ziel, geht der Bereich kleiner auf,
  solange er über 90 px bleibt – sonst bleibt er zu.
- **Klick zum Zuklappen** (`_close_section`): Der Bereich geht auf Leistenhöhe,
  den Platz bekommt die Mod-Liste. Der Nachbar bleibt unverändert.
- **Von selbst geöffnet** (`_ensure_section_room`, beim Show-Ereignis eines
  Bereichs per `QTimer.singleShot(0)`, weil Qt die Höhen erst im nächsten
  Durchlauf verteilt): Das Show-Ereignis kommt beim ersten Zeigen des Fensters
  (auch nach einer Meldung beim Start über einen nxm-Link), beim Einblenden
  (ein Spiel bekommt Presets oder Frameworks) und wenn die Liste wieder
  gezeigt wird (Wechsel im Stapel, Fenster wiederhergestellt).
  Erscheint ein offener Bereich zum ersten Mal, legt Anvil seine Höhe auf
  130 px fest (`_SECTION_AUTO_HEIGHT`) – nicht Qts Schätzung. Danach bekommt
  nur ein offener Bereich ohne sichtbare Zeile Platz (gemerkte Höhe, sonst
  130 px); ein wieder gezeigter Bereich behält seine Höhe. Es klappt
  dabei nichts zu – zugeklappt wird nur durch den Benutzer. Ausgeblendete
  Bereiche behalten bei Qt ihre Höhe.

---

## 8c. Design-System (`anvil/styles/dark_theme.py`, seit 28.11.2026 drei Designs)

Es gibt nur noch moderne Designs. Alle drei kommen aus **einem** Token-Template
`anvil/styles/modern/anvil-modern.qss`; Platzhalter wie `{{accent}}` ersetzt
`_load_modern_theme()`. Das QSS wird immer auf die **QApplication** gesetzt
(`apply_theme(app, …)`), nie aufs Fenster – sonst überdeckt es die Live-Vorschau.

| Design | Gespeichert (`style/theme`) | Farbwahl | Icons |
|---|---|---|---|
| Dunkel | `Anvil Dunkel` | Akzent `style/accent`: teal, violet, blue, magenta | `modern/dark/` |
| Hell | `Anvil Hell` | Akzent wie Dunkel | `modern/light/` |
| Cyberpunk | `Anvil Cyberpunk` (Anzeige „Cyberpunk“) | Farbpaar `style/cyber_pair` | `modern/cyberpunk/` |

- **Name „Anvil Cyberpunk“:** „Cyberpunk“ allein war ein altes klassisches Theme.
  `migrate_theme_settings()` stellt jeden nicht-modernen Namen (also auch das alte
  „Cyberpunk“) beim Start auf „Anvil Dunkel“ um – das neue Design ist davon nicht betroffen.
- **Farbpaare** (`MODERN_CYBER_PAIRS`, Hauptfarbe + Zweitfarbe): neon = Türkis + Magenta
  (Standard), classic = Gelb + Türkis, matrix = Grün + Türkis, blood = Rot + Türkis,
  violet = Violett + Türkis; dazu drei gedämpfte (`MODERN_CYBER_DARK_PAIRS`): night =
  Petrol + Magenta, ember = Orange + Petrol, deepsea = Blau + Türkis. Haupt- und Zweitfarbe
  der gedämpften Paare haben zum Hintergrund mindestens Kontrast 4,5 (beide sind Schriftfarben).
  Lesen mit `pair_pref(settings)`, unbekannte Werte → neon.
  Die Palette hat dann zusätzlich `accent2`/`accent2_soft` (Zweitfarbe), `line` und
  `hov` werden aus der Hauptfarbe abgeleitet (leicht leuchtende Rahmen).
- **Cyberpunk-Aufbau:** Template wie immer, danach werden alle `border-radius` auf 0
  gesetzt (`_square()`) und `modern/anvil-cyberpunk.qss` **hinten** angehängt – gleiche
  Selektoren dort gewinnen. Darin: umrandete Knöpfe (Hauptfarbe; Zweitknöpfe wie
  Abbrechen/Zurück/Hell in der Zweitfarbe), Monospace für Spaltenköpfe, Leistentitel,
  Zahlen und Statuszeile, Bereichsleisten mit 3-px-Akzentkante. Dunkel und Hell bleiben
  dadurch byte-gleich.
- **Laufzeit-Palette für Paint-Code:** `theme_color(rolle)` liefert den aktiven Token.
  Cyberpunk setzt zwei Schalter: `square` (eckig) und `mono` (Monospace).
  Paint-Code fragt `theme_radius(px)` (gibt im eckigen Design 0), Widget-eigenes QSS
  läuft durch `theme_corners(qss)`. Benutzt in: Mod-Liste (Schalter, Trennerbalken,
  Konflikt-Badge, Kategorie-Pill), Profilleiste, Cover-Knopf, Kategorie-Chips im
  Mod-Detail, Log-Bereich, Toast, Programme-Dialog, Instanz-Chip (Werkzeugleiste),
  Instanz-Manager (Auswahl, Chips, Farbfelder), Spielkacheln im Assistenten.
  Der Log-Bereich setzt sein QSS nur beim Anlegen – nach einem Live-Wechsel
  behalten vorhandene Einträge ihre Form bis zum Neustart.
  Kanten-Farbe `line` im Cyberpunk: aus der Hauptfarbe gemischt, bis der Kontrast
  zum Hintergrund mindestens 1,8 ist (`_cyber_line()`).
  Version und Priorität der Mod-Liste kommen bei `mono` über die
  FontRole des Modells in Monospace.
- **Einstellungen → Style** (`anvil/widgets/_settings_dialog/style.py`): drei
  Design-Karten; bei Cyberpunk werden statt der Akzentzeile die Farbpaare gezeigt
  (leuchtende in der ersten Zeile, gedämpfte darunter). Akzent-, Paar- und Dichte-Knöpfe
  sind `_BoldSafeButton`: das QSS zeigt den gewählten Knopf fett, Qt misst aber mit der
  normalen Schrift – die Klasse plant die Breite für fett mit ein.
  Gespeichert wird in `accept()`, `reject()` stellt Design, Akzent, Dichte und Paar zurück.
- **Hell/Dunkel-Knopf in der Titelzeile** (`anvil/_mainwindow/notifications.py`):
  aus Dunkel **und** Cyberpunk geht es nach Hell, aus Hell nach Dunkel. Das Paar bleibt
  gespeichert und ist beim nächsten Wechsel zu Cyberpunk wieder da.
- **Design und Aufbau:** Dunkel/Hell gehören zum gewohnten Aufbau, Cyberpunk zum Aufbau mit
  Kästen (`layout_mode.layout_for_theme()`, siehe 8b). Wechselt ein Design die Familie,
  gelten die Farben sofort, der Aufbau nach „Jetzt neu starten“.
- **Neue Widgets:** kein `setStyleSheet()` – das Theme-QSS wird vererbt. Wer doch
  eigene Farben/Ecken malen muss, nimmt `theme_color()` + `theme_radius()`.

---

## 9. Was NIEMALS passieren darf

1. **NIEMALS** Mod-Dateien direkt ins Game-Verzeichnis kopieren (nur Symlinks, außer Frameworks und GameCopyDeployPaths)
2. **NIEMALS** die Ordnerstruktur in `.mods/` verändern (Flatten nur für den obersten Wrapper-Ordner des Archivs, NICHT für Game-Verzeichnisse wie archive/, bin/, r6/). Gilt für **bestehende** Mod-Ordner; wie ein Mod beim Installieren erst zusammengebaut wird, regelt Abschnitt 5 (Groß-/Kleinschreibung)
3. **NIEMALS** Frameworks in `.mods/` oder modlist.txt ablegen
4. **NIEMALS** modlist.txt ändern ohne auch active_mods.json zu aktualisieren (bei Rename/Delete)
5. **NIEMALS** eine Reihenfolge pro Profil lesen oder schreiben — es gibt nur `.profiles/modlist.txt` (`read_global_modlist` / `write_global_modlist`, für Rename/Delete `rename_mod_globally` / `remove_mod_globally`). Die alte `.profiles/<Profil>/modlist.txt` wird nicht mehr gelesen; die Funktionen dafür und die Migrationen sind seit 28.11.2026 entfernt
6. **NIEMALS** den Deploy-Mechanismus (Symlinks, Kopien, Manifest, Purge, Frameworks) ändern ohne ausdrückliche Zustimmung von Marc. Das schließt ein: `mod_deployer.py` samt Unterpaket `anvil/core/_mod_deployer/` (`deploy.py`, `purge.py`, `load_order.py`, `paths.py`), `GamePanel.silent_deploy`/`silent_purge` (`anvil/widgets/_game_panel/deploy.py`), GameCopyDeployPaths, GameDirectInstallMods, install_framework(), die Purge-Logik, und alles was bestimmt wie Dateien ins Game-Verzeichnis gelangen.
7. **NIEMALS** die Mod-Ordnerstruktur durch Flatten zerstören
8. **NIEMALS** einen Eintrag, der nur aus der ANZEIGE genommen wird (gesperrte Frameworks, Presets, aus Default geteilte Mods und Trenner, bei getrennten Profilen die Mods und Trenner der anderen Profile), beim Umsortieren seine Position in der modlist.txt verlieren lassen. Ohne Trennung: `merge_hidden_order()` — ein geteilter Trenner samt Mods hängt am nächsten sichtbaren Nachbarn (`anchor_next`), alles andere am vorherigen, außer es folgt direkt auf so einen Block (6c). Mit Trennung: `apply_visible_move()` — nur das Gezogene bewegt sich, alles Unsichtbare bleibt stehen (6d)
9. **NIEMALS** Code ändern ohne vorher MO2-Referenz zu lesen (`/home/mob/Projekte/Fremd-Mod Manager/mo2-referenz/src/`)
10. **NIEMALS** eine Reihenfolge (modlist.txt, plugins.txt) aus einer sortierten Ansicht schreiben. Mod-Liste: Ansichtszeilen immer über `mapToSource` in Quellzeilen umrechnen, Verschieben nur solange `is_priority_order()` gilt. Plugins-Tab: `_persist_plugin_tree_order()` bricht in der ersten Zeile ab, solange nicht nach Index aufsteigend sortiert ist — diese Sperre darf nicht entfernt werden (siehe 8b)

---

## 10. Bekannte Unterschiede zu MO2 (bewusst anders)

1. **Physisches Deploy statt VFS** — Linux hat kein USVFS. Symlinks sind die Alternative.
2. **Getrennte Dateien** — modlist.txt (Reihenfolge) + active_mods.json (Aktiv-Status). Ermöglicht globale Reihenfolge mit profil-spezifischem Aktiv-Status.
3. **modlist.txt nicht invertiert** — Einfacher zu lesen. Deployer reversed intern.
4. **Framework Direct-Install** — MO2 verwaltet keine Frameworks. Anvil kopiert sie ins Game-Dir.
4b. **Eigene Bereiche statt einer Liste** — MO2 zeigt jede Mod in einer einzigen Liste und filtert hoechstens. Anvil zieht ganze Mod-Klassen (Frameworks, Charakter-Presets, aus Default geteilte Mods) in eigene Bereiche unter der Liste.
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
10. **Sicherung als eine ZIP für die ganze Instanz** — Die Referenz hat zwei getrennte Knöpfe
   (`mainwindow.cpp`): „Backup of mod list" (`on_saveModsButton_clicked`) kopiert die `modlist.txt`
   des **aktuellen** Profils als `modlist.txt.<Zeitstempel>` daneben, „Backup of load order"
   (`on_saveButton_clicked`) kopiert `plugins.txt`, `loadorder.txt` und `lockedorder.txt`; je
   höchstens 10 (`createBackup` → `removeOldFiles`). Zurückgespielt wird 1:1, danach wirft
   `Profile::refreshModStatus()` Namen ohne Mod hinaus und hängt nicht gelistete Mods deaktiviert an.
   Anvil legt eine ZIP mit globaler Reihenfolge, Aktiv-Status, Plugin-Liste, Gruppen und
   Spiel-Einstellungen **aller** Profile, dazu Kategorien, Eigenschaften, Framework-Zustand und
   allen meta.ini/FOMOD-Auswahlen an (Abschnitt 7b). Weil die Reihenfolge für alle Profile gilt
   (Punkt 2), gehört der Aktiv-Status aller Profile dazu. Mods und Plugins, die nach der Sicherung
   dazukamen, behalten Platz und Zustand, statt deaktiviert (Mods) bzw. aktiv am Ende (Plugins,
   `read_entries()`; die Referenz hängt neue Plugins in `refreshESPList` inaktiv ans Ende,
   `pluginlist.cpp`) angehängt zu werden.
11. **Spiel-Einstellungen pro Profil werden getauscht** — Die Referenz lenkt das Spiel per VFS auf
   die INIs im Profilordner (Zielpfad: `profile.cpp`, `absoluteIniFilePath`). Anvil kopiert die echten Dateien beim
   Profilwechsel hin und her (Abschnitt 7c).
12. **Mods aus Default in anderen Profilen** — In der Referenz sind Profile völlig unabhängig
   (`profile.cpp`, eigene Liste je Profil; das Kontextmenü in `modlistcontextmenu.cpp` kennt nur
   „Enable/Disable selected“). Anvil schreibt im Profil Default Geteiltes in die
   `active_mods.json` anderer Profile (Abschnitt 6c) und kann Profile trennen (6d): Die Referenz
   zeigt in jedem Profil alle Mods.
13. **Fenster „Was ist neu“** — einmal nach einem Update (`anvil/core/whats_new.py`, Einstellungen
   `General/last_seen_version` und `General/last_seen_notes`; frische Installation ohne Instanzen
   zeigt es nicht). Texte in `whats_new.*`. **Bei jedem Release den Text neu schreiben UND
   `NOTES_ID` ändern** — mit alter Kennung geht das Fenster nicht auf (lieber keins als ein altes).
   Knopf „Changelog öffnen“ führt zum CHANGELOG auf GitHub.

---

## 11. MO2-Referenz

Der MO2-Quellcode liegt in `/home/mob/Projekte/Fremd-Mod Manager/mo2-referenz/src/`. Wichtige Dateien:

| MO2-Datei | Anvil-Äquivalent | Beschreibung |
|-----------|-----------------|-------------|
| `modlist.cpp` | `mod_list_io.py` | modlist.txt lesen/schreiben |
| `modinforegular.cpp` | `mod_entry.py` | Mod-Metadaten, Rename |
| `modlistviewactions.cpp` | `anvil/_mainwindow/mod_actions.py` (dazu `separators.py`, `groups.py`, `categories.py`, `import_export.py`) | Kontextmenü-Aktionen |
| `modlistcontextmenu.cpp` | `anvil/_mainwindow/mod_context_menu.py` | Aufbau des Kontextmenüs der Mod-Liste |
| `usvfsconnector.cpp` | `mod_deployer.py` (Klasse) + `anvil/core/_mod_deployer/` (`deploy.py`, `purge.py`, `load_order.py`, `paths.py`) | Deploy-Mechanismus |
| `installationmanager.cpp` | `mod_installer.py` | Mod-Installation |
| `profile.cpp` | `anvil/_mainwindow/profiles.py` | Profil-Verwaltung |
| `modlistsortproxy.cpp` | `anvil/widgets/_mod_list/proxy.py` (`ModListProxyModel`) | Sortieren/Filtern der Mod-Liste |
| `pluginlistsortproxy.cpp` | `anvil/widgets/_game_panel/plugins.py` (`_apply_plugins_sort`) | Sortieren im Plugins-Tab |
| `mainwindow.cpp` (`createBackup`, `on_saveModsButton_clicked`, `on_restoreModsButton_clicked`) | `backup_io.py` + `_create_backup`/`_restore_backup` in `anvil/_mainwindow/backup.py` | Sicherung / Wiederherstellen |
| `modinfodialog*.cpp` | `anvil/dialogs/_mod_detail_dialog/` (ein Modul je Reiter) | Mod-Details |
| `settingsdialog*.cpp` | `anvil/widgets/_settings_dialog/` (ein Mixin je Reiter) | Einstellungen |

**REGEL: Bevor Code an Mod-Verwaltung, Deploy, oder modlist.txt geändert wird, MUSS die entsprechende MO2-Datei gelesen werden.**

---

## 12. Code-Aufbau: Mixins und Unterpakete

Seit 28.11.2026. Große Module sind nach Aufgaben geteilt, der Code wurde dabei nur verschoben.

**Regel:** Keine Python-Datei unter `anvil/` über 800 Zeilen (Ziel 700). Ausnahme nur, wenn eine
einzelne Funktion so lang ist (`_mod_deployer/deploy.py`: `deploy()` — geschützt, Regel 9.6).

**Aufbau:**
- Die Klasse bleibt im Original-Modul und behält ihren Import-Pfad
  (`from anvil.mainwindow import MainWindow` gilt weiter).
- Ihre Methoden liegen in Mixins im Unterpaket `_<modul>/` direkt daneben; die Klasse erbt sie:
  `class MainWindow(_MenusMixin, …, QMainWindow)`. Eine Qt-Basisklasse steht immer zuletzt. Mixins heißen
  `_<Aufgabe>Mixin`, ein Modul je Aufgabe.
- Konstanten und kleine Funktionen: `helpers.py` / `common.py` / `constants.py` im Unterpaket.
  Das Original-Modul importiert nur, was es selbst braucht; Namen, die von außen über das
  Original-Modul gelesen werden, reicht es weiter und markiert sie mit `# noqa: F401`.
- Unterpakete importieren nie ihr eigenes Original-Modul (Kreisimport) und nie ein fremdes
  `_<modul>/`-Paket – immer das Original-Modul (`anvil.widgets.game_panel`, nicht `…/_game_panel/…`).

| Original-Modul | Unterpaket | Teile |
|---|---|---|
| `anvil/mainwindow.py` | `anvil/_mainwindow/` | layout (Kästen), layout_classic (gewohnt), layout_switch (Neustart-Hinweis), menus (☰/? und Aktionen), menus_classic (Menüleiste), view_state, instances, profiles, modlist, mod_actions, mod_context_menu, separators, groups, categories, presets, shared (Mods aus Default), owners (Profile trennen), frameworks, framework_menu, install, import_export, backup, storage, folders, tools, conflicts, game_start, nexus, nexus_query, notifications, bg3, helpers |
| `anvil/widgets/game_panel.py` | `anvil/widgets/_game_panel/` | tabs (Reiter, zwei Anordnungen), deploy, launch, proton_shims, redmod, watcher, executables, plugins, data_tabs, downloads, download_actions, items, helpers |
| `anvil/widgets/mod_list.py` | `anvil/widgets/_mod_list/` | sections, columns, extras (Frameworks/Presets/Aus Default), tree, proxy, delegates, scrollbar, common |
| `anvil/models/mod_list_model.py` | `anvil/models/_mod_list_model/` | drag_drop, rows, constants |
| `anvil/widgets/profile_cards.py` | `anvil/widgets/_profile_cards/` | inline_edit, drag, widgets (Karte) — Aufbau mit Kästen |
| `anvil/widgets/profile_bar.py` | `anvil/widgets/_profile_bar/` | inline_edit, drag, styles, widgets — gewohnter Aufbau |
| `anvil/plugins/base_game.py` | `anvil/plugins/_base_game/` | detection, frameworks, hooks |
| `anvil/core/mod_deployer.py` | `anvil/core/_mod_deployer/` | deploy, purge, load_order, paths, result |
| `anvil/core/bg3_mod_installer.py` | `anvil/core/_bg3_mod_installer/` | lifecycle, modlist, overrides, install, state, common |
| `anvil/core/grb_forge.py` | `anvil/core/_grb_forge/` | data, archive, append, fs, common (keine Hauptklasse – Modul reicht nur weiter) |
| `anvil/widgets/settings_dialog.py` | `anvil/widgets/_settings_dialog/` | ein Mixin je Reiter (`_build_<reiter>_tab()`) |
| `anvil/dialogs/mod_detail_dialog.py` | `anvil/dialogs/_mod_detail_dialog/` | eine Funktion `_build_<reiter>_tab()` je Reiter, editor, common |
| `anvil/widgets/instance_wizard.py` | `anvil/widgets/_instance_wizard/` | pages, delegate, constants |
| `anvil/widgets/script_merger_dialog.py` | `anvil/widgets/_script_merger_dialog/` | merge_mod, kdiff3, workers, icons |

**Wo liegt eine Methode?** `grep -rn "def _name" anvil/` – der Klassenname im Original-Modul
sagt nur, wem sie gehört, nicht wo sie steht.

**Tests – Namen patchen:**
- Patchen, wo der Name **nachgeschlagen** wird: im Teilmodul, das die Methode enthält,
  z. B. `mock.patch("anvil._mainwindow.game_start.QMessageBox")`,
  `monkeypatch.setattr("anvil._mainwindow.profiles.Toast", …)`.
- **Nicht** im Original-Modul (`anvil.mainwindow.QMessageBox`): dort steht der Name meist gar nicht
  mehr, und wo er nur weitergereicht wird, gelingt der Patch, wirkt aber nicht.
- Wirkt überall: Attribute gemeinsamer Objekte (`PySide6.QtWidgets.QMessageBox.warning`,
  `monkeypatch.setitem(<dict>, …)`).
- Importiert eine Methode erst beim Aufruf (`from anvil.core.mod_deployer import ModDeployer`
  in `_crash_recovery_purge`), wird am Quellmodul gepatcht (`anvil.core.mod_deployer.ModDeployer`).
- Methoden lassen sich weiter ungebunden aufrufen: `MainWindow._ctx_group_color(fenster, …)` mit
  `SimpleNamespace` – alles, was die Methode über `self.` braucht, muss der Ersatz mitbringen.
  Ruft ein Mixin eine Schwester-Methode ungebunden auf, dann über das Mixin
  (`_DeployMixin._melde_deploy_luecken(self, …)`), nie über die Hauptklasse (Kreisimport).
