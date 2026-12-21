# Anvil Organizer — Architektur-Dokumentation

**Letzte Aktualisierung:** 2026-12-08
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
| Frameworks (CET, F4SE) | User installiert manuell | Eigene Ablage `.frameworks/`, Kopie ins Game-Dir nur während des Spiels (6) |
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
│   ├── modlist.txt               # Reihenfolge von Default, für ältere Anvil-Versionen (siehe 7d)
│   ├── profile_modlists.json     # Markierung: jedes Profil hat seine eigene Reihenfolge (7d)
│   ├── framework_state.json      # Frameworks: Version, Installationszeit (siehe 6)
│   ├── frameworks.txt            # Framework-Liste für alle Profile: +Name/-Name, oben gewinnt (siehe 6)
│   ├── Default/
│   │   ├── modlist.txt           # Reihenfolge des Profils (seit 29.11.2026, siehe 7d)
│   │   ├── active_mods.json      # Welche Mods aktiv sind (pro Profil)
│   │   ├── plugins.txt           # Plugin-Reihenfolge + an/aus (Bethesda-Spiele)
│   │   ├── groups.json           # Mod-Gruppen in Trennern
│   │   ├── shared_mods.json      # NUR in Default: Mods für andere Profile (siehe 6c)
│   │   ├── mod_owners.json       # NUR in Default: welche Mod welchem Profil gehört (siehe 6d)
│   │   ├── main_profile.json     # NUR in Default: Profile „Im Spiel“ (Haupt-Profil, 6l;
│   │   │                         #   .off = abgeschaltet, ruht)
│   │   ├── body_memory.json      # NUR in Default: An/Aus je Körper (6l)
│   │   └── game_settings/        # Kopie der Spiel-INIs des Profils (siehe 7c)
│   ├── Vanilla/
│   │   ├── modlist.txt
│   │   └── active_mods.json
│   ├── Kleiderschrank/           # Nur mit Haupt-Profil (6l): besitzt alle Kleidung
│   │   ├── wardrobe_ids.json     # Körper-IDs: Kleidung je Körper + gemerktes An/Aus
│   │   └── wardrobe_places.json  # Fach je Kleidung (zuletzt gesehen)
│   ├── profiles_order.json       # Reihenfolge der Profil-Leiste (mit Haupt-Profil = Priorität)
│   └── ...
├── .haupt/                       # Haupt-Profil (6l): errechnete modlist.txt + active_mods.json,
│                                 #   game_settings/; neben einem eigenen Profil-Ordner .haupt-<Name>
├── .downloads/                   # Heruntergeladene Archive
├── .backups/                     # Sicherungen backup_JJJJ_MM_TT_hh_mm_ss.zip (höchstens 10, siehe 7b;
│                                 #   Ausnahme: Kleiderschrank räumt nicht auf, 6g),
│                                 #   dazu frameworks-umzug-<Zeit>/ vom Framework-Umzug (6)
├── .frameworks/                  # Frameworks, je eins ein Ordner, Aufbau wie im Spielordner (6)
├── .crash_help/                  # Nur Cyberpunk: gesicherte Logs/Berichte je Sitzung, settings.json,
│                                 #   launches.json, seen.json, bisect.json, order_seen.json,
│                                 #   overlap_cache.json, overlap_ok.json, nexus_replaced.json (siehe 6f)
├── .overwrite/                   # Schreibschicht im OverlayFS-Betrieb (beim Symlink-Deploy ungenutzt)
├── .deploy_manifest.json         # Tracking aller erstellten Symlinks
├── .anvil_originals.json         # Merkzettel: Framework-Kopien + Spieldateien darunter (*.anvil_backup, 5)
├── .modindex.json                # Zwischengespeicherte Dateilisten je Mod
├── categories.json               # Kategorien
├── framework_updates.json        # Ergebnis der Framework-Update-Prüfung (10.22), Cache
├── game_patch.json               # Spiel-Patches (6k): neuester Patch, gelesene Logs, Cache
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

### Entpacken: Zwischenordner (`anvil/core/temp_space.py`, seit 05.12.2026)
Archive werden nicht im System-`/tmp` entpackt, sondern in `<Anvil-Ordner>/cache/entpacken` (`make_temp_dir`; im
Systemordner nur, wenn der Basisordner fehlt – er wird nie neu angelegt, z. B. Wechsellaufwerk weg –, der
Zwischenordner ein Symlink ist oder sich nicht anlegen lässt, z. B. keine Schreibrechte oder eine Datei gleichen Namens). Jeder Zwischenordner beginnt mit `anvil_`; gelöscht werden nur
solche Ordner (keine Dateien, keine Symlinks) – der Basisordner ist frei wählbar, auch das Home. Grund: `/tmp` liegt oft im Arbeitsspeicher, im Flatpak ist es
ein Stück von `/run/user/<uid>` (wenige GB, geteilt mit dem Desktop). Ein 3,8-GB-Archiv mit FOMOD (Entpacken +
Kopie der Auswahl) füllte es; alle folgenden Installationen scheiterten, Ton/Fenster des Desktops hingen am selben Platz.
- `extract_to_temp`/`install_from_archive` (`mod_installer.py`) und `assemble_fomod_files` (`fomod_parser.py`) legen dort an.
  `assemble_fomod_files` löscht seine halbe Kopie, wenn das Kopieren scheitert (z. B. Platte voll), und gibt den Fehler weiter.
- `_install_archives` merkt sich beim äußersten Aufruf, was im Ordner schon lag, und löscht am Ende alles Neue –
  so bleibt auch nach einer Ausnahme mitten in `_install_archives_now` nichts liegen. Die Collection-Installation
  (`_collection_install_archive`) räumt genauso auf. Ordner, die gerade jemand benutzt, meldet er mit `hold`
  an (`release` gibt sie frei); `temp_entries()` lässt sie aus – so löscht dieses Aufräumen nicht den Ordner,
  in den die Collection-Abfrage (`_Abruf`, `anvil_collection_`) im Hintergrund gerade das Paket lädt.
- Beim Start (`main.py`, erst nach der Einzelinstanz-Sperre) werden die `anvil_`-Ordner dort gelöscht: Reste eines abgestürzten Laufs.
- `extract_to_temp` und `install_from_archive` räumen per `@cleans_up_on_error` selbst auf. Die Framework-Prüfung vor
  `_install_archives` (`_try_install_as_framework`, `_on_fw_archives_dropped` in `frameworks.py`) trägt denselben
  Dekorator: scheitert danach etwas (z. B. `is_framework_mod`), verschwindet ihr Entpackordner; `framework_menu.py` hat try/finally.
- Die Basis-Verschiebung (`base_migration.py`) kopiert `cache/entpacken` bewusst mit: eine neue Ausschlussregel passte nicht
  mehr zum Journal einer abgebrochenen Verschiebung aus v1.9.0 (Fortsetzen bricht dann ab). Die mitkopierten Reste löscht
  der Start gleich danach im neuen Ordner (`clean_temp_root` läuft nach der Verschiebung).
- Nicht umgestellt: Sicherung (`backup_io.py`, kleine Profil-Dateien), Skript-Vergleich (`kdiff3.py`), BG3-Installer,
  `_grb_forge/data.py` (`TemporaryFile`, Deploy-Code).
- **Abweichung:** die Referenz entpackt direkt in den Ziel-Mod-Ordner; nur einzelne Installer-Dateien landen im
  System-Temp und werden nach der Installation gelöscht, ein Aufräumen beim Start gibt es dort nicht.
- Downloads melden ihren Fortschritt als 64-Bit-Zahl (`_DownloadWorker.progress`), ein int-Signal lief über 2 GB über.

---

## 5. Deploy-Mechanismus

**⚠️ SCHUTZREGEL: Der Deploy-Mechanismus (Symlinks, Kopien, Manifest, Purge) darf NICHT ohne ausdrückliche Zustimmung von Marc geändert werden. Jede Änderung am Deployer muss vorher besprochen und genehmigt werden.**

### Ablauf beim Game-Start
1. `silent_purge()` — Entfernt alle alten Symlinks (liest Manifest)
2. `silent_deploy()` — Erstellt neue Symlinks für alle aktiven Mods
3. Spiel wird gestartet

### Deploy-Logik (`ModDeployer.deploy()` in `anvil/core/_mod_deployer/deploy.py`)
Reihenfolge und aktive Mods kommen aus dem Profil, mit dem gestartet wird
(`read_profile_modlist`, seit 29.11.2026 eine eigene Liste je Profil, 7d).
```
Zuerst die eingeschalteten Frameworks aus .frameworks/ (niedrigste Priorität zuerst, siehe 6),
dann jede aktive Mod (reversed, höchste Priorität zuletzt):
  Für jede Datei in .mods/ModName/ (Framework: .frameworks/Name/):
    Berechne relativen Pfad (z.B. archive/pc/mod/datei.archive)
    Gleiche die Schreibweise an (CaseIndex)
    Ziel = Game-Dir + relativer Pfad
    Wenn Ziel eine echte Datei ist → ÜBERSPRINGE (Safety Rule, AUSSER Frameworks:
      Framework aus der Ablage legt sie als <Datei>.anvil_backup beiseite, Purge legt sie zurück)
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
- modlist.txt des Profils: Erste Mod = höchste Priorität (oben in GUI)
- Deployer reversed die Liste intern → "last wins"
- Bei Dateikonflikten gewinnt die Mod mit der höchsten Priorität

### Purge-Logik
- Liest `.deploy_manifest.json`
- Entfernt alle Symlinks die auf `.mods/` zeigen
- Entfernt `shim_copy`-Dateien (CET-Lua-Mods, Proton-Shims)
- Entfernt leere Verzeichnisse die beim Deploy erstellt wurden
- Framework-Kopien aus der Ablage (`.frameworks/`) stehen im Manifest (type: "copy") und werden mit
  entfernt; danach kommen beiseitegelegte Originale (`"original"`) zurück. Dauerhafte Kopien aus der
  Zeit vor dem Umzug stehen in keinem Manifest und bleiben, bis der Umzug sie wegräumt (6)

### OverlayFS-Deploy (`overlay_deployer.py`, `overlay_mount.py`, `_overlay_helper.py`, seit 04.12.2026 nicht mehr „experimentell“)
Statt Symlinks legt Anvil die Mods als Kernel-Overlay über den Spielordner. Der Spielordner selbst wird
nie beschrieben; Schreibzugriffe des Spiels landen in `.overwrite`.

**Ablauf** (`silent_deploy` im Game-Panel):
1. `OverlayDeployer.deploy()` baut die Schicht `.overlay/stage/<…>` aus Hardlinks in `.mods/` und schreibt
   Manifest (`.overlay_manifest.json`) und `.overlay/mount.conf` – **ohne** einzuhängen.
2. Danach kommen BA2-Archive, `plugins.txt` und Proton-Shims in die Schicht.
3. Erst dann `finish_deploy()` → Helfer `mount`. Änderungen an einer schon eingehängten unteren Schicht
   sieht der Kernel nicht zuverlässig. Scheitert das Einhängen oder wird die Passwort-Abfrage abgebrochen,
   ist `success=False` und das Spiel startet nicht (die Referenz bricht den Start genauso ab,
   `usvfsconnector.cpp` Z. 214–217).
4. Ohne aktive Mods wird nur eingehängt, wenn danach noch etwas in der Schicht liegt (Proton-Shim für
   von Hand installiertes F4SE/SKSE) – sonst kein Mount, das Spiel startet pur (wie beim Symlink-Weg).

**Abhängen** (`purge()`): nach dem Spielende, vor jedem Start, beim Umschalten auf Symlinks und beim
nächsten Start von Anvil (`_crash_recovery_purge`, falls Manifest oder `mount.conf` liegen). pkexec wird
nur gerufen, wenn wirklich etwas hängt (`is_mounted`, exakter Mountpunkt; lässt es sich nicht feststellen,
gilt es als eingehängt). Scheitert das Abhängen oder wird
abgebrochen, bleibt **alles** liegen – ohne `mount.conf` käme Anvil nie wieder an den Mount. Fehlt
`mount.conf`, reichen die Ziele aus dem Manifest. Scheitert es nach dem Spiel, sagt Anvil es per Meldung.
Nach einem gescheiterten oder abgebrochenen Abhängen fragt Anvil 30 s lang nicht erneut (Umschalten und
Instanzwechsel rufen `purge()` an mehreren Stellen), sondern meldet dasselbe noch einmal.
Läuft das Spiel, wird nichts abgehängt (auch nicht beim Umschalten auf Symlinks); im Symlink-Betrieb räumt
`silent_purge` eine übrig gebliebene Schicht ab (`_purge_stale_overlay`).

**Ordner:** Arbeitsordner je Mount liegen **neben** ihrer Schreibschicht:
`<upper.parent>/.anvil-work-<upper.name>/m<N>` – der Kernel verlangt beide im selben Dateisystem, auch wenn
`.overwrite` umgezogen ist. Weitere Ziele (eigene Trenner-Zielpfade) schreiben in `.overlay/upper-N`.
Fehlt ein Zielordner, scheitert der Deploy mit Meldung; ebenso, wenn zwei Ziele gleich sind oder ineinander
liegen (`overlay.nested_targets`) – eine Schicht verdeckte sonst die andere. Liegen die Mods auf einem anderen Laufwerk als die
Instanz, gehen keine Hardlinks – jeder Start kopiert dann; die Einstellungen sagen das vorab.

**mount.conf** (Zeilenformat, kein JSON, Pfade dürfen `:` `,` `|` enthalten):
```
MOUNT
ZIEL=/…/Cyberpunk 2077
LOWER=/…/.overlay/stage/main
LOWER=/…/Cyberpunk 2077
UPPER=/…/.overwrite
WORK=/…/.anvil-work-.overwrite/m0
```
`read_mount_conf` liest auch das alte Format `MOUNT=ziel|lower:lower|upper|work`; vor jedem Helfer-Aufruf
wird ins neue Format umgeschrieben. Geschrieben wird über eine Zwischendatei (`os.replace`). Ist ein Eintrag
unvollständig oder relativ, gilt die ganze Datei als kaputt – dann zählen die Angaben aus dem Manifest
(je Mount Ziel, upper, work), und fehlt auch das, wird wenigstens der Spielordner geprüft. Anvil leert nur
Ordner, die wie ein Arbeitsordner heißen (`_ist_arbeitsordner`, dieselbe Regel wie im Helfer).

**Helfer** (`_overlay_helper.py`, Version 4): ein kurzer bash-Kopf, der Rest ist Python (`HELPER_PY`, reines
ASCII, läuft mit `LC_ALL=C`). pkexec startet ihn als root, der Python-Teil legt root **sofort ab**: uid/gid des
Aufrufers (`PKEXEC_UID`), keine Zusatzgruppen, `no_new_privs`, wirksam nur `CAP_SYS_ADMIN` (`CAP_DAC_OVERRIDE`
nur kurz, um dem eigenen Kind die Zuordnung zu schreiben; `CAP_SETFCAP` nur, wenn root selbst aufruft – der Kernel
verlangt es nur für die Zuordnung der äußeren uid 0). `SIGCHLD` wird zurückgesetzt, damit die PID des Kindes bis
`waitpid` reserviert bleibt.

**Gebaut wird die Schicht nicht vom Helfer**, sondern von einem Kindprozess in einem eigenen Benutzer-Namensraum
(`unshare(CLONE_NEWUSER|CLONE_NEWNS)`, Zuordnung `0 <uid> 1`, vom Helfer geschrieben – das Kind bleibt nicht
„dumpable“, niemand kann es per ptrace steuern). Das Kind öffnet die Schichten selbst und baut das Overlay mit
`fsopen`/`fsconfig`/`fsmount` (`userxattr,index=off,redirect_dir=nofollow,metacopy=off`, `nosuid,nodev`) und
schickt den Mount-Griff per `SCM_RIGHTS` zurück. Der Helfer prüft ihn selbst (Typ Overlay, nicht nur lesend,
`nosuid`/`nodev`, noch nirgends eingehängt) und hängt ihn mit `move_mount` an den geprüften Zielgriff.
Grund (Sicherheitsprüfung 04.12.2026, zwei Runden): Der Kernel merkt sich die Rechte dessen, der eine Schicht
baut, und arbeitet damit weiter – beim Kopieren geänderter Dateien („copy-up“) und beim Aufräumen des
Arbeitsordners. Als root wurde so eine setuid-Datei aus einer präparierten Schicht root-eigen kopiert; mit
`CAP_DAC_OVERRIDE` löschte der Kernel fremde Dateien im Arbeitsordner und machte fremde 0700-Ordner lesbar. Im
eigenen Namensraum hat er nur die Rechte des Nutzers. Liegt Fremdes im Arbeitsordner, hängt der Kernel nur
lesend ein – der Helfer bricht dann mit `bad_work` ab. `fsopen` mit EPERM (Kernel vor 5.11 oder gesperrte
Namensräume, Ubuntu/AppArmor) meldet `userns`, ENOSYS/ENODEV `kernel_old`. **Voraussetzung: Linux 5.11** (`overlay.kernel_too_old`)
und **python3** (`overlay.no_python`). Overlay-Merker stehen jetzt in `user.overlay.*`; alte
`trusted.overlay.*` in bestehenden Schreibschichten wirken nicht mehr (Lösch-Marker – Gerätedateien 0/0 –
gelten weiter, auch root-eigene aus älteren Fassungen).

Was der Helfer prüft, weil der Aufrufer die `mount.conf` vorgibt:
- jeder Ordner gehört dem Aufrufer, keine Systemordner (`/etc`, `/usr`, `/var` außer `/var/home`, `/run`
  außer `/run/media` …), geöffnet mit `O_PATH` (keine Nebenwirkung bei FIFOs/Geräten); Schichten auf einer
  FUSE ohne `allow_other` lehnt das **Kind** an seinen eigenen Griffen ab (`fuse_layer`) – der Helfer prüft
  nur Namen, und dazwischen könnte ein anderer Ordner an ihrer Stelle liegen;
- das Ziel muss für den Nutzer beschreibbar sein (`not_writable`: ro eingebunden, kein Schreibrecht), und
  nirgends darunter darf ein Eintrag mit `chattr +i`/`+a` liegen (per `statx`, ca. 0,2 s für 7500 Einträge) –
  den dürfte auch der Besitzer nicht ersetzen, die Schicht täte es. Scheitert `statx` (außer ENOENT) oder ist ein
  **eigener** Ordner darunter unlesbar, gilt das als gesperrt – sonst ließe sich die Prüfung per `chmod` während
  des Durchlaufs abschalten. Fremde unlesbare Ordner bleiben erlaubt (die Schicht öffnet sie auch nicht). Der
  Durchlauf hält nur einen offenen Griff je Ebene (Limit 1024 bei `flatpak-spawn`), höchstens 256 Ebenen tief;
  fehlt `statx` → `kernel_old`;
- **REDmod-Skripte** (`mods/<Name>/scripts/`) kommen nicht in die Schicht: redMod.exe übersetzt sie unter Wine
  falsch (kaputte `r6/cache/modded/final.redscripts`, danach fehlen allen Skript-Mods Grundklassen). Der
  Symlink-Weg benennt sie vor dem REDmod-Lauf kurz um (`_shim_redmod_scripts`); in der Schicht geht das nicht –
  Ordner aus einer unteren Schicht umbenennen gibt EXDEV (`redirect_dir=nofollow`, mit `userxattr` Pflicht).
  Andere Programme, die Mod-Ordner im Spiel umbenennen, treffen dieselbe Grenze;
- liegt das **Ziel** auf einem `noexec`-Laufwerk, wird auch die Schicht `noexec` (das Kind setzt es, der Helfer
  prüft es nach; wird das Ziel erst nach der Vorprüfung `noexec` → `moved`) – sonst höbe sie es auf. Schichten auf
  `noexec` zählen bewusst nicht: ins Ziel darf der Nutzer ohnehin kopieren, und sonst startete das Spiel nicht,
  wenn nur die Instanz auf einem `noexec`-Laufwerk liegt;
- kein Ziel mit darunter eingehängten Laufwerken (`submounts`, vor dem Bauen und vor dem Anhängen), keine
  gleichen oder ineinanderliegenden Ziele (`nested`, an den Namen und an den echten Pfaden – Symlinks; zeigt ein
  Ziel beim Anhängen woandershin als bei der Prüfung: `moved`), Arbeitsordner nur `…/.anvil-work-*/m<N>`
  (alt: `…/.overlay/work/m<N>`), upper und work im selben Mount;
- scheitert eine von mehreren Schichten – egal an welcher Stelle –, nimmt `fehler()` die schon angehängten
  wieder ab (`ANGEHAENGT`), außer jemand hat inzwischen darin eingehängt;
- abgehängt werden nur eigene Overlays, tiefere Ziele zuerst: am offenen Griff (`mnt_id` aus `fdinfo` gegen
  `mountinfo`, Quelle `anvil-overlay`, Wurzel des Mounts, Besitzer), dann `umount2("/proc/self/fd/N",
  MNT_DETACH)` auf genau diesen Griff (kein Wettlauf über Namen). Weil der offene Griff den Mount selbst
  festhält, gibt es kein EBUSY mehr – darum vorher: `belegt()` sucht in `/proc/*/` (cwd, root, offene Dateien
  per `O_PATH` auf `fd/N` – nicht `fdinfo`, das an einer angehaltenen FUSE hängen kann –, `maps`-Pfade) nach
  Prozessen des Nutzers, die noch darin arbeiten (Launcher, Wine-Hilfsprozesse) – auch in anderen
  Mount-Namensräumen (Proton/pressure-vessel, Flatpak) und in Kopien im eigenen (Bind-Mount des Ordners): die
  Kopie der Schicht hat eine andere mnt_id, aber dasselbe Gerät (`maj:min` aus der jeweiligen `mountinfo`). 5 Versuche im Sekundenabstand, dann `busy`, nichts wird
  abgehängt. **Grenze:** Prozesse anderer Nutzer, von root oder nicht „dumpable“ sieht der Helfer nicht.
  Erst danach, direkt vor `umount2`: kein Mount innerhalb der Schicht (`submounts`, MNT_DETACH nähme ihn mit);
- zum Abhängen reicht `ZIEL` in der `mount.conf` (Rückfall über Manifest/Spielordner nach einem Absturz).
Der Helfer löscht nichts – den Arbeitsordner (`work/work`, Rechte 000) legt der Kernel mit den Rechten des
Nutzers an, Anvil räumt ihn selbst weg (`_räume_work`, vor jedem Deploy und nach dem Abhängen).
Reste älterer Fassungen (root-eigen unter `.overlay/work/`) bleiben liegen.

Alles, was als root läuft, startet Anvil über `/usr/bin/env PATH=<nur Systemordner> SHELL=/bin/sh pkexec …`
(`_ALS_ROOT`) – pkexec sucht Programme sonst im PATH des Aufrufers, der oft mit `~/.local/bin` beginnt, und
verweigert den Aufruf ganz, wenn `$SHELL` nicht in `/etc/shells` steht (z. B. `/usr/sbin/zsh`). Scheitert das
Einhängen vor dem Spielstart, startet das Spiel nicht (auch im REDmod-Weg) – sonst liefe es ohne Mods. Ohne Einrichtung ruft
Anvil `pkexec bash -c <Helfertext>` auf – kein Skript im Home, das sich bis zur
Passwort-Eingabe austauschen ließe. „Mount ohne Passwort einrichten“ gibt Helfertext und polkit-Regel als
Argumente an `pkexec sh -c` (ebenfalls keine Datei); das Skript bricht ab (`unsafe_dir`), wenn
`/usr/local` oder `/usr/local/libexec` nicht root gehören oder für andere beschreibbar sind. Die Regel gilt nur für genau diesen Helfer, genau diesen
Nutzer (Name aus der uid, nicht aus `$USER`, per `json.dumps` eingesetzt) und nur mit
`subject.local && subject.active` – auch Aufrufe aus dem Flatpak über `flatpak-spawn` zählen als aktive Sitzung
(gemessen mit `pkcheck`). Der Helfer trägt `# anvil-helper-version: N` (`HELPER_VERSION`). Ein älterer
Systemhelfer wird **nicht** benutzt, und Anvil warnt beim Start (`overlay_helper_check.py`) mit „neu
einrichten“/„entfernen“ – ältere Fassungen laufen ohne Passwort als root und prüfen nichts.
**Wer am Helfer etwas ändert, erhöht `HELPER_VERSION`.**

**Kernel:** `mount_requirements` prüft `/proc/filesystems`, dann `modprobe -n overlay`, dann
`/lib/modules`. Fehlen die Module des laufenden Kernels, aber andere liegen da, heißt die Meldung
„Kernel aktualisiert – bitte neu starten“.

**Tests:** `tests/test_overlay_helfer_echt.py` führt den Helfer wirklich aus – in `unshare -rm`
(eigener Benutzer- und Mount-Namensraum), dazu ein Lauf von Deploy bis Abräumen (`_overlay_ns_lauf.py`) und
die Angriffe aus der Sicherheitsprüfung mit zwei Nutzern (`unshare --map-auto`): setuid-Datei, Fremdes im
Arbeitsordner, fremder 0700-Ordner; dazu Rückbau bei zwei Schichten und die Prüfung des Mount-Griffs.

**Nicht gemessen:** Flatpak ohne Einrichtung (erscheint der Passwortdialog über `flatpak-spawn`?),
Flatpak-Steam, Ubuntu (AppArmor-Sperre für Benutzer-Namensräume – das Kind trennt sich darum noch mit
`CAP_SYS_ADMIN` ab) und SteamOS, Bethesda-Spiele mit Overlay. Bekannte Grenze: Spielstände in eigenen
Trenner-Zielen landen während des Spiels in der versteckten `.overlay/upper-N`.

---

## 6. Frameworks (Direct-Install)

**⚠️ SCHUTZREGEL: Der Deploy-Mechanismus für Frameworks (Kopien, Erkennung, Installation) darf NICHT ohne ausdrückliche Zustimmung von Marc geändert werden.**

Frameworks (CET, RED4ext, ArchiveXL, etc.) werden ANDERS behandelt als normale Mods (seit 11.12.2026,
Marcs Entscheidung, gilt für alle Spiele außer BG3 und Ghost Recon Breakpoint):

- **Eigene Ablage:** `<Instanz>/.frameworks/<Name>/` (`InstancePaths.frameworks`, Schlüssel
  `path_frameworks_directory`), Verwaltung in `anvil/core/framework_store.py`. Nicht in `.mods/`.
- **Eigene Liste für alle Profile:** `<profiles>/frameworks.txt`, `+Name` an, `-Name` aus, oben = höchste
  Priorität. Steht nie in einer `modlist.txt` und erscheint nie in der Mod-Liste – auch nicht bei offenem
  Schloss. Ein Schalter (`_fw_toggle_active` → `framework_store.set_enabled`) schaltet es in jedem Profil ab.
- **Deploy:** `framework_store.deploy_dirs()` → `set_frameworks()` am Deployer
  (`_refresh_skipped_mods`, `_game_panel/deploy.py`). Symlink-Weg (`_mod_deployer/deploy.py`): Frameworks
  laufen vor allen Mods, immer als echte Kopie (`is_direct`), Schlüssel `"[Framework] Name"` im
  Manifest; eine Mod darf eine Kopie aus demselben Lauf ersetzen (Mods gewinnen). Liegt unter einer
  Framework-Kopie eine echte Datei (Spieldatei, alte Kopie), wird sie als `<Datei>.anvil_backup`
  beiseitegelegt (`_mod_deployer/originals.py`): erst kommt sie auf den Merkzettel
  `.anvil_originals.json` neben dem Manifest, dann wird sie verschoben; `"original"` steht im
  Manifest-Eintrag. Auch jede Framework-Kopie kommt vor dem Kopieren auf den Merkzettel (eine
  JSON-Zeile je Eintrag, nur angehängt), ebenso eine Mod-Kopie über einem beiseitegelegten Original.
  Beim normalen Aufräumen gilt eine Kopie, die noch Anvils unveränderte Kopie ist (`is_own_copy`:
  Zeit beim Kopieren statt der heutigen der Quelle, oder gleicher Inhalt), als einfach zu löschen –
  ohne Behalten und ohne Reverse-Sync (sonst schöbe eine ältere Fassung in der Ablage die neuere Kopie
  zurück). Steht sie auf dem Merkzettel (Eintrag mit derselben Quelle wie im Manifest – sonst gehört er
  zur Framework-Kopie darunter) und ist nicht mehr Anvils Kopie, wurde sie im Spiel geändert:
  über einem Original bleibt sie (Spiel-Update), sonst kommt sie per Reverse-Sync in die Quelle (auch
  gekürzt oder geleert). Das Aufräumen entfernt danach noch liegende Kopien, die
  noch die aus dem Lauf sind (Zeit der Quelle, gleicher Inhalt oder – nur hier, für nie fertig
  gewordene Kopien – vorderes Stück der Quelle; scheitert eine Framework-Kopie oder irgendeine Kopie über
  einer Datei, die derselbe Lauf schon geschrieben hat (Kopie oder Link, `written_targets`), löscht der Deploy das halbe Stück sofort – sonst
  holte der Reverse-Sync es in die Ablage oder in `.mods/` der schwächeren Mod). Eine
  echte Datei, die nach dem letzten Merkzettel-Eintrag geschrieben wurde (Spiel-Update, auch über
  einem Mod-Link), bleibt – die Sicherung darunter fällt weg. Alles andere vom Merkzettel kommt
  zurück, auch ohne Manifest (abgebrochener Lauf): `purge()`, der Start von Anvil (`instances.py`) und der Wechsel auf
  Overlay (`_migrate_from_symlinks`) laufen auch, wenn nur der Merkzettel liegt, und `deploy()` legt
  ohne Manifest erst alles zurück. Scheitert das Zurücklegen, ist `success` falsch und der Merkzettel
  bleibt. Ist die Datei im Spiel inzwischen neuer als die Kopie (Spiel-Update bei liegenden Mods),
  bleibt sie, und die alte Sicherung fällt weg. Liegt beim Beiseitelegen schon eine
  `.anvil_backup`, wird nichts angefasst (Fehler im Ergebnis) – eine Sicherung wird nie überschrieben.
  Entscheidung: Anvil kann eine alte, abweichende Framework-Kopie im Spielordner nicht von einer
  Spieldatei unterscheiden – sie wird deshalb wie eine Spieldatei behandelt (bei jedem Start
  beiseitegelegt und zurückgelegt), nie gelöscht. Overlay (`overlay_staging.py`): Frameworks werden zuerst in dieselbe
  Schicht gelegt, Mods darüber. Frameworks laufen ohne Mod-Index (direkt aus der Ablage), ohne
  Nummerierung, ohne LML-/REDmod-Sonderweg, werden **nie** ins BA2 gepackt (der Packer kennt nur
  `.mods/`) und bringen leere Ordner mit (z. B. `lml/`, `created_dirs`). Kein Reverse-Sync beim
  Deploy; beim Aufräumen kopiert der Reverse-Sync eine im Spiel geänderte Framework-Datei
  in die Ablage. Neue Dateien, die ein Framework beim Spielen anlegt (CET `config.json`, Logs), stehen
  in keinem Manifest: im Symlink-Betrieb bleiben sie im Spielordner liegen, im Overlay landen sie
  in `.overwrite`. Damit kommen Frameworks beim Spielstart ins Spiel und nach dem Spiel wieder raus
  (außer „Mods nach Spielende liegen lassen“).
- **Installation** (`install_framework(..., store_root=...)`): Aufbau in `<Ablage>.anvil_neu`, dann
  Tausch über `.anvil_alt` (`framework_store.begin_install`/`finish_install`), Zustand über
  `record_install` (`locked`, `version`; `active` nur ohne Ablage). Ohne `store_root` (BG3, Ghost Recon
  mit eigenem Forge-Deployer: `RequiresForgeDeployment`) der alte Weg direkt ins Spiel.
- **Umzug** (`anvil/core/framework_migration.py`, beim Laden der Instanz über `_fw_migrate`):
  - aus `.mods/`: Framework-Ordner, die zu `GameDirectInstallMods` passen, gemischt nach der
    Reihenfolge des geladenen Profils; eine neuere, andere Datei aus dem Spielordner gewinnt; die
    Version aus `meta.ini` geht in `framework_state.json`.
  - nur im Spielordner: nur von Anvil installierte (`_von_anvil`: Eintrag mit `installed_at` oder mit
    `locked`, `active` und `version` zusammen – so schrieb die Installation bis 2.0.1; Entsperren,
    Umschalten und die alte Nexus-Abfrage schrieben nur einzelne Felder). Grenze: ein von Hand
    kopiertes Framework, das entsperrt, umgeschaltet und per Nexus abgefragt wurde, sieht genauso aus
    und zieht mit um (gesichert, läuft danach aus der Ablage). Übernommen werden die
    `detect_installed`-Pfade und `pattern`-Einträge mit Ordner (ein bloßer Dateiname sagt nicht, wo
    die Datei liegt); nur leere Ordner zählen nicht; Ordner, in die Mods gehören (`GameLMLPath`, `GameRedmodPath`), und Pfade durch
    Symlinks bleiben. Was keiner dieser Pfade trifft (z. B. CET-Skripte neben `version.dll`), bleibt
    dauerhaft im Spielordner – wer es sauber will, installiert das Framework neu.
  - schon in der Ablage, aber alter Mod-Ordner da (z. B. aus einer Sicherung): Ordner wegräumen.
  - Vorher Sicherung nach `.backups/frameworks-umzug-<Zeit>/` (Profil-Listen, Mod-Ordner, gelöschte
    Spieldateien), bei Fehler alles zurück (Listen nur, wenn schon eine geändert wurde, über
    Zwischendatei). Im Spielordner werden nur Dateien gelöscht, die gleich der Ablage sind.
    Ein Framework ohne Dateien wird übersprungen.
  - Läuft nicht, solange das Spiel läuft, ein Deploy-Manifest liegt, der Overlay-Mount steht oder der
    Spielordner fehlt (Laufwerk) – dann beim nächsten Laden. Bei „Mods nach Spielende liegen lassen“
    bleibt das Manifest liegen; einmal je Sitzung steht dazu ein Hinweis im Protokoll.
  - Danach Gruppen abgleichen (`cleanup_orphans`).
- **Bibliotheken als Framework (Cyberpunk, seit 14.12.2026):** RedFunctions (bringt RedRequire mit) und
  Redscript Config Framework stehen in `get_framework_mods()` und `GameDirectInstallMods` (dazu der Nexus-Titel
  „Redscript Configuration Framework“ als Ordnername) – viele Skript-Mods
  brauchen sie, als normale Mod ließen sie sich aus Versehen ausschalten. Bestehende Mod-Ordner holt der
  Umzug oben. RCF wird nur an `RedRCFInput/` und `DVRCF_Registry.reds` erkannt: in
  `r6/scripts/RedscriptConfigFramework/` legen Übersetzungen ihre Dateien ab, und
  `r6/storages/RedscriptConfigFramework/` ist die gemeinsame Ablage für die Karten vieler Mods – beides nie als
  Muster (ein Ordner-Muster räumt beim Framework-Update fremde Dateien weg). Eigene Einstellungen
  (`RedFunctions.ini`, RCF-Werte) schreibt das Spiel im Overlay nach `.overwrite`, die über der
  Framework-Schicht liegt; die Pakete bringen keine solche Datei mit. Im Symlink-Betrieb bleiben sie im
  Spielordner liegen (wie bei allen Frameworks) – wer den Betrieb wechselt, hat zwei getrennte Stände.
  Nach dem Umzug sind beide in allen Profilen an, auch wo die Mod vorher aus war. Übersetzungen eines
  Frameworks (z. B. „Redscript Configuration Framework - German“) bekommen kein ⚠ und werden nicht
  automatisch verknüpft (`_translation_of_framework`): das Original steht nicht in der Mod-Liste. Gilt nur, wenn
  `T.names_framework` (Anzeige- oder Ordnername) passt: alle Kernwörter des Frameworks im Namen, kein fremdes Wort
  (Vorsilbe nur ab 4 Buchstaben: „Configuration“ zu „Config“, „Redux“ nicht zu „RED“) – „Codeware - German“ hängt
  so nicht an „Codeware Extensions“, „DE - Native Texte“ ist kein Native Settings UI. Steht das Framework noch als Mod da (vor dem Umzug; Ordner auch
  mit Version oder Nexus-Titel, `matches_direct_install`), gilt die Mod. Deinstallieren eines von Hand ins Spiel kopierten RCF löscht alle `DVRCF_*.reds`,
  DLL, `builds/` und Lizenz in `RedRCFInput/` (der leere Ordner bleibt) und den CET-Teil; die Sprachdateien in `translations/` bleiben (brauchen nur Codeware).
  Laufzeit-Dateien (`RedFunctions.ini`, `logs/`) stehen bewusst nicht in `detect_installed` – sonst gälte ein
  Rest davon als von Hand installiertes Framework. Test: `tests/test_rcf_und_redfunctions_framework.py`.
- **Name = Framework?** Symlink-Weg und Overlay (`OverlayStage.is_direct_install`, seit 14.12.2026) prüfen gleich:
  `matches_direct_install` – der Name muss mit dem Muster beginnen, danach nichts oder eine Version (was hinter
  der Version steht, ist egal: „Codeware 1.18.1 - Main File“; Grenze: „RedFunctions 0.22.2 - German“ gälte als Framework). Vorher prüfte
  das Overlay nur „enthält“: „Hollow Bra ArchiveXL“ galt als ArchiveXL und kam trotz „aus“ ins Spiel.
- **Script Extender** (SKSE64, F4SE, SFSE): `has_script_extender()` zählt auch die Ablage
  (`setFrameworkInstance` läuft dafür vor `update_game`, also vor der Programmliste; der Start ohne
  Steam prüft die Exe auch in der Ablage, `_binary_in_framework_store` in `_game_panel/launch.py`,
  weil der Deploy erst danach läuft) – der Loader
  liegt sonst nur während des Spiels im Spielordner. Wer Steam per Startoption direkt den Loader
  starten lässt, startet ohne Anvil-Deploy nicht mehr.
- **Pfad:** `path_frameworks_directory` steht wie die anderen Orte in `_PATH_KEYS`,
  `_STORAGE_COMPONENTS` und im Speicherort-Umzug (`frameworks`, Zielordner `Frameworks`); `framework_store` liest ihn über
  `InstanceManager.load_instance()`, ein ungültiger Wert fällt auf die Standardorte zurück.
- Rechtsklick auf die freie Fläche der Framework-Liste: „Framework installieren…“ und „Auf Updates prüfen“.
  Framework-Menü: „Framework installieren…“ (oben) und „Auf Nexus öffnen“. „Framework installieren…“
  (`_fw_install_from_file`) öffnet den Dateidialog im Download-Ordner (sonst Home; Filter auch „Alle Dateien“
  für Nexus-Downloads ohne Endung), sortiert Nicht-Archive mit Hinweis aus (`is_installable_archive`) und gibt
  die Archive an `_on_fw_archives_dropped` weiter, also derselbe Weg wie Hineinziehen. Läuft das Spiel, lehnt es
  ab – vor dem Dialog und noch einmal danach.
  Läuft das Spiel und ist das Glas weggeklickt, steht in beiden Menüs oben „Wieder sperren“ (`_fw_add_relock`).
- Die Erkennung ob ein Archiv ein Framework ist geschieht über `is_framework_mod()` mit Datei-Patterns
- Frameworks dürfen echte Dateien im Game-Verzeichnis überdecken (Safety-Check wird bypassed); aus der
  Ablage mit Sicherung `.anvil_backup` (siehe Deploy oben), alte `.mods`-Frameworks ohne Sicherung
  (die überdeckte Datei ist danach weg – so war es schon vor der Ablage)
- Der `root/`-Prefix (MO2 RootBuilder-Pattern) wird automatisch gestrippt
- Alte Framework-Ordner in `.mods/` (vor dem Umzug) gehen weiter über `GameDirectInstallMods` ins Spiel,
  außer das Framework liegt schon in der Ablage (dann nur Ordner, die zu `GameDirectInstallMods`
  passen) oder ist abgeschaltet (dann wie bisher jeder passende Ordner aus `managed_framework_mods()`
  – Spiele ohne `GameDirectInstallMods`, z. B. F4SE als normale Mod, schalten so ab;
  `_refresh_skipped_mods()`).
- Bei Neuinstallation eines Frameworks kommt ein Update-Dialog zur Bestätigung — außer beim
  „Update holen“ der Framework-Update-Prüfung (`_try_install_as_framework(…, expect=Name)`): dort hat
  das Update-Fenster schon gefragt (10.22); der Installationsweg selbst ist derselbe
- Unbekannte Archive mit ausführbaren Dateien (`.dll/.exe/.so/.asi`): Vermutung per Punkten
  (`detect_possible_framework`) → Fenster „Framework erkannt“. Liegen alle diese Dateien im eigenen Unterordner eines `GameModPluginDirs`-Ordners (Cyberpunk:
  `red4ext/plugins/<Mod>/`), ist es eine normale Mod – keine Frage (seit 05.12.2026: vorher wurde z. B.
  Identity Character Studio vorgeschlagen; bestätigt mit leerem Zielordner kamen nur die DLLs an die
  Spielwurzel, `archive/` und `r6/scripts/` fehlten). Bestätigte Frameworks mit leerem Zielordner
  werden bewusst weiter ab dem Ordner mit den DLLs installiert (Hüllordner wie `bin/` fallen weg).
  Wer die Frage früher bestätigt hat, hat einen Eintrag in der Nutzer-JSON des Spiels; `is_framework_mod`
  läuft vor der Vermutung und findet ihn weiter – den Eintrag im Plugin-Editor löschen (steht im CHANGELOG).

**WICHTIG:** Die Framework-Erkennung muss VOR dem Flatten des Archivs stattfinden, weil Flatten die Patterns zerstören kann.

**WICHTIG:** Framework-Reinstall (`_fw_reinstall`) nutzt den konfigurierten Downloads-Pfad und durchsucht Unterordner (nicht nur `.downloads/`).

### framework_state.json (`anvil/core/framework_state.py`)
- Liegt im Profile-Ordner der Instanz (`.profiles/framework_state.json`, Ort aus `.anvil.ini`), gilt
  für alle Profile. Ein Eintrag je Framework-Name: `{"locked": bool, "active": bool, "version": str}`,
  dazu `installed_at` (Unix-Zeit der letzten Installation über Anvil, `_after_framework_install` und
  `_fw_mark_installed`;
  entscheidet in 10.22, ob das Spiel-Log aktueller ist).
- Geschrieben bei der Installation (`install_framework()` → `record_install`: `locked: false`,
  `version` aus der `.meta` des Archivs, `active: true` nur ohne Ablage; Frameworks, die als Mod in `.mods/` kommen, haben erst nach
  dem ersten Umschalten einen Eintrag), beim Umschalten (`_fw_toggle_active`; nur noch BG3, mit Ablage schreibt es
  `frameworks.txt`) und beim Framework-Update (Abschnitt 10.22). Deinstallieren
  bzw. Löschen der Mod entfernt den Eintrag (`remove`) – beim Löschen eines alten Mod-Ordners
  nicht, wenn das Framework in der Ablage liegt, und bei Spielen mit `GameDirectInstallMods` nur für
  Ordner, die dazu passen. Deinstallieren löscht ebenso nur solche Mod-Ordner (Spiele ohne die Liste:
  jeden zugeordneten) und nimmt sie mit `remove_mod_globally` aus allen Profilen.
- An/aus steht seit 11.12.2026 in `frameworks.txt`. `active` in `framework_state.json` gilt noch als
  Startwert beim Umzug, für BG3 und für jedes Framework, das (noch) nicht in `frameworks.txt` steht
  (`framework_store.is_enabled()` fällt darauf zurück – Anzeige, Deploy, `_refresh_skipped_mods`).
- `locked` wird seit 11.12.2026 nicht mehr gelesen (Marc: keine Uhr, kein Dauer-Glas). Frameworks
  sind nur gesperrt, solange das Spiel läuft – über das Glas der Spielsperre (siehe Aufbau mit
  Kästen). Nötig ist das Feld nur in alten Einträgen: `_von_anvil` erkennt Einträge von vor 2.0.2 an
  `locked`/`active`/`version`, deshalb setzt `unlock_all()` es auf `false` statt es zu löschen (es läuft
  vor `_fw_migrate`, der Umzug kann sich verschieben). Neue Installationen haben `installed_at` und
  schreiben `locked: false` nur der Einheitlichkeit halber. Beim Laden einer Instanz setzt `framework_state.unlock_all()`
  alte `locked: true` auf `false` und löscht die alte Uhr `_unlock_box_expires_at` (gilt auch für BG3,
  `bg3.py` bleibt unverändert).
- Unlesbare Datei → `load()` liefert `{}` (Meldung auf stderr).

---

## 6b. Charakter-Presets

Ein Preset (z.B. ACU bei Cyberpunk) ist eine Einstellungsdatei, die ein
Framework einliest — keine Mod im üblichen Sinn. Anvil baut daraus trotzdem
eine **gewöhnliche Mod** in `.mods/`, mit dem Zielpfad schon im Ordner:

```
.mods/ACU-Preset - Grace (female)/
  bin/x64/plugins/cyber_engine_tweaks/mods/
    AppearanceChangeUnlocker/character-presets/female/Grace.preset
```

Gründe: Der gewöhnliche Deploy bringt sie ohne Sonderweg an die richtige
Stelle, und ein Update des Frameworks wirft sie nicht weg — was passierte,
schriebe man sie in dessen Ordner hinein.

- Presets stehen in der **modlist.txt** und in **active_mods.json** wie jede
  andere Mod. Ohne Eintrag in der modlist.txt werden sie nie ausgerollt
  (`ModDeployer.deploy()` liest die Liste).
- **Nur die Anzeige** ist anders: sie werden aus der Mod-Liste herausgefiltert
  und in einem eigenen Bereich darunter gezeigt (Gegenstück zum
  Frameworks-Bereich). Zuständig ist `MainWindow._split_presets()`
  (`anvil/_mainwindow/presets.py`).
- Die **Erkennung entscheidet der Inhalt**, nicht der Name und nicht der
  Trenner: `character_presets.is_preset_mod()` verlangt, dass alle Dateien der
  Mod die Preset-Endung tragen UND unter dem Zielpfad der Preset-Art liegen.
  Eine Mod mit zusätzlichem `.archive` greift ins Spiel ein und bleibt eine
  gewöhnliche Mod.
- Welche Preset-Arten ein Spiel kennt, sagt `plugin.get_preset_kinds()`. Leer
  heisst: der Bereich existiert dort gar nicht.
- Die Erkennung liest die **zwischengespeicherte Dateiliste** aus
  `.modindex.json` (siehe 10.6). Ist der Index leer oder veraltet, erscheint
  das Preset wieder in der Mod-Liste — ein bewusster, unschädlicher Rückfall.
- Von Anvil selbst angelegte Dateien (`meta.ini`, `codes.txt`,
  `fomod_choices.json`) und Punktdateien zählen bei der Erkennung nicht mit.
  Die Liste muss zu `deploy_rules.SKIP_FILES` passen; ein Test hält beide
  Mengen gleich.
- Beim Umsortieren hängt ein Preset an seinem vorherigen **sichtbaren
  Vorgänger** (`merge_hidden_order()`), nicht am Trenner. Zieht man
  ausgerechnet die Mod über ihm woanders hin, wandert es mit. Fürs
  Ausrollen folgenlos — Presets kollidieren mit nichts.
- Im Bereich gibt es nur **Ein/Aus, Ordner öffnen und Löschen**. Umbenennen,
  Eigenschaften, Kategorien und das Verschieben in der Reihenfolge sind für
  Presets nicht erreichbar. Bewusste Einschränkung, kein Versehen.

---

## 6c. Mods aus Default in anderen Profilen (`anvil/core/shared_mods.py`, seit 29.11.2026)

> **Mit Haupt-Profil (6l, Cyberpunk mit getrennten Profilen)** gilt dieser Abschnitt nur noch zum Teil – siehe 6l.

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
  (Name → Zielprofile), `applied` (Profil → was es aus Default bekommt, auch solange
  es in Default aus ist), `exceptions` (Mod → Profile, für die ihr geteilter Trenner
  nicht gilt: bei getrennten Profilen verschoben, siehe 6d, oder dort herausgenommen, siehe
  „Herausnehmen“).
- **Default ist der Hauptschalter (seit 30.11.2026):** Geteiltes kommt nur in ein Profil,
  solange es in Default an ist. `load_shared()` liest dafür `Default/active_mods.json` in
  `SharedMods.default_on` (nicht gespeichert; fehlt die Datei oder ist sie unlesbar: `None`,
  dann gilt der Schalter nicht). `shared_names()` filtert danach (`switched=True`); ein
  geteilter Trenner zählt nur, wenn für das Profil darunter etwas an ist. `switched=False`
  liefert alles, was geteilt *eingestellt* ist — so für `auto_sort` und die Sperre in
  `_move_to_bottom()`. Ausgeschaltetes bleibt in `applied` gemerkt (`alt & eingestellt`)
  und kommt beim Wiederanschalten an seinen alten Platz statt neu nach unten.
  Nach jedem Schalten in Default (Liste, „Aktiviere/Deaktiviere Ausgewählte“, „Aktiviere/Deaktiviere alle“, Presets) gleicht
  `_after_own_toggle()` sofort ab. Schaltet man im Zielprofil eine geteilte, in Default
  gerade ausgeschaltete Mod selbst an (nur ohne Trennung sichtbar), nimmt
  `_after_own_toggle()` sie aus `applied` — sonst schaltete der nächste Abgleich sie aus.
- **Trenner geteilt** = alles, was in der Reihenfolge **von Default** unter ihm steht,
  auch Mods, die später dazukommen (`shared_names()`). Jedes Profil hat seine eigene
  Reihenfolge (7d); was geteilt ist, entscheidet nur die von Default — `_default_order()`
  (in Default der Stand im Speicher, sonst `Default/modlist.txt`), ohne Frameworks
  `_shared_order()`. Umsortieren im Zielprofil ändert deshalb nie, was geteilt ist.
  **Frameworks** (`is_direct_install`) werden nie geteilt — sie fehlen in
  `_shared_order()` und im Menü (`_share_entries()`). Seit 11.12.2026 stehen sie in keiner
  Liste mehr (6), auch nicht entsperrt.
- **Wirkung über active_mods.json:** `sync_profiles()` schreibt die geteilten Mods
  in die `active_mods.json` der Zielprofile und schaltet aus, was nicht mehr
  geteilt ist (Differenz zu `applied`); danach schaltet der Übersetzungs-Wächter (6i) Übersetzungen ohne
  Haupt-Mod wieder aus. Deploy, Zähler, Konflikte und ältere
  Anvil-Versionen brauchen dadurch nichts davon zu wissen. Aufgerufen beim
  Laden der Liste (auch beim Profilwechsel, der die Liste neu liest), nach dem
  Umsortieren und nach dem Dialog.
- **Neben dem Nachbarn, sonst ganz unten im Zielprofil:** Neu Geteiltes (neu in `applied` und dort
  noch aus; ein in Default nur aus- und wieder angeschaltetes zählt nicht als neu) kommt seit 05.12.2026
  bei getrennten Profilen (`owners` gesetzt → `beside`) direkt **über** die nächste geteilte Mod, die in
  Default unter ihm steht und die das Zielprofil auch hat (`_neighbour_below()`, gleicher Trenner in
  Default; was dazwischen fehlt, wird übersprungen) – sonst landete eine Übersetzung unter ihrem Original
  und verlöre im Spiel. Steht der Nachbar im Zielprofil unter einem anderen Trenner, gilt das nur, wenn
  keiner der beiden gesperrt ist (geteilt, Zielpfad, unsichtbar). Ohne Nachbarn kommt es in der Reihenfolge
  des Zielprofils ans Ende (`_move_to_bottom()`), also auf die niedrigste Priorität — die eigenen Mods des
  Profils gewinnen. Ein Trenner, dessen geteilte Mods alle neu sind und unter dem im Zielprofil nichts
  anderes steht, wandert mit (ein geteilter Trenner ganz ohne Mods bleibt, wo er ist) – bei getrennten
  Profilen hinter den Block des nächsten geteilten Trenners, der in Default über ihm steht und den das
  Zielprofil hat (`_separator_above()`), ohne solchen Vorgänger (oder ohne Trennung) ans Ende; sonst reiht
  sich eine neue Mod am Ende ihres geteilten Trenners ein (eigene Mods behalten ihren Trenner und dessen
  Zielpfad). Eine einzeln geteilte Mod unter einem Trenner mit eigenem Zielpfad (`pinned`, aus den Trennern
  mit `deploy_path`) behandelt `_move_to_bottom()` genauso — sonst landete sie im Zielprofil im Spielordner
  statt im Zielpfad. Jede andere einzeln geteilte Mod kommt ans Ende, aber vor eine Schlussgruppe, deren
  Trenner geteilt ist, einen Zielpfad hat oder bei getrennten Profilen einem anderen Profil gehört (im
  Zielprofil unsichtbar; `owners` an `sync_profiles()`) (`_bottom_position()`). **Grenze:** Das gilt nur
  beim Teilen. Bekommt der Trenner seinen Zielpfad erst danach, bleibt die Mod im Zielprofil, wo sie steht
  (dort ggf. im Spielordner) — allgemein gilt ein Zielpfad je Profil für die Mods, die *in dessen
  Reihenfolge* unter dem Trenner stehen. Was im Zielprofil schon an war, bleibt, wo es ist — im Spiel
  ändert sich dadurch nichts (wichtig für die Umstellung und das Einschalten der Trennung). Aufheben
  schaltet aus, verschiebt nichts. Ändert der Abgleich die Reihenfolge des aktuellen Profils, ordnet
  `_follow_order_on_disk()` die Einträge im Speicher nach.
  Hat das andere Profile geändert, lesen die Profilkarten (Aufbau mit Kästen)
  ihre Zahlen neu (`ProfileCards.refresh_counts()`).
  Der Abgleich ändert nie, *was* geteilt ist — eine leere Reihenfolge oder ein
  fehlender Mod-Ordner löscht keine Einstellung. Kleidung im Kleiderschrank (6g, Cyberpunk) wird
  nicht geteilt, sondern liegt über `mod_owners` (6d) in den passenden Profilen; `_wardrobe_auto()`
  läuft vor diesem Abgleich.
- **Anzeige im Zielprofil:** geteilte Mods und Trenner stehen **an ihrem Platz** in der
  Reihenfolge des Profils in der normalen Liste, eingefärbt (seit 30.11.2026: Hintergrund
  in der Zweitfarbe des Themes `accent2`, sonst `accent`, Alpha 55 — `_shared_color()` in
  `mod_list_model.py`; ein geteilter Trenner bekommt die Farbe als `ForegroundRole`, die der
  Trenner-Delegat übernimmt; `ModRow.is_shared`, gesetzt von `_mark_shared_rows()`) und mit Tooltip `tooltip.shared_from_default` bzw.
  `tooltip.shared_separator_from_default`. `_split_shared()` gleicht ab und merkt sich
  `_shared_namen` / `_shared_forced`; in Default Ausgeschaltetes fehlt dort (Hauptschalter),
  sonst wird nichts ausgeblendet. Sie sind an, solange Default sie anhat und das Profil
  sie nicht herausgenommen hat (siehe „Herausnehmen“); `_write_current_modlist()` hält sie an. Ausnahme: eine
  geteilte Übersetzung, deren Haupt-Mod hier aus ist, ist aus und nicht erzwungen (6i, „Folgt der Haupt-Mod“). Ziehen ist erlaubt — es ist die Reihenfolge
  dieses Profils. Einen eigenen Bereich „Aus Default“ gibt es seit 29.11.2026 nicht mehr.
- **Herausnehmen (seit 15.12.2026, `anvil/core/shared_take_out.py`):** Eine Mod lässt sich aus
  einzelnen Profilen wieder herausnehmen – egal, ob sie einzeln oder über ihren Trenner geteilt ist.
  `take_out()` streicht das Profil aus `mods` und setzt, wenn der Trenner das Profil erreicht, eine
  Ausnahme in `exceptions`; ein Trenner nimmt dabei auch die einzeln geteilten Mods unter sich mit.
  `put_back()` macht es rückgängig (Ausnahme weg, sonst einzeln teilen); ein neu geteilter Trenner
  löscht die Einzel-Einträge der Mods darunter für dieses Profil, lässt Ausnahmen aber stehen (sie
  gehören auch 6d und `leave_separation`) – außer bei einer Mod, die zuvor einzeln geteilt war
  (also zurückgeholt). Einzeln Herausgenommenes holt man einzeln zurück.
  `take_out()` eines Trenners, der dort gar nicht geteilt ist, ändert nichts. `comes_in()` sagt, ob
  etwas für ein Profil geteilt ist. Wird eine Mod in ein anderes Profil und zurück nach Default
  verschoben, löscht `move()` alle ihre Ausnahmen – danach gilt ihr Trenner wieder überall (gewollt:
  Zurückverschieben ist ein Neuanfang). Wege:
  - Default-Fenster „In Profilen aktivieren …“: Profile, in die eine Mod über den Trenner kommt,
    stehen als „(über den Trenner)“ da und sind abwählbar (`via` im Dialog statt gesperrt). Es zählen
    nur Profile, deren Schalter man geändert hat.
  - Im Zielprofil: Haken raus (`_toggle_shared_row()` → `_take_out_here()`), „Deaktiviere
    Ausgewählte“ (`_ctx_enable_selected(…, take_out=True)`), Presets, Übersetzungs-Reiter.
    „Deaktiviere alle“ und der Crash-Helper (6f) schalten ohne `take_out` – Geteiltes bleibt an.
  - Ein geteilter Trenner („Deaktiviere alle im Trenner“ im Zielprofil oder abgewählt im
    Default-Fenster) fragt vorher (`_confirm_take_out_separators()`; die Zahl nennt die Mods, die
    dort gerade ankommen; im Zielprofil zusätzlich alle im Profil darunter gezogenen geteilten Mods und
    die eigenen Mods darunter, die dabei nur ausgeschaltet werden; Unter-Trenner zählen nicht). „Nein“ im
    Default-Fenster lässt den Trenner samt mitmarkierten Mods darunter geteilt, der Rest gilt;
    im Zielprofil bleiben bei „Nein“ die erfragten Trenner mit allem, was im Profil darunter steht;
    mitmarkierte Trenner, nach denen nicht gefragt wurde, gehen trotzdem aus, samt einer geteilten
    Mod, die im Profil unter sie gezogen ist (geht einzeln heraus). Bei mehreren Trennern fragt
    `dialog.take_out_separators_message` (Mehrzahl).
    Welche Mods ein Trenner mitnimmt, entscheidet die Reihenfolge von Default; eine im Profil
    darunter gezogene geteilte Mod geht einzeln heraus. Kommt unter einem geteilten Trenner im
    Zielprofil gerade nichts an (in Default alles aus oder schon herausgenommen, Trenner nicht
    eingefärbt), fragt „Deaktiviere alle im Trenner“ nicht und lässt ihn geteilt
    (`_shared_separators_here()`); schaltet Default darunter später etwas an, kommt es wieder.
    Im Default-Fenster geht so ein Trenner beim Abwählen trotzdem heraus (Rückfrage mit 0).
  `_take_out_here()` sichert einmal je Instanz und Sitzung (normale Sicherung über
  `_wardrobe_backup()`, Log-Zeile `[WARDROBE] backup`; schlägt sie fehl: Toast, nichts geändert),
  speichert, gleicht ab, schaltet das Herausgenommene im Profil aus und zeigt den Weg zurück (Toast).
  Zurück geht es über Default („In Profilen aktivieren …“) – oder im Profil selbst, wenn man die Mod dort
  noch einmal installiert (getrennte Profile: Fenster „In diesem Profil freigeben“, siehe 6d). Bei getrennten Profilen
  verschwindet Herausgenommenes aus der Liste des Profils – ein Trenner mit eigenen Mods des
  Profils darunter bleibt sichtbar, nur nicht mehr eingefärbt. Ohne Trennung bleibt es sichtbar; Haken
  rein macht es zur eigenen Mod dieses Profils, geteilt wird es dadurch nicht wieder (Anschalten
  löscht keine Ausnahmen – die gehören auch `leave_separation`, `move()` und `default_intro`).
  Ein geteilter Unter-Trenner geht bei „Deaktiviere alle im Trenner“ mit heraus.
- **Installieren und Umsortieren im Zielprofil** ändern nur dessen Reihenfolge (7d) – außer an geteilten
  Mods im mit Default gekoppelten Profil (dort zieht Default nach, siehe „Default koppeln“).
- **„Trenner aufräumen“** (`_tidy_kandidaten`) lässt Geteiltes in Ruhe.
- **Profilwechsel** liest die Liste neu ein (`_reload_mod_list()`, eigene Reihenfolge je
  Profil); der Abgleich läuft erst darin, wenn die Einträge zum neuen Profil gehören — mit
  den alten stünde Default beim Wechsel nach Default in falscher Reihenfolge.
- **Umbenennen/Löschen:** `rename_mod_globally()` / `remove_mod_globally()` und
  `_on_profile_renamed()` / `_on_profile_deleted()` ziehen die Datei mit. Ein
  umbenannter Trenner behält seine Endung `_separator` (`_rename_mod_folder`; ist der Name vergeben,
  still mit Nummer, siehe 8 „Gleichnamige Trenner“);
  wird trotzdem ein Trenner zur Mod, wechselt sein Eintrag nach `mods`.
  `_on_profile_created()` und `_on_profile_renamed()` entfernen den neuen Namen
  vorher aus der Datei, damit ein Profil nichts von einem früheren gleichen Namens erbt.
- **Dialog bei Mehrfachauswahl:** ein Profil, in das alle gewählten Mods über ihren Trenner
  kommen, steht als „(über den Trenner)“ da und ist abwählbar. Für Mods, die über den Trenner
  kommen, legt „an“ keinen eigenen Eintrag an, ein nicht angefasster Teilzustand ändert nichts,
  „aus“ nimmt sie heraus (siehe „Herausnehmen“).
- **Trenner geteilt oder aufgehoben:** eigene Einträge der Mods direkt darunter
  (`separator_children()`) für die betroffenen Profile fallen weg — der Trenner regelt
  sie ab da allein, Aufheben schaltet sie also auch aus.
- `mod_list_io` importiert `shared_mods` erst beim Aufruf — andersherum wäre es
  ein Kreisimport.

---

## 6d. Profile trennen (`anvil/core/mod_owners.py`, seit 29.11.2026)

> **Mit Haupt-Profil (6l, Cyberpunk mit getrennten Profilen)** gilt dieser Abschnitt nur noch zum Teil – siehe 6l.

Schalter pro Instanz: `separate_profiles` in `.anvil.ini` (Einstellungen → Allgemein,
Profil-Standardeinstellungen), anfangs **aus**. Aus: alles wie vorher, jedes Profil zeigt alle Mods.
An: jedes Profil zeigt nur seine eigenen Mods; was aus Default geteilt (und dort an) ist, steht eingefärbt an seinem Platz (6c).
Funktionen in `mod_owners`, die eine Reihenfolge bekommen, bekommen die **von Default**
(`_default_order()`: Teilen, Sortieren, Abgleich) — außer `visible_names()`, `hidden_separator_blocks()` und `move()`
(Trenner als Griff), die die des aktuellen Profils nehmen (`_owner_order()`); `move()` bekommt
die von Default zusätzlich als `shared_order` für die Ausnahmen.

- **Datei** `.profiles/Default/mod_owners.json`: `owners` (Mod/Trenner → Profil; fehlt = Default),
  `known` (alle Mods beim letzten Abgleich), `auto_shared` (was das Einschalten geteilt hat) und
  `also` (weitere Profile einer Mod, nur Cyberpunk – siehe „Eine Mod in mehreren Profilen“ unten).
  Ein Besitzer-Profil, das es nicht gibt, zählt als Default – außer die Mod liegt noch in einem
  weiteren Profil, dann gehört sie diesem (`load_owners()`; beim Umbenennen
  ungefiltert, `raw=True`, weil der alte Ordner dann schon weg ist). Frameworks (`is_direct_install`) gehören nie
  einem Profil (`_owner_keep()`), fremde Mods stehen nicht in der modlist.txt.
- **Einschalten** (`_apply_separation_change` → `auto_sort()`): nur in einem Profil an → gehört
  diesem; in mehreren an oder auch in Default an → Default, mit den anderen geteilt; nirgends an →
  Default; schon aus Default geteilt → Default. Eine passende alte Zuordnung bleibt. Ein Trenner
  gehört dem Profil, dem alle seine Mods gehören. Was so geteilt wird, schaltet `auto_sort()` auch
  in Default an (Hauptschalter, 6c; vermerkt in `auto_default_on`). Im Spiel ändert sich dadurch
  nichts.
- **Sicherheitsgurt:** Ohne `known` (noch nie sortiert) schaltet `enforce_owners()` nichts aus,
  und `adopt_new()` sortiert erst. Sonst wären beim ersten Laden alle Profile leer.
  **Ausschalten** (`forget_known()`) löscht `known` — beim nächsten Einschalten wird neu sortiert —
  und nimmt das Teilen aus `auto_shared` zurück (auch aus `applied`, damit die Mods an bleiben).
  Was `auto_sort` nur fürs Teilen in Default angeschaltet hat (Hauptschalter, 6c), steht in
  `auto_default_on` und geht dabei in Default wieder aus.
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
  Mod darunter, dazu der Trenner über einer aus Default geteilten Mod — außer
  er gehört einem anderen Profil (der bleibt unsichtbar). Der Zähler „Aktiv x / y“ zählt nur Sichtbares. Ein Profil-
  wechsel liest die Liste ohnehin neu ein (7d).
- **Umsortieren:** `apply_visible_move()` — bewegt wird nur, was gezogen wurde (das Modell merkt
  es sich in `_last_moved`; nur bei Erfolg, `dropMimeData` setzt es zurück), und zwar hinter seinen
  sichtbaren Vorgänger: eine Mod direkt dahinter, ein Trenner erst hinter die unsichtbaren Mods, die
  dem Vorgänger folgen (die gehören zu dessen Trenner). Ein gezogener Trenner nimmt alles mit, was
  in der Datei unter ihm steht, auch Unsichtbares. Landet ein Trenner mitten in einer Gruppe
  (gezogen oder neu angelegt, `_keep_group_after_new_separator`), holt `keep_hidden_in_group()`
  das Unsichtbare dahinter vor ihn — es bleibt in seiner alten Gruppe —, aber nur, wenn es mit keiner
  übersprungenen Mod im **aktuellen** Profil zusammen an ist (`_together_fn()`, Stand im Speicher);
  sonst bliebe die Ladereihenfolge nicht gleich, und es bleibt stehen. Die anderen Profile haben
  seit 29.11.2026 ihre eigene Reihenfolge (7d) — ein Zug hier ändert an ihnen nichts, außer an
  geteilten Mods (seit 05.12.2026, `_follow_shared_order()`, siehe „Default koppeln“). Das frühere
  Sicherheitsnetz für die Ladereihenfolge anderer Profile (`_keep_load_order()`, `together_net`) ist
  deshalb entfernt: hier ordnet der Nutzer selbst, ein ausgeblendetes Preset wandert mit seinem Trenner.
  **Installieren:** `before_block()` zieht die Einfügestelle vor ausgeblendete Trenner-Blöcke
  (`hidden_separator_blocks()`, `_owner_block`). Was aus Default geteilt ist, ändert ein Zug
  außerhalb von Default nie (6c).
  Nach jedem Zug baut `_on_mods_reordered()` bei Trennung die Liste neu auf (`_refresh_shared_view()`),
  sonst bliebe ein Trenner sichtbar, unter dem nur noch Mods anderer Profile stehen. Ohne Trennung nur,
  wenn der Abgleich etwas geändert hat (`_sync_shared_mods()`).
- **Neu installiert:** Was nicht in `known` steht, gehört dem aktuellen Profil (`adopt_new()`);
  in Default installiert bleibt es Default.
- **Verschieben** (`_ctx_move_to_profile` → `move(..., from_profile=…)`): im Profil „Nach Default
  verschieben“ und (seit 30.11.2026) „In Profil verschieben ▸“ für jedes andere Profil — falsch
  Abgelegtes geht so direkt weiter, ohne Umweg über Default (`_move_targets()`); in Default nur
  „In Profil verschieben ▸“. Ein Trenner ist der Griff für seine Mods —
  es wandern nur die, die dem aktuellen Profil gehören (Mods anderer Profile darunter bleiben), der
  Trenner selbst nur, wenn er ihm gehört. Das An/Aus wandert mit (alt aus, neu an). In der
  Reihenfolge des Zielprofils stehen die verschobenen Einträge danach wie im Ausgangsprofil
  (`place_like()` arbeitet in Gruppen — Trenner + die Mods darunter —, damit nichts seinen Trenner verliert: was im Zielprofil bleibt, bleibt in seiner Gruppe; ein verschobener Trenner nimmt seine Gruppe aus dem Zielprofil mit und kommt hinter die Gruppe des Trenners, der im Ausgangsprofil vor ihm steht (fehlt der im Zielprofil, hinter den nächsten früheren, den es dort gibt) — ist unter ihm im Zielprofil schon etwas an (`active`), bleibt er dort an seinem Platz, damit sich die Ladereihenfolge im Zielprofil nicht ändert (Entscheidung Marc 30.11.2026; `_ctx_move_to_profile` liest das An im Ziel vor `move()`, und was dort schon an war, z. B. aus Default geteilt, wird gar nicht neu eingereiht); mehrere zusammen Verschobene behalten ihre Reihenfolge aus dem Ausgangsprofil; eine verschobene Mod kommt in die Gruppe ihres Trenners aus dem Ausgangsprofil, hinter ihren nächsten Vorgänger dort; fehlt ihr Trenner, hinter ihren nächsten Vorgänger) — sonst stünden sie dort oben
  bzw. unten, mit anderer Ladereihenfolge und ohne den Zielpfad ihres Trenners. Wer Default
  verlässt, wird nicht mehr geteilt — auch nicht über einen geteilten Trenner: dafür trägt `move()`
  eine Ausnahme in `shared_mods.json` ein (`exceptions`: Mod → Profile), die auch nach dem
  Ausschalten gilt; zurück in Default fällt sie weg. Was Default im Zielprofil eingeschaltet hatte,
  wird aus `applied` genommen, damit es dort an bleibt.
  **Trennerwahl** (seit 09.12.2026, Wunsch Marc): Jedes Ziel ist ein Untermenü, dessen Titel selbst
  verschiebt (Loslassen jeder Maustaste, auch aus der offenen Trennerliste heraus über dem Titel, dazu
  Enter und — wenn der Stil es meldet — die Leertaste; `ClickableSubmenus` in `_mainwindow/move_menu.py`; das Verhalten oben,
  `place_like()`), ohne „>“ (`IconProxyStyle.drawPrimitive` lässt den Pfeil bei Aktionen mit
  `NO_SUBMENU_ARROW` weg). Hover zeigt die Trenner, die das Zielprofil zeigt (Linien kommen seit 11.12.2026 aus dem QSS, siehe 8c)
  (`_move_separator_targets()` → `profile_move.visible_separators()`). Die Regel muss dieselbe wie in
  `_split_owned()` bleiben: eigene Trenner, Trenner über eigenen Mods und aus Default Geteiltes (ein geteilter
  Eintrag zeigt den Trenner eines anderen Profils nicht). Mit Trenner wandern die Mods ans Ende seiner
  Gruppe im Zielprofil (`place_in_group()`: vor den nächsten Trenner, auch hinter Unsichtbares), in der
  Reihenfolge des Ausgangsprofils; was dort schon liegt oder an ist, behält seinen Platz. Ist ein Trenner
  in der Auswahl, gibt es keine Trennerwahl (er nimmt seinen Platz mit) — die Profile sind dann normale
  Einträge, ebenso ein Ziel ohne sichtbare Trenner. Untermenüs mit festem Elternteil (`QMenu(text,
  eltern)`): ein per `addMenu(str)` angelegtes Menü räumt PySide weg, sobald `action.menu()` abgefragt wird.
  Was aus Default geteilt ist (`ModRow.is_shared`), bietet `_move_entries()` außerhalb von Default
  nicht an. „Nach Default verschieben“ fehlt dann, denn es gehört Default schon (Entscheidung Marc
  30.11.2026, vorher tat ein Klick still nichts).
  Außerhalb von Default bietet `_move_entries()` außerdem nur an, was `mod_owners.move()` wirklich
  verschiebt: Eigenes oder einen Trenner mit eigenen Mods darunter (ein Default-Trenner, der nur
  wegen Geteiltem sichtbar ist, fehlt im Menü).
  Geht eine eigene Mod nach Default, die Default ins Ausgangsprofil zurückteilt (geteilter Trenner
  oder einzeln geteilt), schaltet `mod_owners.move()` sie dort nicht aus, sondern trägt sie in
  `applied` ein — sie bleibt an ihrem Platz an.
- **Teilen bei Trennung:** In Default lässt sich nur teilen, was Default gehört (`_share_entries()`).
  `shared_names(..., exclude)` lässt aus, was nicht mehr Default gehört;
  `exceptions` gelten immer (6c-Datei).
- **Profil gelöscht:** seine Mods gehen nach Default (`remove_profile()`) – außer sie liegen noch in
  einem anderen Profil (`also`), dann gehören sie diesem; in Default wird die Liste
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
- **Neues Profil** beginnt immer leer (7d); Gemeinsames teilt man aus Default.
- „Trenner aufräumen“ (`_tidy_kandidaten`) lässt die Mods anderer Profile in Ruhe.
- Der Schalter fehlt in den Einstellungen einer BG3-Instanz.
- BG3: aus (`_separation_on()` prüft `_bg3_installer`).
- **Default ist die Sammlung, kein Spielprofil** (seit 02.12.2026, `_default_is_collection` in
  `anvil/_mainwindow/game_start.py`, `_default_launch_blocked` in `coupling.py`): Bei getrennten
  Profilen startet Anvil mit Default nie die Sammlung selbst. Ohne Kopplung (siehe unten) fragt es
  „… mit keinem Profil gekoppelt. Weitermachen?“: **Ja** lässt ein Profil wählen, koppelt und
  startet; **Nein** bricht ab. Gibt es kein anderes Profil, nur ein Hinweis (OK). Geprüft wird zweimal:
  ganz vorn im Start-Knopf (`set_launch_guard`, `_game_panel/launch.py` — vor GRB-Forge und
  **REDmod**, die den Vorab-Deploy sonst umgehen) und in `_predeploy_for_launch` (Werkzeuge,
  Proton-Werkzeuge; Rückgabe `None` = Grund gemeldet). Mit „Mods dauerhaft im Spielordner lassen“
  wird ein **ungekoppeltes** Default (`_default_uncoupled()`) beim Profilwechsel, nach
  Mod-Änderungen, beim Einschalten des Modus und beim Schließen nur aufgeräumt, nie ausgerollt —
  sonst lüde ein Start über Steam die ganze Sammlung. Gekoppelt bleibt das gekoppelte Profil draußen.
  Ohne Trennung ist Default ein normales Profil.
- **Default koppeln** (seit 04.12.2026, `anvil/_mainwindow/coupling.py`, `anvil/widgets/coupling_menu.py`):
  Rechtsklick auf Default (Leiste und Karten, nur bei getrennten Profilen) → „Koppeln mit …“ /
  „Kopplung lösen“. Gespeichert pro Instanz als `default_coupling` in `.anvil.ini` (gilt nur, solange
  die Trennung an ist und das Profil existiert: `_coupled_profile()`). Ist Default ausgewählt, zeigt
  das Spiel-Panel auf das gekoppelte Profil: `set_instance_path(…, profile_name=_deploy_profile_name(…))`
  an allen Stellen (Instanz laden, Profilwechsel, Umbenennen, Sicherung zurückspielen), daher rollt
  jeder Weg (Start, Werkzeuge, REDmod, Dauer-Deploy) dessen Mods und Reihenfolge aus. Spiel-Einstellungen
  (`profile_settings`) tauschen über `_deploy_profile_path(…)` mit dem gekoppelten Profil und werden
  nach dem Spiel dort gespeichert. Koppeln/Lösen in Default räumt sofort auf und tauscht die
  Einstellungen (`_apply_deploy_profile`); während das Spiel läuft, wird es abgelehnt. Anzeige: „→ Profil“
  an Default (`#profileCoupling`, grün `{{ok}}`, lange Namen mit „…“ gekürzt, voller Name im Tooltip).
  Der Start-Knopf heißt immer „Check-in“ (`game_panel.check_in`); das gekoppelte Profil steht nur im
  Tooltip (`set_start_target`; Tooltip = Programm + volles Profil, `_update_start_tooltip`). Bei
  getrennten Profilen trägt die Default-Karte kein „AKTIV“ (`ProfileCard.hide_badge`) – Default wird
  dann nie selbst gespielt.
  Umbenennen nimmt die Kopplung mit, Löschen löst sie (und räumt das Spiel auf, wenn Default gerade
  darauf zeigte; solange das Spiel läuft, wird dieses Löschen abgelehnt). Ein Profil, das neu angelegt
  oder umbenannt wird, erbt eine verwaiste Kopplung gleichen Namens nicht (`_coupling_profile_deleted`).
  Der Plugins-Reiter zeigt in gekoppeltem Default die `plugins.txt` des gekoppelten Profils – Änderungen
  landen dort. Trennung aus/an in Default: `_coupling_after_separation` räumt das Spiel immer auf und
  zieht nach (auch ohne Kopplung: an → die Sammlung kommt raus, aus → Default geht mit Dauer-Deploy raus).
  Gelesen wird die Instanz über `_current_instance_path.name` (`_coupling_data`, ebenso
  `_separation_on`), nicht über `.current` – das schreibt `switch_instance` erst nach dem Laden. Der
  Abbau einer Instanz setzt die Anzeige zurück (BG3 und „kein Spiel“ setzen sie sonst nie neu).
  Sicherung: `.anvil.ini` ist nicht in der ZIP (7b) – die Kopplung bleibt beim Zurückspielen, wie sie
  ist (wie `separate_profiles`).
- **Fenster „Default für neues Profil“** (seit 11.12.2026, `anvil/core/default_intro.py`,
  `anvil/dialogs/default_intro_dialog.py`, Aufruf `_default_intro()` in `_set_coupling`): beim ersten
  „Koppeln mit …“ eines Profils. Vorlage-Auswahl („So wie jetzt“ steht immer oben – unverändert
  übernommen schreibt es nichts (`unchanged()`), die Hälfte-Regel unten würde sonst Einträge umbauen –, dann jedes andere Profil, „Nichts“) setzt die Haken im Baum (Trenner → Unter-Trenner → Mods,
  Qt-Tristate). In Default ausgeschaltete Mods stehen nicht im Baum (sie kämen ohnehin nicht; ein Eintrag
  ohne Schalter nähme dem Trenner seinen) und ihre Einträge bleiben, wie sie sind. „Übernehmen“ sichert
  `shared_mods.json`, `active_mods.json` und `modlist.txt` des Profils
  (`<Datei>.vor-default-fenster-<Profil>-<Datum>`); scheitert das, wird gar nicht gekoppelt
  (`_set_coupling` gibt False zurück, ein Spielstart aus der Sammlung bleibt gesperrt). Leere Trenner
  anderer Profile zeigt das Fenster nicht, ebenso keinen Unter-Trenner, unter dem in Default alles aus
  ist (er zählt auch bei der Hälfte-Regel nicht mit). Neue Profile trägt `mark_fresh` nur ein, wenn
  `shared_mods.json` fehlt oder lesbar ist – eine kaputte Datei bleibt unangetastet. Dann schreibt
  `apply_choice()`: das Profil fliegt aus allen Teil-Einträgen, dann pro Trenner-Block: ist mindestens die
  Hälfte an, wird der Trenner geteilt und der Rest bekommt eine Ausnahme, sonst jede Mod einzeln. Ein
  Trenner eines anderen Profils (getrennte Profile) beendet den Block davor, seine Mods werden einzeln
  geteilt. Danach `_sync_shared_mods()` + `_refresh_shared_view()`, damit ein offenes Profil das neue
  An/Aus zeigt. „Abbrechen“ ändert nichts. Welche Profile das Fenster bekommen, steht in
  `SharedMods.fresh` (Datei `shared_mods.json`, Schlüssel `fresh`): `_on_profile_created` trägt ein neu
  angelegtes Profil ein (`mark_fresh`, nicht im BG3-Zweig), Übernehmen und Abbrechen nehmen es heraus,
  `rename_profile`/`remove_profile` ziehen nach. Profile, die es vor dieser Funktion schon gab, stehen nie
  darin – sie bekommen das Fenster nicht, egal ob es die Datei schon gibt.
  **Gleiche Reihenfolge** (seit 05.12.2026, `shared_mods.align_order()`/`align_blocks()`): Default und das
  gekoppelte Profil haben für alles aus Default Geteilte dieselbe Reihenfolge, egal wo geschoben wird.
  Jeder Abgleich (`_sync_all_profiles` → `_align_coupled`) und das Koppeln (vor dem Ausrollen) richten das
  gekoppelte Profil nach Default; ein Zug im gekoppelten Profil zieht vorher Default nach
  (`_follow_shared_order` in `_on_mods_reordered`, vor `_sync_shared_mods` – sonst holte der Abgleich ihn
  zurück). `align_blocks`: Von den Blöcken der geteilten Trenner bleiben so viele wie möglich stehen
  (`_kept_blocks`: längste Folge, die schon wie in der Quelle steht; bei Gleichstand die oberen); die
  übrigen kommen direkt hinter den Block, der in der Quelle über ihnen steht (ohne solchen vor den
  ersten geteilten Block) – sonst schöbe ein neu geteilter Trenner, der noch ganz unten steht, einen
  alten Block unter die eigenen Mods. Alle anderen
  Blöcke (eigene Trenner des Profils, unsichtbare) bleiben stehen. Doppelte Namen in einer der Listen: kein
  Abgleich. Eine Mod wechselt den Trenner (dort direkt über die nächste geteilte Mod darunter) nur, wenn
  alter **und** neuer Trenner geteilt sind (gibt es in beiden Profilen) – dann landen ihre Dateien am
  selben Ort wie in der Quelle; steht sie unter einem eigenen Trenner, bleibt sie dort (sonst holte der
  Abgleich den Zug zurück). Innerhalb eines Trenners rücken die gemeinsamen Mods auf ihre Plätze
  (`follow_order`), eigene Mods des Profils rühren sich nicht. Beim ersten Ausrichten und beim Koppeln legt
  `align_order` vorher `modlist.txt.vor-angleichen-<Datum>` ab (`has_align_backup`), nicht bei jedem Zug.
  Ändert der Abgleich das gekoppelte Profil von selbst, steht das in der Log-Leiste (`log.order_aligned`,
  `log.order_aligned_backup`) – sonst wundert man sich, warum plötzlich eine andere Mod gewinnt. Andere
  Profile, in die geteilt ist, ziehen nur die verschobenen Mods neben denselben Nachbarn wie in Default
  (`follow_moved`, unter ihrem Trenner) – nach einem Zug in Default und nach einem Zug im gekoppelten
  Profil (dann hat Default ihn übernommen). Auch zwischen Default und dem gekoppelten Profil geht ein Zug
  zuerst über `follow_moved` (nur die gezogene Mod rückt, keine andere rutscht an einer eigenen Mod
  vorbei); `align_order` richtet danach nur noch aus, was davor schon abwich.
- Lädt Anvil dieselbe Instanz neu (z. B. nach OK in den Einstellungen), bleibt „Mods dauerhaft im Spielordner lassen“ an (`_teardown_current_instance(next_instance=…)`), und `switch_instance` rollt danach wieder aus.
- **Eine Mod in mehreren Profilen** (seit 06.12.2026, nur Spiele mit `GameModsInSeveralProfiles = True`
  im Plugin – heute nur Cyberpunk; Fenster-Teil `anvil/_mainwindow/multi_profile.py`). Kopf-, Augen- oder
  Refit-Mods braucht man in mehreren Body-Profilen, jeweils mit eigener Priorität. Default bleibt dabei,
  wie es ist: dort weder Spalte noch Rechtsklick, Teilen unverändert.
  - Datei: `owners` behält **einen** Besitzer je Mod; neu `"also": {"Mod": ["EBB"]}` = weitere Profile.
    `load_also()` filtert auf Mods mit Besitzer, vorhandene Nicht-Default-Profile, ohne den Besitzer selbst.
    Alte Dateien ohne `also` bleiben gültig. `profiles_of()` / `owns()` sind die Abfragen; `visible_names`,
    `enforce_owners`, `_split_owned`, `_move_entries` und die Collections-Auswahl nutzen `owns()`.
  - In jedem dieser Profile ist die Mod eine normale eigene Mod: eigener Platz in dessen `modlist.txt`,
    eigener Schalter in dessen `active_mods.json`, nicht eingefärbt.
  - Rechtsklick „Auch in Profil nutzen …“ (`_ctx_also_in_profiles`, Dialog = `ShareProfilesDialog` mit eigenen
    Texten; nur eigene Mods, keine Trenner/Frameworks/Geteiltes, nur wenn es ein weiteres Profil gibt) →
    `set_profiles()`. Abgewählt: dort aus; fällt der Besitzer weg, übernimmt ein anderes Profil. Neu dazu:
    `_place_in_profile` reiht sie per `place_like` an dieselbe Stelle wie hier (Nachbarn und Trenner, die
    das Zielprofil hat) und schaltet sie an, wenn sie hier an ist.
  - Spalte „Auch in“ (`COL_ALSO_IN`, `_mark_also_rows`): andere Profile mit dem Platz dort, gezählt wie
    die Prioritäts-Spalte (nur vorhandene Mods, jede einmal), grau = dort aus, Tooltip je Profil.
  - Löschen: liegt sie noch in anderen Profilen, nur `remove_from_profile()` (Ordner bleibt, das Fenster
    sagt es); erst das letzte Profil löscht den Ordner.
  - „In Profil verschieben“: wandert nur aus **diesem** Profil (`move()`); liegt sie im Ziel schon, bleibt
    sie dort an ihrem Platz (war sie hier an, ist sie es dort auch) – auch, wenn sie mit ihrem Trenner
    kommt. Nach Default erst, wenn sie nur noch in einem Profil liegt – sonst Hinweis
    `toast.multi_not_to_default` (auch für Mods unter einem verschobenen Trenner).
  - Mod umbenennen/löschen, Profil umbenennen/löschen ziehen `also` mit (beim Löschen des Besitzers wird
    das erste weitere Profil Besitzer, das es noch gibt). `auto_sort()` (Trennung aus/an, Sicherung
    zurückgespielt) behält Besitzer und `also`, solange die Mod nur in diesen Profilen an ist; bekommt sie
    einen neuen Besitzer, ist sie wieder eine Mod in einem Profil. `forget_known()` lässt `also` stehen.
  - Kein Spiel / Speicher nicht erreichbar: Spalte aus (`set_also_in_available(False)` in `instances.py`; ein fehlender Download-Ordner allein sperrt nicht, siehe 8b „Ordner fehlt“).
- **Installieren einer Mod, die schon in einem anderen Profil liegt** (seit 09.12.2026, bei getrennten
  Profilen, alle Spiele): Statt „Mod existiert schon“ (`QueryOverwriteDialog`) kommt
  `OtherProfileModDialog` (`anvil/dialogs/other_profile_mod_dialog.py`), wenn `_other_profiles_of()` sie in
  anderen Profilen findet (nicht im aktuellen, nicht in Default) – auch nach „Alle ersetzen“. Zeigt die
  Profile und zwei Versionen: installiert = aus dem `installationFile` der `meta.ini`, sonst deren `version`;
  diese Datei = aus dem Archivnamen, sonst `.meta` (die `.meta` trägt die Version der Mod-Seite, 10.22).
  Bei `_multi_profile_on()` dazu ein Schalter je Profil (ohne Default; dieselben Schalter wie bei „Auch in
  Profil nutzen …“ – Liste und Sperrregel bewusst im eigenen Fenster nachgebaut statt
  `ShareProfilesDialog` umzubauen): wo sie liegt an und fest, dieses Profil an, die anderen aus.
  Knöpfe mit Mehrfach-Profil: „In den gewählten Profilen nutzen“ (Dateien bleiben – die entpackte Kopie
  wird verworfen, ebenso eine FOMOD-Wahl; Kategorie und Nexus-Angaben bleiben, `nur_eintragen` in
  `install.py`; grau, solange kein neues Profil gewählt ist), „Ersetzen und …“, „Zusammenführen und …“
  (Dateien einmischen), „Als eigene Mod mit neuem Namen“ (zurück zum Namensfenster), Abbrechen. Ohne
  Mehrfach-Profil: „Ersetzen“, „Zusammenführen“, „Als eigene Mod mit neuem Namen“, Abbrechen (Mod bleibt
  in den anderen Profilen). Ersetzen behält wie „Alle ersetzen“ Kategorie, Notizen, Farbe der alten
  `meta.ini`. Empfohlen: neuere Datei → Ersetzen, sonst „nutzen“ bzw. neuer Name. Erst nach gelungener
  Installation fügt `_also_here()` die gewählten Profile per `set_profiles()` dazu; ist dieses Profil
  dabei, kommt der Name aus seiner Reihenfolge und wird wie eine neue Mod eingereiht (Zielzeile oder
  Auffang-Trenner). Danach setzt `_also_place_others()` ihn in den anderen neu gewählten Profilen per
  `_place_in_profile(…, source=…)` ein – Quelle ist die Reihenfolge hier, ohne dieses Profil die des
  Besitzers; fremde Trenner zählen dort nicht. Überall aus wie jede neue Mod. Ersetzen und Zusammenführen
  gelten für alle Profile (derselbe Ordner) – das Fenster sagt es.
- **Installieren einer Default-Mod, die hier nicht zu sehen ist** (seit 17.12.2026, getrennte Profile, alle
  Spiele außer BG3): `_hidden_default_mod()` – gehört Default (nicht in `owners`), steht in `_shared_order()`
  (keine Frameworks) und fehlt in `shared_names()` dieses Profils. Dann dasselbe `OtherProfileModDialog` mit
  `default_note` (Grund) statt `QueryOverwriteDialog`, auch nach „Alle ersetzen“ (`_lies_elsewhere()`).
  „Liegt in“: Default und die Profile, in denen sie gerade zu sehen ist (Ersetzen trifft sie mit).
  In Default an, hier nur nicht freigegeben: ein Schalter „Aus Default freigeben: dieses Profil“ und die
  Knöpfe „In diesem Profil freigeben (Dateien bleiben)“, „Ersetzen und …“, „Zusammenführen und …“, „Als
  eigene Mod mit neuem Namen …“, Abbrechen. Nach gelungener Installation gibt `_also_here()` →
  `_release_from_default()` sie per `shared_take_out.put_back()` frei, dann `_sync_all_profiles()` – sie
  kommt hier an und wird eingeschaltet; Besitzer bleibt Default. Ihren Platz gibt die Teilen-Regel
  (`_move_to_bottom`, neben ihren Nachbarn aus Default), nicht Zielzeile oder Auffang-Trenner.
  Eine Übersetzung folgt ihrer Haupt-Mod (`_release_root()`): Ist die Haupt-Mod hier nicht da, wird sie mit
  allen ihren Übersetzungen freigegeben (das Fenster sagt, welche Haupt-Mod mitkommt); ist sie schon da,
  kommt nur die installierte Übersetzung zurück (ihre Ausnahme für dieses Profil fällt weg) – andere, hier
  absichtlich herausgenommene bleiben draußen. Gehört die Haupt-Mod einem Profil, bleibt es beim alten
  Fenster. Die Log-Zeile kommt nur, wenn die Mod danach wirklich hier ankommt. Körper-Sperre
  (`_body_family_blocked`) schon vor dem Fenster: gesperrt → kein Schalter, Hinweis „Körper einer anderen
  Familie“; der Toast nach der Installation nennt nur, was gesperrt ist. Bei einer Übersetzung nennen die
  Hinweise ohne Freigabe zuerst ihre Haupt-Mod und meinen die Mod, die in Default aus ist (meist die Haupt-Mod).
  In Default aus (Hauptschalter, Marc 17.12.: nur Hinweis): kein Schalter, nur Ersetzen/Zusammenführen/neuer
  Name; der Hinweis nennt die Profile, in die sie mit dem Einschalten in Default käme – oder, ist dieses
  Profil nicht freigegeben, den Weg über Rechtsklick in Default → „In Profilen aktivieren …“. An Default
  und anderen Profilen ändert das Fenster nichts.

---

## 6e. ReShade (`anvil/core/reshade_manager.py`, `reshade_shaders.py`, seit 01.12.2026)

- **Setup statt DLL:** Der Assistent (`dialogs/reshade_wizard.py`) nimmt die `ReShade_Setup_….exe` von
  reshade.me. Sie trägt ein ZIP mit `ReShade64.dll`/`ReShade32.dll`; `extract_setup_dll()` holt die
  passende heraus (Bits aus dem PE-Kopf der Spiel-Exe, `exe_bits()`), die `.exe` wird nie ausgeführt.
  Ziel wie bisher `API_DLL_MAP` neben der Spiel-Exe (Cyberpunk: `bin/x64/dxgi.dll`).
- **`ReShade.ini`:** alle Zugriffe mit `optionxform = str` und ohne Interpolation (ReShades Schlüssel-
  Schreibweise, Backslash-Pfade). `EffectSearchPaths`/`TextureSearchPaths` zeigen auf
  `.\reshade-shaders\Shaders\**` bzw. `Textures\**`.
- **Shader** (`reshade_shaders.py`, Reiter „Shader“ in `dialogs/_reshade_shader_page.py`): dieselbe
  `EffectPackages.ini` wie der offizielle Installer (GitHub `crosire/reshade-shaders`, Zweig `list`;
  Zwischenspeicher `<Basis>/cache/reshade-EffectPackages.ini` für ohne Netz). Ein Paket = GitHub-ZIP;
  `Shaders/`/`Textures/` (irgendwo im Archiv) kommen an `InstallPath`/`TextureInstallPath`, nur unterhalb
  von `reshade-shaders/`; `DenyEffectFiles` bleiben draußen. Zustand je Spiel in
  `reshade-shaders/.anvil-shader-packages.json` (Commit aus dem ZIP-Kommentar, je Datei ein SHA-1, atomar
  geschrieben). Entpackt wird erst in `reshade-shaders/.anvil-tmp-*`, bei Fehlern bleibt nichts liegen; Ziel nur
  innerhalb des eigenen Paketordners (kein `..`, nicht die Zustandsdatei), Grenzen 100 MB Download / 1 GB entpackt.
  Fremde Dateien (keinem Paket zugeordnet) werden vor dem Überschreiben als `*.anvil-user` gesichert und beim
  Entfernen zurückgelegt; gelöscht wird nur, was kein anderes Paket mitbringt und noch den gemerkten SHA-1 hat.
  Deinstallieren von ReShade räumt alles davon weg (`wipe`). Eine Arbeit je Spielordner (`busy()` über alle
  offenen/geschlossenen Assistenten, Sperre je Ordner im Kern).
- **Updates:** `check_updates()` holt den neuesten Commit des Zweigs über Gits `info/refs` (nicht unter dem
  API-Limit) und liefert `(neuer, ohne_antwort)` — ohne Antwort heißt nie „aktuell“. Im Assistenten per Knopf; beim Start höchstens einmal am Tag
  (`_check_shader_updates_daily` in `_mainwindow/tools.py`, QSettings `reshade/<Instanz>/last_shader_check`,
  erst nach einer Antwort gesetzt), Neues meldet die Glocke.
- **`ReShade.ini` früherer Fassungen** (Schlüssel klein) gleicht `_ini_angleichen()` beim Lesen an; eigene
  Suchpfade bleiben, unserer wird nur angehängt. `PresetPath` wird als Windows-Pfad gelesen (`PureWindowsPath`).
  Ist `dxgi.dll` ein Link einer Mod, wird er erst entfernt, nicht durchschrieben.
- **Shader-Reiter:** Knöpfe „Alle“/„Keine“ (Pflichtpakete bleiben). Werden beim Installieren Pakete abgewählt,
  fragt Anvil vorher nach. Beschreibung je Paket als zweite Zeile (Delegate `_ZweiZeilen`), übersetzt in der
  Locale-Sektion `reshade_packages`, Schlüssel = `package_key(PackageName)` (klein, alles außer a–z/0–9 → `_`).
  Pakete, die neu in der Liste auftauchen, zeigen den englischen Text aus der Liste.
- **Viele Shader, schneller Start:** `[GENERAL] SkipLoadingDisabledEffects=1` (ReShade lädt nur eingeschaltete
  Effekte); nur gesetzt, wenn der Schlüssel fehlt.
- **Proton:** Spiele über `steam -applaunch` bekommen keine Umgebung von Anvil → der Assistent zeigt
  `WINEDLLOVERRIDES="<dll>=n,b" %command%` zum Kopieren in Steams Startoptionen.

## 6f. Crash-Helper (`anvil/core/crash/`, seit 11.12.2026, nur Cyberpunk 2077)

Eigenes Fenster (☰ bzw. Werkzeuge → „Crash-Helper …“), nur sichtbar, wenn das Plugin
`GameShortName == "cyberpunk2077"` hat und die Speicherorte der Instanz erreichbar sind (außer dem Download-Ordner)
(`_crash_help_update_action(available=False)`; ohne geladene Mod-Liste gibt es weder Fenster noch Auswertung). Liest nur – geschaltet wird nur beim Halbieren und über die Knöpfe der Frühwarnung und des Reihenfolge-Checks, verschoben nur über „Richtig sortieren“ (immer mit Rückfrage und Sicherung).

- **Kern** `anvil/core/crash/` (ohne Qt): `model` (Datenklassen: Sitzung, Berichte, Urteil …), `logs` (Zeitstempel, reine Uhrzeiten werden vom
  Datei-Zeitpunkt rückwärts datiert), `reports` (Absturzbericht des Spiels aus
  `<Prefix>/drive_c/users/<Benutzer>/AppData/Local/REDEngine/ReportQueue` (jeder Benutzer, `steamuser`
  zuerst – Heroic/Lutris nehmen den Linux-Namen), Berichte von Advanced
  Crash Reporter), `minidump` (Ausnahme, Module, Stapel), `archive` (Sichern), `sessions` (Laden),
  `locate` (Datei/Log → Mod; bekannte Framework-DLLs als Rückfall), `knowledge` (eigene
  Erklärtexte je Meldungsart), `analysis` (Urteil, Beweise, Gesundheit, Voraussetzungen, Markierungen),
  `bisect` (Halbieren, reiner Zustand), `vram` (AMD über sysfs, NVIDIA über `nvidia-smi`),
  `inventory` (Liste von Advanced Crash Reporter: Kommt jede Mod im Spiel an?), `cracks` (Frühwarnung),
  `scripts` (redscript gescheitert: Schuldige und fehlende Module),
  `order_rules` + `order_check` (Reihenfolge-Check, siehe unten).
- **Reihenfolge-Check** (`order_check`, seit 12.12.2026): prüft die eingeschalteten Mods des **offenen** Profils
  (Mod-Liste des Hauptfensters, oben = gewinnt; Frameworks nicht) anhand der Prüfsummen ihrer Archive aus dem
  Mod-Index (`ModIndex.get_archives`). Gewinner je Spieldatei wie beim Ausrollen nachgerechnet: Archive in
  `archive/pc/mod` bekommen den Zähler `<Platz>_<Name>` (oberste Mod = kleinste Zahl, Breite wie `deploy.py`),
  Mods mit „Dateinamen nicht ändern“ behalten ihren Namen, das alphabetisch erste Archiv gewinnt; REDmod-Archive
  (`mods/…`, `archives/…`) laden danach, Plugin-Archive (`red4ext/`, `r6/`, `bin/`) zählen nicht; gleichnamige
  Archive: die obere Mod allein (`_drop_superseded_numbered`; bei „Dateinamen nicht ändern“ ersetzt der Link
  der oberen den der unteren, Schreibweise egal). Wichtige Dateien (Rumpf, Kopf, Augen, Füße) an der
  FNV-1a-64-Prüfsumme ihres Pfads (`order_rules.KEY_FILES`; Rumpf/Kopf/Augen weiblich aus dem Cheat-Sheet des Modding-Wikis; Absatz-Füße `cs_heel`, die beiden `.app`-Dateien und die männlichen Augen im echten Mod-Index gefunden; die Prüfsumme am echten Archiv nachgemessen. Männlicher Rumpf und Kopf stehen im Cheat-Sheet, kommen in Marcs Mods aber nicht vor – ungeprüft; männliche Form-Dateien ohne Beleg sind nicht drin). Geprüft werden nur Mods, die im Archiv-Ordner des Spiels landen – nicht unter Trennern mit eigenem Zielordner; der Platz (`OrderMod.pos`) zählt aber wie beim Ausrollen jeden eingeschalteten Eintrag von `_current_mod_entries` mit, auch Trenner, Presets und diese Mods (fremde Einträge und Frameworks nicht). Namen werden für die Muster mit `_` als Leerzeichen gelesen (`OrderMod.words`). Funde
  (`model.OrderFinding`, Gruppe `order` | `too_many` | `hint`): zu viel = dieselbe Mod unter zwei Namen,
  genau gleiche Dateien, Varianten einer Nexus-Nummer (mind. halbe Überschneidung der kleineren), zwei Körper
  (Rumpf-Lieferanten; nur bekannte Paare und Nebendateien derselben Nexus-Nummer zählen nicht – ein „Replacer“
  im Namen ist oft der Körper selbst), Fuß-Mod mit einem Körper, der dieselbe Fuß-Datei liefert, bzw. zwei
  Fuß-Mods (verschiedene Nexus-Nummern oder gemeinsame Dateien – FemV und MascV derselben Mod gehören zusammen), Mod komplett verdeckt (nicht, wenn die obere ihr Patch ist; „nach oben“ nur nach einem Probelauf `_pushes_back`: Will danach eine Regel
  die obere wieder oben oder ist sie danach selbst verdeckt – Augen-Datei unter Unique Eyes, Form-Datei unter dem Körper –,
  gibt es nur „ausschalten“; verliert die Mod wegen festem Archivnamen oder an ein gleichnamiges Archiv
  (`_Board.same_name`), erklärt der Text, warum der Platz nicht hilft. Die Reihenfolge-Regeln melden bei gleichnamigen
  Archiven nichts; ändert ein Zug sonst nichts an den verlorenen Dateien (fester Archivname, REDmod –
  `_no_effect` rechnet ihn durch) oder steht die Mod schon oben und verliert trotzdem, bleibt der Fund ohne Knopf
  mit `crash.order.fix_names` bzw. bei REDmod `crash.order.fix_redmod`);
  bei zwei Körpern bleibt der, der Modell **und** Form liefert;
  Reihenfolge = Patch/Zusatz/Ersatzteil (Wörter in `PATCH_WORDS` oder Nebendatei kleiner als die Hauptdatei
  derselben Nexus-Nummer) unter dem Original, bekannte Paare mit Quelle (`KNOWN_PAIRS`: Wimpern vor Unique Eyes,
  Selentia vor VTK, Big/Small vor VTK-Körper), fremde Augen-Datei schlägt Unique Eyes, Modell und Form von zwei
  Mods; Hinweis = Kleidung für eine andere Körper-Familie (nur Namen, nur wenn ein Körper-Mod erkannt ist,
  „Vanilla“ zählt bei anderen Körpern nicht), Eye Depth Fix ab 2.5. Jede Regel aus
  `docs/workflow/recherche-mod-reihenfolge-regeln.md`, unsichere bewusst nicht. Bewusst nicht gebaut: übrig
  gebliebene `.xl` ohne Archiv (viele gewollte Mods sind nur eine `.xl` – lauter Fehlalarme), Haut-Texturen vor dem
  Körper (R41; der Index kennt nur Prüfsummen, keine Ordner) und „Füße-Gewinner ≠ Körper“ (R33, nur abgeleitet). Läuft im selben `QThread` wie die
  Auswertung (`_ScanInput.order_mods` auf dem UI-Faden gesammelt, `order_check.run` liest Nexus-Nummer und
  `fileCategory` aus der meta.ini) → `Result.order`; ein Sammelpunkt in der Gesundheit (`target="order"`).
  „Richtig sortieren“ (`CrashHelpProvider.move_mods` → `_crash_help_move`, Mixin `crash_order.py`): nur bei
  geschlossenem Spiel, nicht im gekoppelten Default, nicht beim Halbieren, nicht bei anders sortierter Liste,
  eine Sicherung, dann je Mod `_move_single_row` direkt über die andere (Trenner-Kinderzahlen wie beim Ziehen,
  Ketten in mehreren Durchgängen) → `mods_reordered` speichert. Übersprungen (mit Meldung, der Rest wird
  trotzdem sortiert): aus Default Geteiltes außerhalb von Default und Mods in Gruppen (beim Ziehen geht eine
  Gruppe als Block, einzeln würde sie zerfallen). Verlässt die Mod dabei ihren Trenner, sagt die Karte es vorher.
  Nicht gesehen: von Hand in den Spielordner gelegte Archive (fremde Einträge, nicht im Mod-Index). Ausschalten über die Knöpfe `off:` wie
  bei der Frühwarnung. Glocke einmal je neuem Fund (`.crash_help/order_seen.json`, Schlüssel Regel + Mods); was
  das offene Fenster zeigt, gilt als gesehen.
- **Stören sich** (Gruppe `same_job`, seit 18.12.2026): `overlap_scan` liest je Mod, was sie *ersetzt* –
  TweakXL-Werte ohne `!append` & Co. (auch flache Listen), `@replaceMethod`/`@replaceGlobal` in `.reds`,
  `TweakDB:SetFlat` in CET-Lua (Muster `"A." .. name .. ".b"` nur mit Namen aus Listen derselben Datei; Tabellen-
  Schlüssel, wenn per Variable geschrieben), `[Abschnitt] Schlüssel` aus `engine/config/**.ini` (ohne Dateiname,
  das Spiel liest alle zusammen); Kommentare zählen nicht. Zwischenspeicher `overlap_cache.json` je Mod mit
  Signatur aus Pfad/Größe/Zeit, gelöschte Mods fliegen raus. `superseded` fragt die öffentliche Nexus-GraphQL
  (ohne Schlüssel, 50 Mods je Abfrage, höchstens 10 je Auswertung) nach Beschreibung + Voraussetzungen, merkt
  „ersetzt durch“, „verträgt sich nicht“ (ohne Verneinung) und Voraussetzungen je Mod-Version, höchstens 7 Tage
  (`nexus_replaced.json`). `overlap.check` → `same_spot` (gleiche Stelle, rot bei gleicher Funktion),
  `replaced_by`, `incompatible`, `same_slot` (Cyberware-Platz: eine Mod nimmt ihn per eigenem
  `EquipmentArea.<Name>` mit `enumName: XxxCW` – Raven Gemini 3 auf `FaceCW` –, eine andere legt eigene Teile darauf,
  `equipArea: EquipmentArea.XxxCW` bzw. Lua `area = "XxxCW"`/`SetFlat(….equipArea, …)`; `Touch.claims/uses`,
  Herkunft in `slot_records` („Platz|Record“) und `slot_lua` („Platz|Datei“). Ein Patch hebt das auf, wenn er
  `<Record>.equipArea` jedes Teils neu setzt und jede Lua-Datei mit dem Platz unter gleichem Pfad weiter oben
  ersetzt und das Teil dabei nicht auf demselben Platz lässt (`_still_uses`, Übersetzungen zählen nie); der Patch selbst ist dann auch kein `same_spot` mit dem Original (`_slot_fix_keys`)), `same_topic` (Hinweis: Fahren,
  Ripperdoc-Läden, Preise, Verkehr). `overlap.PAIR_KINDS` = Paar-Arten mit „Getrennt testen“ und „Ist gewollt“. Nie ein Fund:
  Übersetzungen, Voraussetzungen (Nexus), gleiche Nexus-Mod, Zusatz mit dem Namen der Haupt-Mod (mehrere Wörter
  oder am Anfang) und Paare aus `overlap_ok.json` („Ist gewollt“, Schlüssel Art + Mods). Fehler darin kosten
  nie die übrige Auswertung (`overlap.run` fängt alles). „Getrennt testen“ = Halbieren mit `only=[a, b]`.
  Mods unter Trennern mit eigenem Zielordner fehlen wie beim Reihenfolge-Check (landen nicht im Spiel).
  Beim Installieren (`_crash_overlap_after_install`): die eingeschalteten Mods aus dem Zwischenspeicher, die neue
  per `touches` mit Signatur-Prüfung; Glocke ohne Klick-Ziel (die neue Mod ist noch aus). Fehlen eingeschaltete Mods
  im Speicher (nie ausgewertet, neues Profil, neue `_VERSION`), füllt `_crash_overlap_fill` ihn in einem
  Hintergrund-Thread (`touches` mit Abbruch beim Instanzwechsel), eine `QTimer`-Uhr wartet darauf und holt die
  Prüfung einmal nach. Beim Einschalten (`_after_own_toggle` → `_crash_overlap_after_toggle`, höchstens
  10 Mods auf einmal) dieselbe Prüfung, auch die neuen untereinander; Glocke mit Klick zur Seite „Reihenfolge“,
  jedes Paar einmal je Sitzung, und in `order_seen.json` vermerkt (die nächste Auswertung klingelt nicht noch
  einmal). Ein Lua-Patch zählt hier nur mit Listenplatz über dem Original (`against(..., pos)`).
- **Frühwarnung** (`cracks`): Ein „Riss“ ist eine Meldungsart aus `knowledge` bei einer Mod in einem Spiel
  (Stärke je Regel in `cracks.LEVELS`; Grafiktreiber, Speicher u. Ä. sind keine Risse). Bei redscript kommt die
  Stufe aus dem Zeilenkopf `[ERROR - …]`/`[WARN - …]`, nie aus Wörtern im Text; `script_error` ist die letzte
  Regel in `knowledge.RULES` und trifft jede übrige Fehlerzeile (`Rule.errors_only` = nur Stufe „error“). Neu = fehlt im letzten sauberen Spiel davor, das Logs hat (Schlüssel
  Regel + Mod, ohne Mod die Zeile; Skript-Konflikte je Zeile). Ohne solches Spiel ist nichts neu
  (`Crack.compared = False`, eigene Texte `crash.health.crack_nobase.*`) – kein Verdacht, keine Glocke. Mod-Zuordnung wie
  sonst über `ModLocator` – unbekannt bleibt unbekannt (Knopf nur „Halbieren“). redscript-Meldungen stehen über
  mehrere Zeilen nach „At <Datei>:“; `logs.problem_lines` hängt sie an. Bei „overwrites a previous annotation“
  sucht `conflict_partner` in den `.reds` der eingeschalteten Mods dieselbe `@replaceMethod(Klasse)` + Funktion
  (nur für das gezeigte Spiel; je Auswertung gemerkt werden nur die Markierungen jeder Skriptdatei,
  `cracks._markers`, nicht ihr Text).
  Gezeigt in der Gesundheit (neue einzeln, höchstens 8, weitere neue als „N weitere neue Risse“; alte starke
  einzeln, höchstens 8; alles Übrige als „Dauerrauschen“), als Markierung „Riss“ auf der Mods-Seite (neue und
  starke) und im Urteil: Ein neuer starker Riss im Absturzspiel macht die Mod zum Verdächtigen, auch vor dem
  120-s-Fenster. Bei Abstürzen ohne Mod im Bericht (Art ENGINE/UNKNOWN, kein Hänger) lautet das Urteil
  `crash.verdict.crack`, und die Riss-Mod steht vorn.
  Vorschläge als `Finding.actions`: `off:<Mod>`, `on:<Mod>` (Voraussetzung laut gespeicherter Abfrage
  `nexus_requirements.load_cache`; nötig = Notiz mit „requir…“ ohne „optional“ – Autoren schreiben auch
  „Hard Requirement“, darum nicht `Requirement.required`; installiert, aber aus; nicht bei mehreren installierten Fassungen einer Nexus-Nummer; Knöpfe nur für schaltbare
  Mods der offenen Liste, nicht für aus Default Geteiltes und nur, wenn die Mod noch nicht so steht), `nexus:<modid>` (meta.ini), `requirements`, `bisect`. Schalten:
  `CrashHelpProvider.switch_mod` → `_crash_help_switch` (nicht bei laufendem Spiel, Halbieren, gekoppeltem
  Default, aus Default geteilter Mod; erst Sicherung). Glocke nach sauberem Spiel für einen neuen starken Riss (`Result.cracks`);
  ist redscript gescheitert, fallen dabei nur die `script_error`-Risse weg (sie stehen in der roten Meldung).
- **Kein Mod-Skript läuft** (`scripts`, seit 16.12.2026): Steht „REDScript compilation has failed“
  (`knowledge.SCRIPTS_FAILED`, Regel `scripts_failed` – absichtlich kein Riss) im Log, läuft in diesem Spiel kein
  einziges Mod-Skript. `logs.problem_lines` hängt die Liste „caused by mods listed below“ mit Zeilenumbruch an
  (Namen mit Bindestrich bleiben ganz) und erlaubt dafür 4000 statt 500 Zeichen. Folgezeilen von redscript werden
  nur ganz angehängt; was nicht mehr passt, fällt weg.
  `scripts.find` (`Analyzer.script_failure`, je Spiel gemerkt) gibt `model.ScriptFailure`: Schuldige als Anvil-Namen
  (`ModLocator.for_script`: Ordner unter `r6/scripts` oder `red4ext/plugins`, Datei; liegt ein Ordner in mehreren Mods,
  gehört er der eingeschalteten, dann dem Framework, dann keiner Übersetzung (`mod_translations.looks_like_translation`),
  dann der Mod mit mehr `.reds` – Übersetzungen legen ein, zwei
  Dateien in den Ordner ihrer Haupt-Mod; ein `ModLocator` aus einer Liste in dieser Reihenfolge; nennt eine
  Fehlerzeile eine genaue Datei, entscheidet diese vor dem Ordner – liegt sie in zwei eingeschalteten Mods, gehört
  sie der Übersetzung, denn deren Kopie steht darüber und landet im Spiel), und je fehlendem Modul
  („module 'X.Y' has no members or does not exist“) ein `MissingModule`: Wer liefert es? Gelesen wird der Kopf
  (`module …`) aller `.reds` der installierten Mods (`arrival_files`) und Frameworks (Analyzer-Parameter
  `fw_files`/`fw_folders`), nur wenn redscript scheiterte. Die Mods mit dem import liefern nie; wer genau das Modul
  deklariert, gewinnt vor bloß gleicher Wurzel (Zusätze schreiben oft `module EquipmentEx`), dann wer den Ordner
  `r6/scripts/<Wurzel>` hat, dann die meisten Dateien, dann dieselbe Rangfolge wie bei den Schuldigen.
  Zustand: nicht installiert / im gespielten Profil aus (`Session.active_mods`; ohne Startprotokoll das offene
  Profil, dann ohne Profilnamen) / Framework aus / an, fehlt aber (zu alt oder nicht angekommen).
  Gezeigt: rot ganz oben in der Gesundheit (`Analyzer.health` sortiert sie vor alle anderen, auch wenn es im Spiel
  davor schon so war), Knöpfe `on:` (nur Mods, Frameworks schaltet man im Framework-Bereich), `off:`/`nexus:` der
  Schuldigen; Voraussetzungen-Zeile „redscript“ mit Schuldigen; `Result.scripts` für die Glocke: Mixin
  `crash_scripts.py` meldet „error“ plus Einblendung (`Toast`, 8 s, Klick öffnet den Crash-Helper), nach jedem
  solchen Spiel. Gründe als `Text` in `scripts.reason(s)`, Namen über `scripts.names` (höchstens 8, dann „(+n)“);
  ein Tupel von `Text` in einem Platzhalter setzt `widgets.t` zeilenweise zusammen.
- **Sicherung** `<Instanz>/.crash_help/`: `sessions/<JJJJMMTT-hhmmss>/` mit `session.json`, `logs/`,
  `report/`, `acr/`, `mod-inventory.txt` (nur, wenn ACR sie beim Start dieser Sitzung schrieb: „Captured“
  zwischen Start − 30 s und Start + 300 s); dazu `settings.json`, `launches.json` (Start aus Anvil: Profil, aktive Mods,
  Grafikspeicher), `seen.json` (schon Gesichertes – Ausgedünntes kommt nicht wieder), `bisect.json`, `order_seen.json` (schon gemeldete Reihenfolge-Funde), `overlap_cache.json`, `overlap_ok.json`, `nexus_replaced.json` („Stören sich“).
  Eine Sitzung = ein RED4ext-Log; „sauber“ nur mit „RED4ext has been shut down“. Wachsende Logs
  (scripting.log, CET-Mods) als Auszug der Sitzungszeilen. Behalten: 30 Abstürze, 5 saubere.
  Berichte nennen ihren Prozessstart (Spiel: Name des Logs in `attch/`, ACR: „Generated“ minus
  „Process uptime“); sie gehören zu der Sitzung, die am nächsten daran startete (höchstens 30 s,
  gemessen 1–3 s; nach schnellem Neustart liegen zwei Spiele dicht beieinander) – nicht einfach
  bis zum nächsten RED4ext-Log, denn dazwischen können Logs fehlen (RED4ext hält nur wenige). Nur ohne
  Prozessstart zählt das Zeitfenster. Gesammelt wird bis zum letzten Lebenszeichen (RED4ext-Log, früh
  angelegte Logs, eigene Berichte, Zeilen der wachsenden Logs) + 120 s – spätestens kurz vor dem
  Prozessstart, den der Bericht eines anderen Spiels nennt; als Ende gilt das letzte Lebenszeichen.
  Lösch-Marker der Overlay-Schreibschicht (Gerätedateien 0/0 in `.overwrite`) verdecken die
  gleichnamigen Originale im Spielordner, wenn diese nicht jünger sind als der Marker. Spielberichte ohne Log und ACR-Berichte ohne Log, aber mit
  Prozessstart werden eigene Sitzungen („nur Bericht“, beide eines Prozesses in derselben; ein
  Spielbericht nur mit `.dmp` findet seinen ACR-Bericht über die gleiche Absturzzeit, ± 30 s). Ein Bericht zählt erst mit
  `.ready` (oder nach 120 s); später fertige Berichte werden nachgereicht. Läuft das Spiel
  (`_game_running` **oder** `_game_panel.is_game_running()`) oder wächst das neueste Log noch
  (< 60 s, ohne sauberes Ende), bleibt die neueste Sitzung offen – außer Anvil hat das Spielende selbst
  gemeldet (`game_ended`). Hänger-Berichte von ACR („STALLED“) bekommen ein eigenes Urteil.
- **Hauptfenster** `anvil/_mainwindow/crash_help.py`: Auswertung im `QThread`, immer nur eine
  (weitere warten in `_crash_queued`); Spielstart merkt Profil/Mods und startet die
  Grafikspeicher-Messung (nur mit „Grafikspeicher mitschreiben“, Vorgabe an). Spielende stoppt sie; nur wenn das Ende sicher ist, wird der Wert
  gemerkt und – bei „Logs nach jedem Spiel sichern“ – nach 20 s gesichert und ausgewertet
  (bei unklarem Ende wird die Messung verworfen). Neuer Absturz → Glocke
  (`_notification_center`, Klick öffnet das Fenster). Instanzwechsel/Beenden stoppen alles
  (`_crash_help_stop`); Neuladen derselben Instanz (Einstellungen, Design) lässt die Grafikspeicher-Messung weiterlaufen.
- **Ausschließen:** Gibt es mindestens 2 gesicherte saubere Sitzungen, ist jede Meldung Hintergrund,
  die in irgendeiner davon vorkommt (`analysis.py`, Vergleich ohne Zahlen/Adressen).
- **Kommt die Mod an?** ACR schreibt bei jedem Start `bin/x64/plugins/AdvancedCrashReporter/mod-inventory.txt`:
  je Mod-Ordner des Spiels die oberste Ebene (Abschnitt mit Endung in Klammern = nur solche Dateien direkt
  im Ordner). Verglichen wird mit den Mods, die laut `launches.json` beim Start an waren, und ihren Dateien
  aus dem Mod-Index (alle Mods des Mod-Ordners, ohne Frameworks). Übersprungen: Mods unter Trennern mit
  eigenem Zielordner im gespielten Profil (beim Start in `launches.json` → `own_target` gemerkt) und Mods,
  die nach dem Start installiert oder aktualisiert wurden. Den Zähler aus `pak_load_order_name`
  (`267_X.archive`) gibt es nur, wo das Spiel-Plugin nummeriert (`GamePakLoadOrderDirs`/`…Extensions`).
  Nicht von ACR gelistete Dateien und Ordner ohne Abschnitt werden nicht geprüft. Nur das letzte Spiel aus
  Anvil; je Mod ein Punkt in Gesundheit (höchstens 10, der Rest gesammelt – „mittel“ nur, wenn darunter eine ganz fehlende Mod ist) und die Markierung „nicht
  angekommen“ bzw. „teilweise angekommen“. Ordner, die ACR als „no mod files“ meldet, erscheinen als Reste –
  außer sie gehören einer beim Start eingeschalteten Mod (ACR zählt z. B. eine reine `.json` nicht mit).
  `session.json` → `inventory`: `ok` / `unreadable` (Datei dieser Sitzung, Aufbau unbekannt: ein
  Abschnittskopf passt nicht oder die angekündigte Zahl je Abschnitt stimmt nicht mit den gelesenen
  Einträgen überein → eigener Hinweis statt lauter falscher Treffer) / `none` (keine oder eine ältere Liste – Hinweis nur, wenn ACR installiert ist, meist im gespielten
  Profil aus) / `""` (schon von einem späteren Start überschrieben oder Lesen/Kopieren fehlgeschlagen); bei `""` oder fehlendem Feld (vor
  dieser Prüfung gesichert) wird nichts gesagt. Am 11.12. an echten Daten gemessen (Liste von 14:09, Profil
  Default): 0 Treffer, 2 nach dem Start installierte Mods übersprungen, 6 Reste – mit dem falschen
  Profil (ebb) verglichen wären es 54 Treffer gewesen.
- **Halbieren:** vorher eine normale Sicherung (`create_backup_zip`, erscheint in „Sicherung
  wiederherstellen“; wie dort höchstens 10). Profil umbenennen zieht den Stand mit, Profil löschen
  beendet ihn, Mod umbenennen trägt den neuen Namen ein, Mod löschen nimmt sie heraus
  (`_crash_help_profile_*`, `_crash_help_mod_renamed`, `_crash_help_mod_removed`). Schaltet über `_ctx_enable_selected`. Frameworks, aus Default geteilte und
  fremde Mods bleiben an; nur im Profil des Starts, nicht bei laufendem Spiel und nicht im gekoppelten
  Default (gespielt wird dort das gekoppelte Profil – `_deploy_profile_path`, auch für `launches.json`).
  Von Hand umgeschaltete Mods sperren die Antwort, bis „Wieder richtig schalten“ gedrückt ist; ebenso
  Verdächtige und festgehaltene Mods, die aus dem Profil genommen wurden (verschoben, „Auch in“ abgewählt) –
  bis sie wieder im Profil sind, sonst bleibt nur Beenden. Wird eine Verdächtige gelöscht und es bleibt keine
  geprüfte Ursache, zeigt die Seite „Kein Ergebnis“ statt eines Fundes.
  Beenden geht immer (auch wenn Default inzwischen gekoppelt wurde). „Sicherung wiederherstellen“
  beendet das Halbieren (`_crash_help_backup_restored`).
- **Fenster** `anvil/dialogs/crash_help_window.py` + `_crash_help_window/` (9 Seiten in 7 Dateien, „Reihenfolge“ in `page_order.py`:
  Voraussetzungen liegt in `page_health.py`, Bericht in `page_settings.py`); Größe an den Bildschirm angepasst;
  spricht nur mit `CrashHelpProvider`. Aussehen über `#crash…`-Selektoren im Template, neue Tokens
  `bad`, `ok_soft`, `warn_soft`, `bad_soft` (alle vier Designs). Log-Zeilen (`#crashEvidenceText`) und
  Bericht (`#crashReportText`) immer Monospace; Monospace als Zierde (Zahlen, T-Minus) nur in den eckigen Designs (Cyberpunk, Cyber-Red).
  Seitenleiste: Schrift Hellrot, der gewählte Eintrag eine rote Fläche mit schräger Ecke oben rechts –
  gezeichnet von `_NavRow`/`_NavText` (`nav_colors()`: aus `bad`/`bg` gerechnet; im hellen Design das
  normale Rot und weiße Schrift auf der Fläche; keine neuen Tokens). Knopf „Schließen“ in der Kopfleiste (niri hat keine Titelleiste).
  Filterknöpfe (`#crashChip`) immer gleich fett, sonst passt „Nur markierte“ gedrückt nicht in den Knopf.

## 6g. Kleiderschrank (`anvil/core/wardrobe.py`, `wardrobe_scan.py`, `wardrobe_kind.py`, `wardrobe_groups.py`, `wardrobe_addons.py`, seit 12.12.2026, nur Cyberpunk 2077)

> **Mit Haupt-Profil (6l, Cyberpunk mit getrennten Profilen)** gilt dieser Abschnitt nur noch zum Teil – siehe 6l.

Kleidung ist eine **Mod in mehreren Profilen** (6d, „Eine Mod in mehreren Profilen“): sie liegt in allen Profilen, deren Körper passt
(EBB, EBBP, EVE, Solo, Angel …), und steht dort nicht in der Mod-Liste, sondern nur im Bereich
„Kleiderschrank“. Die Körper-Mods bleiben in ihren Profilen – Anvil verschiebt keine Körper.

- **Nur bei getrennten Profilen (6d)** und mit der Einstellung „Kleiderschrank verwenden“
  (`.anvil.ini` `[General] use_wardrobe`, Vorgabe an; im Dialog nur bei Cyberpunk, nur wählbar mit
  „Profile trennen“). Sonst: kein Bereich, kein Menüpunkt, kein Abgleich – die Kleidung bleibt, wo sie
  liegt, und steht als normale Mods unter dem Trenner „Kleiderschrank“ in der Liste.
- **Ablage:** `.profiles/Default/wardrobe.json`
  `{"separator", "groups": [...], "mods": {Mod: Gruppe}, "pins": {Mod: {Profil: bool}}, "profile_bodies": {Profil: Kürzel},
  "choices": {Profil: {Körper-Mod: {Mod: bool}}}, "kinds": {Fach: Art}, "auto": [Mod], "origin": {Mod: Trennername},
  "addons": {Zusatz: Haupt-Mod}, "addon_none": [Mod]}`
  (`choices` siehe 6h, `kinds`/`auto`/`origin` siehe „Feste Fächer“, `addons`/`addon_none` siehe „Zusätze“).
  `mods` sagt, was im Kleiderschrank liegt; Gruppen (= Fächer) sind nur Überschriften im Bereich (leere fallen
  weg, außer feste Fächer).
  `pins` = „Trotzdem in diesem Profil“ / „Nicht in diesem Profil“. `profile_bodies` nur von Hand Gesetztes
  (`""` = kein Körper). Steht in der Sicherung (7b). Umbenennen/Löschen von Mods
  (`rename_mod_globally`/`remove_mod_globally` → `wardrobe.rename_mod`/`remove_mod`) und Profilen ziehen mit.
- **Eigener Trenner:** `<„Kleiderschrank“ in der Sprache>_separator` (besetzt → mit Zahl), angelegt beim
  ersten Hineinlegen, gehört Default, steht in `known` (sonst nimmt ihn das gewählte Profil), wird nie
  geteilt. In jeder Reihenfolge steht er mit der Kleidung als Block **ganz unten** (niedrigste Priorität;
  `normalize_order`, Reihenfolge nach Gruppen). Er und die Kleidung sind in allen Profilen ausgeblendet.
- **Beim Installieren** (seit 14.12.2026, `anvil/core/wardrobe_new.py`, `_mainwindow/wardrobe_install.py`):
  Nach dem Installieren (nur Ordner, die es vorher nicht gab – keine Updates, kein „Auch hier verwenden“;
  Nexus-Collections bewusst nicht, sie behalten ihren Trenner) prüft ein Hintergrund-Thread die neuen Mods in
  einem Durchgang (`check_new`: `scan_mods` mit WolvenKit, sonst Dateien/Namen; Ergebnis in der `meta.ini`;
  einsortiert wird nach der gemerkten Art wie beim Einsortieren, die Art aus `judge` ist nur der Vorschlag im Fenster). `judge` sagt je Mod: **keine Kleidung** (kein Archiv, Körper-Mod mit
  Rumpf-Datei, Übersetzung, nur Pfade unter `characters/common/` bzw. Kürzel `t0_/l0_/s0_/h0_`, auch mit
  Vorsilbe, keine Art) →
  bleibt still in der Liste; **sicher** (Archiv + Art aus `.yaml`/Mesh-Pfaden + Körper erkannt, keine
  Skripte) → hinein wie „Automatisch einsortieren“ und in jedem Profil mit passendem Körper **an**
  (`_wardrobe_put_in(…, switch_on=True)`: nach Sicherung und Spiel-Prüfung schaltet `_wardrobe_new_homes`
  Default-Mods in den passenden Profilen an, `_wardrobe_switch_on` sie im eigenen Profil); **fragen** (Art
  nur aus dem Namen, Skripte `.reds/.lua/.dll`, Körper unbekannt, nur Körperteile aber Kleidung in der
  `.yaml`, Körper nicht in den Dateien – nur aus Namen oder Spiel-Mesh geraten: Grund `body_name`, seit
  15.12.; sicher ist der Körper nur, wenn `bodies_from_meshes` ihn in Mesh-Pfaden findet) → Fenster „Neue
  Kleidung – wohin?“ (`dialogs/wardrobe_ask_dialog.py`): Fach oder „Keine Kleidung“; ist der Körper nicht
  von WolvenKit im Archiv gefunden, ein Körper-Knopf → `BodiesDialog` mit Schiebeschaltern (`switch_tree`
  aus `body_choice_dialog.py`), alle Körper (auch nicht installierte), mehrere an; der Vorschlag ist
  vorgewählt. Geändert → von Hand (`manual`); unverändert → bleibt, wie erkannt (wird weiter geprüft);
  alle abgewählt → unbekannt (`name` bzw. ohne WolvenKit `name_only` ohne Körper, Fach-Regel gilt). Bleibt er unbekannt, kommt sie nur ins
  gewählte bzw. gekoppelte Profil, in Default ohne Kopplung bleibt sie draußen, Warnung. **Abbrechen** (mit
  Rückfrage) = nicht installieren: `_wardrobe_new_cancel` entfernt die neuen Mods (`_delete_mod_folders`,
  alle Profile) – außer sie sind inzwischen in einem Profil an –, das Download-Archiv bleibt und wird wieder
  gezeigt (`download_meta.mark_not_installed`: `installed=false`, `removed` weg nur wo `installed=true` stand). Esc/Fenster-X/Beenden: bleiben in der Mod-Liste. Kommt später
  ein Körper in ein Profil, reicht der Abgleich (`targets`) die Kleidung dorthin weiter. Log je Mod mit Fach, danach
  Neu-Einsetzen. Läuft das Spiel, eine Installation oder ein modales Fenster, oder schlägt die Sicherung
  fehl, bleibt das Ergebnis liegen (Spielende, nächster Neuaufbau der Liste bzw. jede Sekunde neu; ein schon
  beantwortetes Fenster wird dann noch einmal gezeigt; passt nur kein
  Profil, bleibt es bei der Warnung); Instanzwechsel und
  Beenden verwerfen es. Sicherung beim Installieren höchstens einmal je Programmstart und Instanz – sonst
  verdrängt jede Kleidung eine eigene (`backup_*.zip`, „Sicherung erstellen“ behält 10). Ohne WolvenKit wird
  deutlich öfter gefragt (Körper meist unbekannt).
- **Hineinlegen** (`anvil/_mainwindow/wardrobe_sync.py`): Rechtsklick in der Liste „In den Kleiderschrank (n)“ →
  „Automatisch einsortieren“, ein Fach oder „Neues Fach …“; auf einem Haupt-Trenner „Alles in den Kleiderschrank“
  (automatisch einsortiert, Trennername als `origin`, mit Rückfrage). Möglich für Mods, die das Profil hat, und für Default-Mods, die hier geteilt sind; in
  Default nur für Default-Mods. Was Default gehört, zieht um (`mod_owners.move` + `set_profiles`) in die
  Profile, in denen es an ist (sonst ins gewählte bzw. gekoppelte Profil, dort aus; sonst bleibt es draußen, Log);
  es wird aus `shared.applied` genommen, damit der Abgleich der geteilten Mods es nicht ausschaltet.
  Danach wird ein leer gewordener Trenner (und seine leeren Unter-Trenner) entfernt – nur Ordner mit
  höchstens einer `meta.ini` (die Rückfrage sagt das). Vorher Sicherung; läuft das Spiel, passiert nichts.
- **Herausnehmen:** wieder normale Mods, sie bleiben in den Profilen, in denen sie liegen, und stehen dort
  über dem Block wieder in der Liste.
- **Körper einer Kleidung** (je Mod in der meta.ini: `wardrobeBodies`, `wardrobeSource`, `wardrobeSig`, `wardrobeKind`,
  `wardrobeScan`; Quellen `archive`, `name`, `name_only`, `own`, `own_only`, `pwa`, `manual`):
  WolvenKit-CLI listet die Meshes aller zu prüfenden Archive (`archiveinfo … -l -w *.mesh`, `nice 19`,
  je Aufruf bis zu 150 Archive, höchstens 15 min je Aufruf, abbrechbar). `cp77tools` kommt aus
  `~/.dotnet/tools` (Standardort von `dotnet tool install -g`), sonst über `host_which` (PATH, im Flatpak
  auf dem Host; dort Aufruf über `flatpak-spawn --host`); gesucht einmal je Instanz, bei „Neu prüfen“ erneut. Zu welcher Mod ein Mesh-Name gehört, sagt
  seine FNV-1a-Prüfsumme (`path_hash`) im Archiv der Mod. Endungen wie `_ebbp`, `_base_body`, `_solo_og`
  → Kürzel (`MESH_ALIASES`); liegt neben `top_ebb.mesh` ein `top.mesh`, kommt „vanilla“ dazu
  (nicht bei RB-Endungen: `skirt.mesh` + `skirt_rb.mesh` ist meist eine Mod mit und ohne Big Butt).
  Nichts gefunden oder kein WolvenKit → erst aus den Dateinamen der Mod: Archive und die heruntergeladene
  Datei (`download_name`: `installationFile`, sonst `newestFileName` nur bei `fileid == newestFileId`;
  Quelle `name`/`name_only`). Erst wenn die nichts sagen, zählt der frei änderbare Ordnername (Quelle
  `own`/`own_only`) – Marc benennt Mods um („… EBB“) und kann sich irren (13.12.). `bodies_from_name`: `-` und `_` zählen
  als Leerzeichen, „Vanilla Butt“ und „Vanilla Clothes/Clothing/Outfit/Garment“ (Spiel-Kleidung) sind kein Vanilla-Körper, „Big Butt“/„Big Booty“/„bigbutt“ = RB; „(Enhanced) Big Breasts“/„Big Boobs“/„BigBooba“ = EBB, mit RB dahinter EBB RB; „EBBPN“ = EBBP + EBBN, „EBBPN RB“ = EBBP RB + EBBN RB). EBBN-Zusätze behalten oft die EBB-Mesh-Namen: nennen Archiv- oder Download-Dateiname EBBN (bzw. EBBN RB), kommt das zu den gelesenen EBB/EBBP-Körpern dazu (`n_variants`). Steht der Körper
  vorne (`ebbp_top.mesh`, `solo_small_upper.mesh`), zählt das auch – hinten geht vor; ein `w` (weiblich)
  ganz hinten wird vorher abgetrennt (`suit_ebb_w.mesh`, `suit_base_body_w.mesh`, Veegee; 15.12.),
  `top_w.mesh` neben `top_w_ebb.mesh` bleibt die Vanilla-Fassung; vorne nur eindeutige
  Namen (`_PREFIX_ALIASES`: nicht angel, eve, uv, rb, lush, vanilla – `angel_wings.mesh` ist kein Körper). Neu geprüft wird,
  wenn sich die Archive ändern (`wardrobeSig`) oder die Regeln (`wardrobeScan` ≠ `SCAN_VERSION`, jetzt 3; alte Einträge
  einmal); „von Hand“ (`manual`) wird nie überschrieben, verlinkte
  Mod-Ordner bekommen keine Einträge. Prüfung im Hintergrund (`_WardrobeScan`), nur für Mods im
  Kleiderschrank; was in einer Sitzung schon geprüft wurde, wird erst wieder automatisch geprüft, wenn sich
  seine Archive ändern. Instanzwechsel beendet die Prüfung.
  **Letzte Stufe – das Fach:** Ein Körper im Ordnernamen (`own`) geht dem Fach vor. Steht weder in der Mod
  noch im Ordnernamen etwas (geprüft, aber leer), gilt der Name ihrer Gruppe
  (`effective`, `bodies_from_group`; nur angezeigt und verteilt, nie in die meta.ini geschrieben):
  Körpernamen wie oben, „hyst“ = EBB/EBBP/EBBN, „all“/„alle“ = alle Körper – **ohne RB**. RB zählt nur, wenn
  es ausdrücklich dasteht (in der Mod oder im Fachnamen, z. B. „EBB RB“); sonst sagt die Anzeige bei
  Hyst-Körpern „(aus dem Fach) · RB ?“ (nicht bei Angel; „hyst“ im Fachnamen meint weiter nur EBB/EBBP/EBBN). Von Hand Gesetztes geht immer vor.
  In festen Fächern steht kein Körper im Namen – dort gilt der Name des Trenners, aus dem die Kleidung kam
  (`origin`, `hint_text`).
  `ALSO_FITS`: Kleidung nur für „RB“ passt auf jeden RB-Körper (EBB RB, EBBP RB, EBBN RB); EVB und VHD tragen
  Vanilla-Kleidung (`base_body`, so steht es auch im ArchiveXL-Wiki).
  **Was noch zählt:** Mesh-Pfade aus den `.xl` der Mod (`meshes_from_xl`: `patch`/`link`, z. B.
  `…_rb.mesh → …_ebbrb.mesh`) – auch ohne WolvenKit (dann Quelle `name_only`: kommt WolvenKit dazu, wird neu
  geprüft; ebenso `own_only`). Nur ein Spiel-Mesh `…_pwa_…` ohne Körper-Endung und ohne Körper in Datei-,
  Download- und Ordnernamen → Vanilla, Quelle `pwa` (nur mit WolvenKit gelesen – sonst `name_only`, dann wird nachgeprüft)
  (ein Replacer „MESH - EBB (F)“ hat dieselbe `pwa`-Datei, ist aber EBB): sagt das Fach bzw. der Trenner einen
  Körper, gilt der (`effective`), sonst Vanilla.
  **Big/Small** (Mod „FemV Small or Big Body“, ArchiveXL-Tags `big`/`small`): eigene Familie; an Kleidung nur als
  `…_w_big.mesh`/`…_pwa_big.mesh` (nicht `bag_big.mesh`; vorne nie – `_PREFIX_ALIASES` ohne big/small), im
  Namen „Small Body“/„Big Body“.
  **Hosen-Regel** (`for_kind`): Für Hosen & Röcke zählt nur der Po – Vanilla-Beine passen auf Vanilla, VHD,
  EVB, EBB, EBBP, EBBN; RB-Beine auf RB, EBB RB, EBBP RB, EBBN RB. Big/Small nicht (nicht entschieden, nicht
  gemessen). **Oberteile** (Art `top`): nur die Brust zählt – EBB ↔ EBB RB, EBBP ↔ EBBP RB, EBBN ↔ EBBN RB
  (`_TOP_PAIRS`); Vanilla ↔ RB nicht (nicht gemessen). Kleider (`wardrobe_kind.is_dress`: „dress“, „gown“,
  „kleid“ im Ordnernamen, nicht „Kleidung“) bleiben streng – sie reichen über den Po. Grenze: ein Kleid, das
  nur über `$base: Items.Dress` oder Mesh-Namen als Oberteil erkannt wurde, gilt als Oberteil. Folge im
  Abgleich: EBB-RB-Oberteile liegen auch in EBB-Profilen (und umgekehrt). **Schuhe** (Art `feet`) passen auf jeden
  Körper (`set(BODIES)`, auch ohne erkannten Körper): die Körper-Mods behalten die Vanilla-Füße, EVE bringt
  Togglable Feet mit (Marc 15.12.). Folge: ein Schuh liegt in jedem Profil mit Körper und ist dort an.
  Ein Schuh-**Zusatz** hat keine eigenen Körper (`_wardrobe_addon_bodies` → leer, außer von Hand): er folgt
  seiner Haupt-Mod und zieht sie nicht in fremde Profile. Tooltip `wardrobe.feet_tip` statt der Körperliste (`rule_tip`: Regel-Zeile nur bei Oberteilen, Hosen, Schuhen; bei einem Zusatz
  ohne eigene Körper nach Art und Körpern seiner Haupt-Mod);
  das Frage-Fenster bei neuer Kleidung blendet die Körperwahl aus, solange das Fach „Schuhe“
  gewählt ist (`any_body`), und meldet dort keine Körper. Von Hand gesetzte Körper gelten
  genau so (keine Regel).
  Gemessen an JUST JEANS: den Rock gibt es nur für Vanilla/Angel/EVE/RB, das Oberteil auch für EBB/EBBP.
- **Feste Fächer** (`wardrobe_kind.py`, `wardrobe_groups.py`, `_mainwindow/wardrobe_groups.py`): Oberteile,
  Hosen & Röcke, Outfits, Schuhe, Kopf & Gesicht (darunter Schmuck, Brillen & Masken, Kopfbedeckung),
  Sonstiges. Jedes hat in `kinds` eine Art (`top`, `legs`, `outfit`, `feet`, `head`, `jewelry`, `glasses`,
  `headwear`, `other`); der Name ist frei (Rechtsklick auf das Fach → „Fach umbenennen …“, `rename_group`).
  Angelegt beim ersten automatischen Einsortieren (`ensure_fixed`, Namen in der Sprache; ein eigenes Fach mit
  genau diesem Namen wird zum festen), feste Fächer stehen vorn. Eigene Fächer haben keine Art.
  **Art erkennen** (`detect`): je Eintrag der `.yaml` (`r6/tweaks`) der Equipment-EX-Platz (`OutfitSlots.Torso…`
  → oben, `Legs…` → Hose, `Feet` → Schuhe, `Body…` → Outfit, `Neckwear`/`Ear…`/`Fingers…` → Schmuck,
  `Glasses`/`Mask` → Brillen & Masken, `Head` → Kopfbedeckung), sonst `$base: Items.Generic…Clothing`;
  dann die Mesh-Pfade im Archiv (Ordner `garment/torso`, `clothes/bottom` …, Spiel-Kürzel `t1_`/`l1_`/`s1_`/`h1_`
  – `t0_`/`l0_`/`h0_` sind der Körper –, Wörter, in Dateinamen auch zusammengeklebt; Bein-Wörter vor
  Schuh-Wörtern: „Latex Pants with Heels“, `tights_flat_shoes.mesh` sind Hosen); zuletzt der Mod-Name.
  Zwei Hauptstellen (oben, Hose, Schuhe) → Outfit; Ganzkörper-Plätze zählen nur ohne Hauptstelle (Schuhe
  mit Aufdrucken über `BodyUnder` bleiben Schuhe). Nichts → Sonstiges. Gemessen an 243 Mods (13.12.).
  Die Art steht nach der Prüfung in der meta.ini (`wardrobeKind`; ältere Prüfungen ohne sie werden einmal
  wiederholt), vorher kommt sie schnell aus `.yaml` und Name (`kind_of`).
  **Einsortieren:** „Automatisch“ legt jede Mod ins Fach ihrer Art und merkt sie in `auto`; nach jeder
  Prüfung und bei jedem Abgleich wandern sie mit, wenn die Art genauer erkannt wird (`resort`, Log
  „„Mod“ → Fach“; nicht, während das Spiel läuft). Von Hand in ein Fach gelegt: raus aus `auto`, bleibt.
  Kommt eine Kleidung aus einem eigenen Fach in ein festes, wird der alte Fachname ihr `origin`. Für die
  Hosen-Regel zählt die Art des festen Fachs (von Hand gewählt), sonst die erkannte (ohne meta.ini-Eintrag
  je Sitzung einmal erkannt, `_wr_kinds`). Umbenennen gleicht neu ab (ein eigenes Fach sagt den Körper).
- **Körper eines Profils:** von Hand (Rechtsklick im Bereich), sonst von oben nach unten die erste
  eingeschaltete Mod mit dem Rumpf-Mesh (`BODY_MESH["f"]`, Mod-Index), die ein Kürzel liefert – aus ihrer
  `.xl` (`bodyTypes: [EVE]`), sonst aus ihrem Namen. Kleidung zählt nicht mit. **Keine Körper-Mod → kein
  Körper** (der Profilname zählt nicht): so ein Profil bekommt keine Kleidung dazu, behält aber, was es hat.
  `ALSO_FITS`: VTK Vanilla HD trägt auch Vanilla-Kleidung. Die Erkennung läuft bei jedem Neuaufbau; wird
  eine Mod mit Rumpf-Mesh geschaltet (`_wardrobe_after_toggle` aus `_after_own_toggle`), wird gleich neu
  aufgebaut – so folgt die Kleidung einer neu installierten oder umgeschalteten Körper-Mod.
- **Abgleich** (`_wardrobe_auto`, aus `_split_shared` vor `_sync_shared_mods`): für jede Kleidung
  `targets()` = alle Profile, von deren Körpern einer passt (`_wardrobe_profile_all_bodies`: alle
  Körper-Mods des Profils, an oder aus, eigene und aus Default hier eingeschaltete – 6h; ist der Körper von
  Hand gesetzt, zählt nur dieser), plus Profile ohne Körper, in denen sie schon liegt,
  plus/minus `pins`; passt keins oder ist nichts erkannt, bleibt sie, wo sie liegt (nie leer).
  `set_profiles` setzt die Profile (wo sie wegfällt, aus); wo sie dazukommt, wird sie angeschaltet – nur,
  wenn sie zum **eingeschalteten** Körper passt (sonst aus). Beim Hineinlegen ebenso.
  Gehört eine Kleidung Default (ihr einziges Profil wurde gelöscht), wird sie wie beim Hineinlegen in die
  passenden Profile gelegt (`_wardrobe_adopt`); passt keins, kommt sie aus dem Kleiderschrank und steht
  wieder in Default (Log). Der Trenner wird bei jedem Abgleich wieder Default gegeben, falls eine erste
  Zuordnung (`auto_sort`) ihn einem Profil gegeben hat. Danach `normalize_order` in allen Profilen (nur
  Reihenfolge: ohne Sicherung und Log). Vor der ersten Änderung der Profile einer Kleidung je Instanz und
  Programmstart eine normale Sicherung (`_wardrobe_backup`, `backup_….zip`, ohne Aufräumen alter
  Sicherungen); jede solche Änderung steht im Log („dazu“/„weg“ mit allen Namen, zehn je Zeile), dazu ein Toast.
  Läuft das Spiel oder schlägt die Sicherung fehl: nichts ändern, Warnung im Log; angepasst wird beim
  nächsten Neuaufbau der Liste.
- **Zurück:** Eine Sicherung zurückzuspielen reicht nicht allein – beim Neuaufbau gleicht der Kleiderschrank
  wieder ab (die Zuordnung steckt in der gesicherten `wardrobe.json`). Erst den Kleiderschrank in den
  Einstellungen ausschalten, dann zurückspielen.
- **Anzeige:** Bereich „Kleiderschrank“ unter der Mod-Liste (`WardrobePane`, `_mod_list/wardrobe.py`, letzter
  Splitter-Bereich), nach Fächern, zwei Ebenen (Kopf & Gesicht → Unterfächer), auf- und zuklappbar (zugeklappte
  Fächer merkt sich `QSettings` `wardrobe/closed_groups`, auch über Neustart und Umbenennen). Im Profil: was das Profil hat, mit Schiebe-Schalter wie in der Mod-Liste (eigene erste Spalte,
  `_SwitchDelegate` auf `CheckboxDelegate`; an/aus in diesem Profil, `mod_toggled` → `_wardrobe_toggle_mod`);
  „Alle zeigen“ zeigt auch den Rest (grau, ohne Schalter). Gruppen-Köpfe gehen über alle Spalten. Spalten
  sind alle ziehbar, „Passt“ füllt den Rest (`setStretchLastSection`). Name/Version/Markierungen merkt
  `QSettings` `wardrobe/column_widths` (nach dem Loslassen, 300 ms; Name 0 = nie gezogen). Angezeigt nie
  breiter als der freie Platz (kein waagrechter Rollbalken): erst gibt Name nach (bis 150), dann
  Markierungen, dann Version (bis 60). Nur die gerade gezogene Spalte wird gekürzt gemerkt, die anderen
  behalten ihren Wunsch für ein breiteres Fenster. Name nie von Hand gezogen:
  füllt die freie Breite. Aufgeklappt per Klick bekommt der Schrank 70 % (`WardrobePane.open_share`) vom
  Platz aus Liste + Schrank, höchstens so viel, dass der Liste 120 px bleiben (reicht das nicht für eine
  sichtbare Zeile, gibt wie sonst der offene Nachbar ab). Die
  Item-Rollen des Bereichs (`FOLDER_ROLE` …) liegen ab `UserRole + 101` – der Schalter liest die Rollen der
  Mod-Liste (`ROLE_IS_SEPARATOR` = `UserRole + 1`) und hielte sonst jede Zeile für einen Trenner. In Default:
  alles, „Passt“ nennt die Profile, in denen es liegt, je Profil ● an (Theme-Farbe `ok`) / ○ aus (`txt3`)
  aus dessen `active_mods.json` (Zeilenfeld `where`, gemalt von `WhereDelegate`, Rolle `WHERE_ROLE`; der
  Text der Zelle bleibt „ebb, eve“ für Suche und Sortieren; Tooltip eine Zeile je Profil). Leer: Hinweis, wie
  man etwas hineinlegt.
  **Suche „Mit Update“** (`wardrobe_filter.search`, `WardrobePane.set_search`, 6j) wirkt nach dem Filter-Knopf und
  zeigt nur Kleidung mit Update.
  **Filter** (`_mod_list/wardrobe_filter.py`, Knopf „Filter ▾“ in der Leiste, seit 16.12.2026): Menü mit Haken
  in Fach (Haupt- oder Unterfach), Core-Mods (Haupt-Mods mit Zusätzen), Körper (aus den Markierungen),
  Modder (`nexusAuthor`, sonst `author` der meta.ini; ohne → „Unbekannt“; ab 12 Moddern statt einzelner Menü-Haken ein Kasten `_author_box`
  als `QWidgetAction`: Suchfeld und `QListWidget` mit Haken, 12 Zeilen hoch mit Rollbalken, 260–460 px breit, Schrift
  14 px aus dem QSS (`#wardrobeAuthorBox`), Höhe aus `sizeHintForRow` (misst schon mit dieser Schrift); Klick auf die Zeile schaltet – die
  Zeilen sind nicht `ItemIsUserCheckable`, sonst schaltete ein Klick auf den Haken doppelt; Tastatur: beim Öffnen
  des Untermenüs geht der Fokus ins Suchfeld (`aboutToShow` + `QTimer.singleShot(0, …)`, Qt fokussiert eine einzelne
  Widget-Aktion nie selbst); `_BoxKeys`: ↓ aus dem Feld in die Liste, ↑ aus der ersten Zeile zurück, Leertaste/Enter
  schaltet, Enter im Feld den ersten Treffer; ein Klick auf den Rand lässt das Menü offen). In einer
  Gruppe „oder“, zwischen den Gruppen „und“. Passt die Haupt-Mod, kommt sie mit allen Zusätzen, sonst nur mit
  den Zusätzen, die selbst passen („Core-Mods“ erben sie dabei von der Haupt-Mod). Ausgewählte Zeile: „Passt“
  in `txt` wie die übrigen Spalten. Leere Fächer fallen weg. Gefiltert wird in `show_data` (nur Anzeige). Gewähltes,
  das es im Profil gerade nicht gibt, filtert weiter (dann „Keine Kleidung passt zum Filter.“ – nur wenn es
  ohne Filter Kleidung gäbe, sonst der normale Leer-Hinweis) und steht im Menü
  zum Abwählen; ein umbenanntes Fach zieht im Filter mit (`rename_state`). Gemerkt in `QSettings`
  `wardrobe/filter` (JSON). Aktiv: Knopf „Filter (n) ▾“, `checked` → QSS-Regel
  `#sectionBar QPushButton#sectionBarTool:checked`. Versteckt der Filter das, was die Suche (`select`) zeigen
  will, wird er gelöscht; gibt es die Mod gar nicht, bleibt er.
  Filterwechsel und Suche zeichnen aus den gemerkten Daten (`_last`) neu, ohne `_wardrobe_fill`: deshalb trägt
  `_on_item_changed` den Schalter-Stand dort mit ein, und der Status kommt aus der Leiste (`bar.status()`,
  „Prüfe …“ setzt die Prüfung direkt).
  Spalten Name, Version, Markierungen (die Körper, die die Mod nennt, „ · “ getrennt; bei Hosen nennt der Tooltip
  alle, auf die sie nach der Hosen-Regel passt, und woher der Körper kommt), Passt: ✓ / ✗ (rot) / ?.
  **⚠ falsch abgelegt?** (`name_conflict`): Nennt der Ordnername einen Körper, auf den die Mod (bei Hosen nach
  der Hosen-Regel) nicht passt – verwandt in beide Richtungen –, steht ⚠ vor den Markierungen und der Tooltip
  nennt beide. Nicht bei `manual`, `own*` und Fach. Liegt eine Kleidung in mehreren
  Profilen, steht ihr Name in der Farbe der geteilten Mods. Rechtsklick auf ein Fach: „Fach umbenennen …“ und
  darunter das Menü der ausgewählten Mods. Rechtsklick auf Mods: Fach, „In „Profil““ (pins),
  „Passt zu Körper“, „Körper neu erkennen“, „Aus dem Kleiderschrank nehmen“, Körper des Profils.
  **Updates wie in der Mod-Liste:** Update-Symbol in der Versionsspalte (Klick → `update_clicked` →
  `_update_symbol_clicked`), Rechtsklick „Update holen“, „Version überspringen“, „wieder anbieten“
  (gemeinsam mit der Liste: `_update_skip_entry`). „Neu prüfen“ liest alle (außer „von Hand“) neu; danach
  wird neu aufgebaut und damit auch abgeglichen. Der Schalter rechnet wie der in der Liste die
  Konfliktspalte neu.
- **Anderswo ausgeblendet:** Der Trenner des Kleiderschranks wird bei „In Profil verschieben“ nicht als Ziel
  angeboten (`_move_separator_targets`) und steht nicht im Fenster „Default für neues Profil“. Die
  Crash-Helper-Seite „Reihenfolge“ (6f) prüft nur die sichtbaren Zeilen, Kleidung im Kleiderschrank also
  nicht (sie steht ohnehin ganz unten, mit der niedrigsten Priorität).
- **Zusätze** (seit 15.12.2026, `anvil/core/wardrobe_addons.py`, `_mainwindow/wardrobe_addons.py`,
  `dialogs/wardrobe_addon_dialog.py`): Farben, Teile und Körper-Fassungen („Party Dress Mesh Replacer - EBBN“,
  „Military Armor Pads - Alt. Colors (Thigh)“) brauchen ihre Haupt-Mod („Party Dress - Core“).
  `addons` = {Zusatz: Haupt-Mod}; beide liegen im Kleiderschrank, keine Ketten (eine Haupt-Mod ist kein Zusatz;
  `clean` beim Laden; `link` lehnt eine Haupt-Mod ab, die selbst Zusatz ist, und
  hängt die Zusätze eines neuen Zusatzes mit um). `addon_none` = von Hand gelöst oder „Keine – eigene Mod“ gewählt: wird
  nicht mehr erkannt.
  **Erkennung** (`judge`, `candidates`): Eine Mod mit Kennzeichen im eigenen Namen („ - Core“, „ - Core Files“,
  „ - Main file …“, „MAIN FILE - “) ist nie Zusatz. Treffer: Grundname der Haupt-Mod (ohne diese Kennzeichen und
  „ - Archive XL“, mind. 6 Zeichen) vorn im Namen des Zusatzes; oder die Archivnamen (Teile ohne Zahlen und ohne
  „core“, „main“, „xl“ …, mind. drei; der Zusatz beginnt mit allen Teilen der Haupt-Mod; Namen aus dem Dateiindex);
  oder dieselbe Nexus-Nummer (`modid` der `meta.ini`, nur Ziffern > 0). Zählt nur, wenn die Haupt-Mod ein
  Kennzeichen hat oder der Zusatz Zusatz-Wörter („Addon“, „Alt.“, „Colors“, „Garment Support“, „Mesh Replacer“,
  „Refit“, „MESH -“ …) – sonst sind es Geschwister (Fassungen für andere Körper ohne Haupt-Mod, „Strapped Bustier
  EBB“ neben „… Vanilla“) und bleiben eigene Mods. Ein Treffer über Name oder Archiv ist **stark**, außer beide
  haben verschiedene Nexus-Nummern („Hyst EBB“ als umbenannter Ordner einer anderen Mod). **Sicher** = genau ein
  starker Treffer (weitere nur über die Nexus-Nummer stören nicht) und die Haupt-Mod liegt im Kleiderschrank oder
  in Default. **Seiten-Regel** (nur Nexus-Nummer, `_only_page_mod` + `_archive_inside`): eine Mesh-Fassung
  („MESH - …“, „Mesh Replacer“, „Mesh Refit“; nicht „Mesh“ als Stoff, nicht „Replacer“ allein) mit genau einem
  Treffer ist sicher, wenn (1) die Haupt-Mod die einzige installierte Mod mit dieser modid ist (gezählt: alle
  Mods außer verbundenen Zusätzen, direkt installierten, Presets und anderen Mesh-Fassungen), (2) in JEDEM
  Archiv des Zusatzes alle Teile eines Archivnamens der Haupt-Mod stecken (mind. 2, führende Ziffern und
  „main/core/xl“ egal) und sonst nur eindeutige Wörter stehen: mesh, refit, replacer, hyst, vtk, ebb/ebbp/ebbn/
  ebbpn (+rb) – nicht „big/small/angel …“, das sind auch Größen und Namen („pinky_dress_long_mesh_ebb“ ≠
  „pinky_dress“); reine Zahlen müssen gleich sein (`archive_numbers`, „outfit_2“ ≠ „outfit_1“), eine 0 zählt
  nicht („PinkyDude_0_BohoCroptop_Mesh“: die 0 lädt das Mesh zuerst) – das fängt Haupt-Mods ohne modid ab, die (1) nicht sieht – und (3) die Haupt-Mod schon im Kleiderschrank
  liegt; sonst **fragen** (`AddonAskDialog`, Vorschlag vorgewählt, „Später“ fragt beim nächsten Programmstart
  wieder; der Zusatz-Name ist ein Link zur Nexus-Seite (`_nexus_mod_url` aus `modid`), ohne Nummer reiner
  Text, beides mit der Maus markierbar). Was im selben Durchgang sicher Zusatz wurde oder gerade mitgefragt wird, steht nicht als
  Haupt-Mod zur Wahl. Haupt-Mod sein darf
  keine Körper-Mod, kein Trenner oder Unter-Trenner, kein Preset, keine direkt ins Spiel installierte Mod, nichts
  mit Zusatz-Wörtern.
  **Wann:** einmal je Programmstart und Instanz (auch nach einem Wechsel hin und zurück nicht noch einmal; nach dem
  Neuaufbau, `QTimer`), nach „Neu prüfen“ (prüft und fragt diese Instanz neu) und wenn neue Kleidung in den
  Kleiderschrank kommt (`_wardrobe_put_in`, dann alle – auch eine später hineingelegte Haupt-Mod findet ihre
  Zusätze; eine nur in die Liste installierte erst beim nächsten Start). Gefragt wird je Zusatz einmal je Sitzung
  und Instanz. Läuft das Spiel: beim nächsten Neuaufbau; läuft eine Installation oder ist ein Fenster offen
  (`_wardrobe_new_busy`): kurz danach. Vor jeder Verbindung und jedem Lösen eine Sicherung (einmal je
  Laden der Instanz, gemeinsam mit den anderen Kleiderschrank-Änderungen, `_wr_backup_for`). Liegt die Haupt-Mod noch nicht im Kleiderschrank, kommt sie mit hinein: ins Fach ihres ersten Zusatzes;
  ist das ein festes, ins feste Fach ihrer eigenen Art (unbekannt: Sonstiges) als `auto` – ein Schuh-Zusatz im
  Schuh-Fach machte sie sonst zum Schuh; aus Default in die Profile aller ihrer Zusätze und die, in denen sie schon an ist; an, wo einer von
  ihnen oder sie an ist (`_wardrobe_addons_take_cores`). Log nennt jede Verbindung.
  **Verteilen** (`_wardrobe_plan`): Eigene Körper eines Zusatzes kommen aus der Mod, nicht aus dem Fachnamen
  (`_wardrobe_addon_bodies`). Erst Zusätze mit eigenem Körper (wie jede Kleidung), dann Haupt-Mods (eigene Körper – ohne erkannte bleiben sie, wo sie sind –, dazu die Profile ihrer
  Körper-Zusätze, in denen der Zusatz passt oder an ist, außer per Pin „nicht“), dann Zusätze ohne Körper (genau
  die Profile der Haupt-Mod außer per Pin „nicht“; schließen die Pins alle aus: wo sie jetzt liegen). Ein
  Körper-Zusatz liegt nur, wo auch die Haupt-Mod liegt (`restrict`; bleibt nichts – er passt nirgends oder die
  Haupt-Mod fehlt dort per Pin –: wo sie liegt, außer wo er selbst „nicht“ hat; schließt das alle aus, trotzdem
  dort). Neu in einem Profil geht eine Haupt-Mod auch an, wenn ihr Körper nicht passt, aber ein Zusatz dort an
  ist oder ein Körper-Zusatz angeht. Ein Zusatz geht nur an, wo seine Haupt-Mod an ist oder angeht, nie gegen
  sein eigenes „nicht“, und mit eigenem Körper nur, wo der passt. „Trotzdem in diesem Profil“ gibt es am Zusatz nicht (wird beim Setzen übergangen und
  beim Verbinden entfernt).
  **Passt:** Ein Zusatz ohne eigene Körper passt, wo die Haupt-Mod passt (im Profil mit den
  Körpern ihrer dort eingeschalteten Zusätze; steht sie dort „trotzdem“, er auch) – `_wardrobe_tags_here`; die
  Körperwahl (6h) nimmt dafür alle im Profil liegenden Zusätze, auch ausgeschaltete: beim Wechsel auf einen Körper, den nur ein Zusatz kann, bleiben Haupt-Mod und Farben an, wenn der Zusatz dabei an ist.
  Danach (`_body_switch`): eine Haupt-Mod, die selbst nicht passt, bleibt nur an, wenn ein passender Zusatz an
  ist; ein Zusatz geht nie ohne seine Haupt-Mod an. Ein gemerkter Stand „Haupt-Mod aus“ gilt als „an“, wenn ihr
  Zusatz dort als an gemerkt ist (und zum neuen Körper nicht sicher unpassend) oder – nicht gemerkt, kam später
  dazu – mit eigenem Körper passt, etwa gemerkt, bevor beide verbunden waren und die Haupt-Mod allein nicht passte;
  ist danach keiner ihrer Zusätze an, bleibt sie doch aus. Eine Haupt-Mod mit erkannten Körpern passt im
  Profil auch auf die Körper ihrer dort eingeschalteten Zusätze (`_wardrobe_core_tags_here`, Anzeige und
  „Unpassende“); ohne erkannte bleibt sie unbekannt.
  **Schalten:** Haupt-Mod im Bereich aus → ihre Zusätze dort auch (Bereich wird neu gefüllt); Zusatz an bei
  ausgeschalteter Haupt-Mod → Toast. „Unpassende aus“ nimmt die Zusätze unpassender oder ausgewählter Haupt-Mods mit.
  „Aus dem Kleiderschrank nehmen (N)“ nimmt die Zusätze mit (N zählt sie mit), ebenso fällt eine Haupt-Mod beim
  Abgleich heraus; wird die Haupt-Mod gelöscht, bleiben sie ohne.
  **Anzeige:** Zusätze eingerückt unter ihrer Haupt-Mod (zugeklappt gemerkt als `mod:<Ordner>` in
  `wardrobe/closed_groups`, folgt dem Umbenennen der Mod; Tooltip „Zusatz zu …“ bzw. „Haupt-Mod mit N Zusätzen“; die
  Zahl am Fach zählt sie mit); wird die Haupt-Mod nicht angezeigt (liegt nicht im Profil, „Alle zeigen“ aus), stehen sie in ihrem Fach. Rechtsklick
  „Gehört zu …“ (`CorePickDialog`: Vorschläge ★ oben, dann Kleiderschrank, dann alle Mods, mit Suche) und „Nicht
  mehr zuordnen“. **Suche** (6j): eine passende Haupt-Mod bringt ihre Zusätze als Zeilen mit (`Source.addons`); im
  ganzen Fach stehen sie direkt nach ihr.

## 6h. Körper wählen (`anvil/core/body_choice.py`, `_mainwindow/body_choice.py`, seit 13.12.2026, nur mit Kleiderschrank)

> **Mit Haupt-Profil (6l, Cyberpunk mit getrennten Profilen)** gilt dieser Abschnitt nur noch zum Teil – siehe 6l.

Ein Profil darf **mehrere Körper-Mods einer Familie** haben (z. B. EBB, EBB RB, EBBP, EBBP RB); an ist genau eine.

- **Familien** (`wardrobe.FAMILIES`, `family_of`): Hyst = EBB, EBBP, EBBN je mit RB, dazu Angel (vom selben Modder: wechselbar, aber eigene Kleidung, Marc 13.12.) · Solo = Solo, Solo Small ·
  Vanilla = Vanilla, VTK Vanilla HD, EVB (VHD und EVB tragen Vanilla-Kleidung, Marc 13.12.) · jeder andere
  Körper (EVE, Lush, SoLush, UV, RB) ist seine eigene Familie. Männliche Körper kennt Anvil noch nicht (später).
- **Sperre** (`_body_family_blocked`, Default nie): Eine Körper-Mod kommt nicht in ein Profil, in dem schon ein
  Körper einer anderen Familie liegt – beim Verschieben (auch mit ihrem Trenner oder Unter-Trenner; dann gar
  nicht), bei „Auch in Profil …“, beim Installieren in mehrere Profile und beim Teilen aus Default. Anschalten
  in der Liste (einzeln und gesammelt) und durch eine Collection wird ebenso abgelehnt. Immer mit Toast, warum.
  Neu ins aktuelle Profil Installiertes ist aus und lässt sich dann nicht anschalten. Kleidung im
  Kleiderschrank zählt nie als Körper. Eine Körper-Mod, deren Körper Anvil nicht erkennt, wird nie gesperrt.
  Was schon vorher gemischt im Profil lag, ändert Anvil nicht von selbst: beim Anschalten zählen nur
  eingeschaltete Körper (so lässt sich abwechselnd nutzen, was schon drin liegt), und im Fenster stehen nur
  Körper der Familie des eingeschalteten. Kommt ein Körper ins Profil (verschieben, „Auch in“), in dem schon
  einer an ist, bleibt er dort aus (`_body_arrived`). Ändert ein Wechsel nichts, passiert nichts (keine
  Sicherung, kein Log).
- **Nur Körper:** Mods am Körper (Haut, Tattoos, Kopf, Togglable Feet …) fasst die Körperwahl nicht an – sie
  bleiben in der Liste, wie man sie geschaltet hat (Marc 13.12.: „nur Body-Mods“; die Gruppen „ändern
  ähnliche Stellen“ sind wieder ausgebaut). Im Fenster und beim Wechsel zählen nur **eigene** Körper des
  Profils (aus Default Geteiltes schaltet man dort nicht, man nimmt es höchstens heraus); für die Sperre und die Verteilung der Kleidung
  zählen auch aus Default hier eingeschaltete Körper. Ist ein solcher geteilter Körper an, lehnen Fenster und
  Wechsel ab (`_body_shared_refused`, Hinweis: in Default ausschalten oder hier herausnehmen) – sonst wären zwei Körper an; der
  geteilte gewinnt: jeder eigene eingeschaltete Körper geht dabei aus (auch nach „Aktiviere alle“). Nach jedem
  Abgleich der geteilten Mods (`_sync_all_profiles`) gilt dasselbe für jedes geänderte Profil: ist dort ein
  geteilter Körper an (geteilt und in Default an), gehen die eigenen eingeschalteten Körper aus
  (`_body_shared_wins`, Log). Kleidung zählt dabei nicht.
- **Fenster „Körper wählen“** (`dialogs/body_choice_dialog.py`, Schiebe-Schalter wie in der Mod-Liste):
  nur die Körper (immer genau einer an). Öffnet über den
  Knopf „Körper wählen …“ im Kleiderschrank (im Profil dieses, in Default das gekoppelte) und beim Wechsel
  auf das Profil in der Profil-Leiste (nicht beim Klick aufs schon gewählte), wenn es mindestens zwei Körper-Mods hat und nicht mit Default gekoppelt ist.
  Im Aufbau mit Kästen (Cyberpunk, Cyber-Red; dort gibt es die Körper-Knöpfe, unten) öffnet es beim
  Profil-Klick nicht mehr (`_body_choice_on_profile_off`); im gewohnten Aufbau (Dunkel, Hell) weiter.
- **Körper-Knöpfe über der Suche** (seit 16.12.2026, `_mainwindow/body_buttons.py`, nur mit Kleiderschrank,
  nur im Aufbau mit Kästen – gebaut in `layout.py`): flache, blasse Knöpfe (`QPushButton#bodyBtn`) in der Kopfzeile des Mod-Kastens, eingerückt über das Suchfeld.
  **Kein Körper, kein Knopf:** einen Knopf bekommt nur ein Körper aus `W.BODIES`, dessen Körper-Mod in einem
  Profil oder in Default liegt (Reihenfolge `ORDER`: EBB, Eve, Angel, Solo, dann wie `W.BODIES`; Spawn0 ist
  kein Körper, nur Skelett/Regler auf Vanilla). `_body_buttons_find` sucht je Körper das Profil (gekoppeltes
  zuerst, dann das offene; im Profil zuerst die eingeschaltete Mod) – nur dort, wo ein Klick ihn anschalten
  kann. Gesperrt (Klick tut nichts; sieht bewusst gleich blass aus, nur Hover fehlt) mit Grund im Tooltip: liegt nur in Default, ein aus Default geteilter Körper ist im Profil an,
  oder im Profil ist ein Körper einer anderen Familie an. Hervorgehoben ist der Körper, der im gekoppelten
  Profil an ist (auch ein geteilter; dann gesperrt, geschaltet wird er in Default).
  **Klick:** `_body_apply(profil, mod)` (derselbe Wechsel wie im Fenster, Kleidung schaltet mit), dann
  `_set_coupling(profil)` (beim ersten Koppeln dieses Profils kommt dabei das Fenster „Default für neues
  Profil“). Anvil bleibt im offenen Profil; gespielt wird das gekoppelte Profil nur aus Default heraus (6c).
  Scheitert das Koppeln, bleibt der Körper umgeschaltet, Toast `not_linked`, kein Rückgängig.
  Toast (12 s) sagt Körper, Kleider an/aus und mit welchem Profil Default jetzt verbunden ist; **Klick auf den Toast = Rückgängig**: vorher und nachher werden alle `*.json`/`*.txt` der
  Profile verglichen, zurück kommen nur die geänderten (über eine Temp-Datei + `os.replace`), vorher die alte
  Kopplung. Abgelehnt, wenn seitdem eine dieser Dateien oder die Kopplung anders ist oder das alte Profil fehlt;
  läuft das Spiel, auch. Doppelklick nimmt nur einmal zurück. War alles schon so: nur Hinweis `already`.
  **Ziehen:** Knöpfe lassen sich mit der Maus verschieben (`_DragSorter`); Ziehen klickt nie, andere
  Maustasten und Tasten während des Ziehens tun nichts. Die Reihenfolge steht in QSettings `body_buttons/order`.
  Neu gezeichnet (150 ms gesammelt) nach Körperwechsel, Schalten in der Liste, jedem Neuladen der Liste
  (`_reload_mod_list`: Installieren, Löschen, Verschieben, „Auch in Profil“, Profilwechsel …), jeder
  Kopplungs-Anzeige (`_refresh_coupling_ui`: Koppeln, Profil- und Instanzwechsel, Profil umbenennen oder
  löschen) und nach einem Abgleich der geteilten Mods, der etwas geändert hat.
- **Wechsel** (`_body_apply` → `_body_switch` → `body_choice.switch`, danach die Zusatz-Regeln aus 6g
  „Zusätze“): neue Körper-Mod an, die anderen aus; Kleidung, die zum
  neuen Körper nicht passt, aus; passende, die nur wegen des alten Körpers aus war (oder war vorher gar kein
  Körper an: jede passende), an; dann das für diesen
  Körper Gemerkte (`choices`, nur Kleidung; ältere Einträge für Haut & Co. zählen nicht mehr). Vorher merkt
  sich Anvil den Stand der Kleidung des alten Körpers.
  Läuft das Spiel: nichts. Vor der ersten Änderung je Programmstart eine Sicherung (wie der Kleiderschrank),
  Log-Zeile, danach Neuaufbau und Deploy. **In der Liste** eine Körper-Mod anschalten ist derselbe Wechsel
  (`_body_after_toggle` aus `_wardrobe_after_toggle`); gehen mehrere auf einmal an („Aktiviere alle“), bleibt
  die oberste an.
- **Unpassende aus** (seit 13.12.2026, `W.unfitting`, `_wardrobe_unfitting_off`, `dialogs/unfitting_dialog.py`):
  Knopf „Unpassende aus (N)“ in der Kleiderschrank-Leiste, nur im Profil und nur wenn N > 0 – N = eingeschaltete
  Kleidung des Profils, die nicht zum Körper passt (ohne Pin „trotzdem in diesem Profil“). Grund: Anvil schaltet
  Unpassendes sonst nur bei einem Körperwechsel aus; was vorher schon an war, blieb an. Klick → Liste mit Haken
  (alle an, abhaken = bleibt an) → angehakte aus. Läuft das Spiel: nichts (Toast). Vorher Sicherung wie beim
  Abgleich, Log-Zeile, Neuaufbau und Deploy. Die Zahl folgt jedem Haken im Bereich (`_wardrobe_show_unfitting`).
  Zusätze unpassender Haupt-Mods gehen mit aus (6g).

## 6i. Übersetzungs-Mods (`anvil/core/mod_translations.py`, `_mainwindow/translations.py`, seit 13.12.2026)

- Verknüpfung in der meta.ini der **Übersetzung**: `translationOf` (Ordner des Originals), `translationLang`
  (Kürzel, `LANGUAGES`), `translationSeen` (Version des Originals beim Verknüpfen bzw. bei „Übersetzung ist aktuell“).
  `ModEntry.translation_of/_lang/_seen`; `lang_badge`/`lang_tip` werden am Original berechnet (nicht gespeichert).
- **Automatisch** (`_translations_auto_link`, Marc 13.12.): Jede noch nicht verknüpfte Mod, die nach Übersetzung
  aussieht, wird je Sitzung einmal geprüft – beim Laden der Instanz und nach jedem Installieren (Neuladen), nicht
  solange das Spiel läuft. Verknüpft wird nur, wenn das Original **sicher** ist (`sure_original`): jedes Kernwort
  der Übersetzung (ohne Sprach-/Füll-/Versionswörter, mindestens 4 Buchstaben) steckt im Namen des Originals,
  Leerzeichen/Großschreibung egal; passen mehrere, nur das eine, dessen Wörter auch alle in der Übersetzung stehen.
  Lieber zu wenig als falsch (an Marcs 75 Übersetzungen: 70 sicher, 5 unsicher, keine falsch). Vor dem ersten
  Schreiben Sicherung (`_translation_backup`, einmal je Instanz), Log-Zeile, danach Reihenfolge richten.
  **Unsicher:** Die Mod bleibt sichtbar mit „DE ⚠“ (`translation.tip_unsure`) → Rechtsklick hilft.
  **Gelöst bleibt gelöst:** „Verknüpfung lösen“ setzt `translationAuto=off` – nie wieder automatisch, kein ⚠;
  von Hand verknüpfen löscht es.
  **Übersetzung eines Frameworks** (seit 14.12.): weder ⚠ noch automatisch verknüpft – Regeln in Abschnitt 6
  („Bibliotheken als Framework“).
- Rechtsklick → „Als Übersetzung verknüpfen …“ (`TranslationLinkDialog`): Original und Sprache werden aus dem Namen
  vorgeschlagen (`guess_original` über gemeinsame Wörter ohne Sprach-/Übersetzungswörter, `guess_lang`: lange
  Sprachwörter überall, kurze Kürzel wie „DE“/„IT“ nur als erstes oder letztes Wort).
- `_split_translations` (nach `_split_wardrobe`, an allen drei Stellen, die die sichtbaren Einträge bauen): verknüpfte
  Übersetzungen fehlen in der Liste, bleiben aber in `_current_mod_entries` → modlist/active_mods und Reihenfolge
  unverändert, nichts wird verschoben. Nur wenn das Original existiert.
- Spalte „Markierungen“ des Originals: Kürzel jeder Sprache einmal („DE FR“), `⚠`, wenn `version` ≠ `translationSeen`
  einer Übersetzung; Tooltip nennt sie.
- Mod-Fenster: Reiter „Übersetzung“ vorn (`ModDetailDialog(extra_tabs=…)`): an/aus im Profil (wie der Haken, gesperrt
  für Mods anderer Profile), Ordner öffnen, „Übersetzung ist aktuell“, „Verknüpfung lösen“.
- Abschaltbar pro Instanz (`use_translations`, Einstellungen → Profile); aus = alles wie vorher. Nicht bei BG3.
- **Reihenfolge:** Jede Übersetzung steht direkt über ihrem Original (höhere Priorität, gewinnt die Dateikonflikte).
  `place_above` läuft nach jedem Umsortieren in `_on_mods_reordered` (Ziehen und „ganz nach oben/unten“) und beim
  Verknüpfen. Sonst zöge man das Original unbemerkt über die unsichtbare Übersetzung.
  `_translations_fix_profiles` richtet danach **alle** Profil-Reihenfolgen (eigene und gekoppelte), dazu einmal je
  Instanz beim Laden (alte Daten): nicht solange das Spiel läuft (dann beim nächsten Laden), vor dem ersten
  Schreiben eine normale Sicherung (`_wardrobe_backup`), je geändertem Profil eine Log-Zeile, Redeploy wenn das
  offene Profil betroffen ist; die erste Anzeige wird gleich nachsortiert. Nur die Reihenfolge, nichts verschoben.
  **Auch über Trenner hinweg** (seit 16.12.2026, Marc: „die Übersetzung muss mitgehen“): Liegt das Original
  unter einem anderen Trenner, kommt die Übersetzung in dessen Trenner direkt darüber – beim Ziehen, „In Trenner
  verschieben“, ganz nach oben/unten und beim Lade-Durchlauf (Altfälle, mit Sicherung und Log). Früher blieb sie im
  eigenen Trenner (ein Wechsel konnte sie über geteilte Trenner woanders an- oder ausschalten); seit sie immer
  an/aus ist wie ihre Haupt-Mod (unten), fällt der Grund weg. Landet sie so unter einem geteilten Trenner, gilt
  für sie dessen Teilen wie für ihre Haupt-Mod. `apart()` und der Hinweis „anderer
  Trenner“ sind weg: eine Übersetzung, deren Original hier zu sehen ist, steht nicht mehr sichtbar unter einem
  anderen Trenner. **Getrennte Profile:** In jedem Profil richtet Anvil nur Paare, die dort beide liegen (eigen oder
  aus Default geteilt, `_translation_pairs_in()`) – eine allein liegende Übersetzung zöge sonst unter einen fremden
  Trenner. **Kleiderschrank:** Nach dem Block-Ordnen (`W.normalize_order` in `_wardrobe_plan`) kommt die Übersetzung
  wieder direkt über ihre Kleidung im Block, sonst holte jeder Abgleich sie heraus und das Laden zurück. **Ketten** (Übersetzung einer Übersetzung) zählen bis zum obersten Original, Kreise bleiben stehen;
  `place_above` verliert nie einen Namen. Ketten werden nicht ausgeblendet (Log `[TRANSLATION] chain ignored`), und
  eine Mod mit eigenen Übersetzungen kann man nicht selbst als Übersetzung verknüpfen.
- **Getrennte Profile:** Ausgeblendet wird nur, wenn Original und Übersetzung hier zu sehen sind (nicht in
  `_owner_hidden`) – sonst stünde die Übersetzung nirgends.
- **Umbenennen** des Originals zieht `translationOf` mit (`_translations_follow_rename`); **Löschen** löst die
  Verknüpfung (`_translations_forget`), damit sie sich nicht an eine spätere Mod gleichen Namens hängt.
- **Ein Paket mit der Haupt-Mod** (seit 16.12.2026, Marc; Mixin `_mainwindow/translation_follow.py`): Die Übersetzung
  bleibt ein eigener Mod-Ordner (ein Update der Haupt-Mod überschreibt sie nicht, sie bleibt einzeln abschaltbar),
  zieht aber überall mit:
  - **Profile (getrennt):** Vor jedem Umzug `_translation_owner_snapshot()` ({Haupt-Mod: Profile}), danach
    `_translations_follow_owner(vorher)`: Ist eine Haupt-Mod in andere Profile gekommen, bekommt ihre Übersetzung
    genau dieselben (Besitzer und `also` wie die Haupt-Mod, auch nach Default). Wo sie wegfällt: aus und nicht mehr
    gemerkt. Wo sie neu ist: an, wenn sie vorher irgendwo an oder gemerkt war und die Haupt-Mod dort an ist, sonst
    gemerkt (geht mit der Haupt-Mod an); selbst Ausgeschaltetes bleibt aus, solange die Haupt-Mod dort an ist (ist
    sie aus, merkt es der Wächter wie jede Übersetzung).
    Teilen wie die Haupt-Mod: Ziele (`data.mods`), Ausnahmen und `applied` werden von ihr übernommen (sonst bliebe sie
    allein geteilt oder der Abgleich schaltete sie aus, wo die Haupt-Mod an bleibt). Danach
    `_translations_fix_profiles()` (direkt über der Haupt-Mod), Log `translation.moved_with_main`. Eingehängt in:
    „In Profil verschieben“ (`_ctx_move_to_profile`), „Auch in Profilen“ (`_apply_also_in`), „Auch hier nutzen“ beim
    Installieren (`_also_here`; hat die Mod eine Übersetzung, wird erst in `_also_place_others` gerichtet, wenn sie ihren Platz hat), „Nur aus diesem Profil löschen“ (`_remove_from_this_profile`), Kleiderschrank (`_wardrobe_put_in`, `_wardrobe_apply`, Haupt-Mods von
    Zusätzen `_wardrobe_addons_take_cores`).
  - **Teilen wie die Haupt-Mod:** Vor jedem Abgleich (`_sync_all_profiles`) setzt `_translations_share_like_main()`
    Ziele und Ausnahmen jeder Übersetzung auf die ihrer Haupt-Mod – egal, auf welchem Weg geteilt wurde (Fenster,
    Collection, Trennerwechsel). Eigene Ausnahmen der Übersetzung bleiben: wird sie in einem Profil einzeln (ohne
    ihre Haupt-Mod) ausgeschaltet (`_take_out_here`), merkt sie sich dort eine Ausnahme und wird nicht mehr dorthin
    geteilt – solange die Haupt-Mod dorthin kommt (`shared_take_out.comes_in`), sonst ist die Ausnahme hinfällig.
    Zurück: im Profil selbst wieder einschalten (`_translation_back_in`, Toast `translation.taken_out_here` sagt das);
    oder in Default ein Profil an der Haupt-Mod neu anhaken – nur für neu angehakte Profile löscht
    `_ctx_share_to_profiles` die Ausnahmen ihrer Übersetzungen. Einzel-Ziele der Übersetzung = die der Haupt-Mod
    ohne ihre eigenen Ausnahmen; von der Haupt-Mod übernimmt sie nur Ausnahmen, die wirken (Weg über den Trenner).
    Beim Laden richtet `_translations_fix_profiles()` Default zuerst; rückt dort eine Übersetzung um, läuft der
    Abgleich (`_sync_shared_mods`) gleich noch einmal, weil er beim Laden schon vorher lief. Liegt die Haupt-Mod in einem Profil selbst (nicht aus Default, an oder aus), streicht Anvil die Übersetzung dort aus `applied`, damit der
    Abgleich sie nicht ausschaltet (z. B. ohne „Profile trennen“, wenn sie vorher über ihren eigenen Trenner kam). Im
    Fenster „Default für neues Profil“ stehen Übersetzungen nicht als eigene Zeile; die Wahl nimmt sie mit
    (`_with_translations`, zählt für die Hälfte-Regel mit).
  - **Gegenrichtung:** Wird eine (sichtbare) Übersetzung allein verschoben oder allein „auch in“ ein Profil gelegt,
    geht die Haupt-Mod nicht mit; liegt sie dort nicht (weder eigen noch aus Default geteilt), Toast
    `translation.alone_main_elsewhere` (dort bleibt die Übersetzung aus).
  - **Teilen / Herausnehmen** (`_with_translations()`): „In Profilen aktivieren …“ in Default teilt die
    Übersetzungen der gewählten Mods mit (`_share_entries_by_name`), `_take_out_here` nimmt sie mit heraus – nie
    einzeln. Trenner nehmen sie ohnehin mit (sie steht direkt über der Haupt-Mod).
  - **Löschen** (`_ctx_remove_mods` → `_translations_to_delete`): Werden Haupt-Mods gelöscht, fragt Anvil nach der
    Bestätigung „Übersetzung auch löschen?“ mit den Namen (Standard: Ja). Nein: sie bleibt, die Verknüpfung wird
    gelöst (wie bisher).
- **Folgt der Haupt-Mod** (`anvil/core/translation_follow.py`, Mixin `_mainwindow/translation_follow.py`, Marc
  15.12., erweitert 17.12.): Haupt-Mod aus → jede ihrer Übersetzungen ist aus (sonst bricht sie das Spiel, z. B.
  Redscript-Ersatzdateien) und steht in der Merk-Liste `<Profil>/translations_resting.json` – auch eine, die nie
  an war; geht die Haupt-Mod an, gehen die gemerkten mit an. Bei eingeschalteter Haupt-Mod selbst ausgeschaltet
  bleibt aus, bis die Haupt-Mod einmal aus und wieder an geht; Ketten folgen bis zum Ende.
  Ein Wächter statt jeder Schalt-Stelle:
  - `_translations_follow_here()` am Ende von `_write_current_modlist()` (offenes Profil; Einträge und Zeilen
    ziehen mit; was dort `_owner_forbidden` ist, bleibt gemerkt, aber aus). Danach gilt eine geteilte Übersetzung
    als erzwungen (`_shared_forced`), solange ihre Haupt-Mod hier an ist – „aus“ nimmt sie dann heraus wie jede
    geteilte Mod; ist die Haupt-Mod aus, ist sie es nicht (so auch in `_split_shared`).
  - `_translations_follow_all()` am Ende von `_sync_all_profiles()` – nach `_enforce_owners` und
    `_body_shared_wins`, mit derselben Besitz-Regel (`_translations_forbidden()`), auch wenn das Spiel läuft (der
    Abgleich schreibt dann ja auch). Schaltet der Abgleich eine geteilte Übersetzung ohne Haupt-Mod an, schaltet der
    Wächter sie gleich wieder aus (und merkt sie); `_sync_all_profiles()` vergleicht den Stand vor/nach
    (`_profile_states()`) und meldet ein Profil nur, wenn sich netto etwas geändert hat. Log
    `translation.follow_fixed` und Redeploy (`_translations_followed()`) nur, wenn eine Übersetzung, die der Wächter
    umgeschaltet hat, jetzt anders steht als vor dem Abgleich (`_translations_net()`), sonst gäbe es das bei jedem
    Abgleich. Gesichert
    (`_translation_backup`, einmal je Instanz und Sitzung) wird vor dem ersten Schreiben – nicht, wenn der Wächter
    nur zurücknimmt, was der Abgleich eben geschrieben hat. Scheitert die Sicherung, schaltet er trotzdem aus (eine
    Übersetzung ohne Haupt-Mod bricht das Spiel), aber nichts wieder an – Warnung `translation.backup_failed_follow`
    einmal; kein neuer Versuch, bis `_translation_backup()` gelingt (automatisches Verknüpfen, Reihenfolge richten beim Laden; nicht das Verknüpfen
    von Hand) oder Anvil neu startet
    (`_translation_follow_backup()`); andere Sicherungen (Kleiderschrank, Teilen …) heben das Scheitern nicht auf. Bleibt
    so (oder wegen der Besitz-Regel) ein Glied einer Kette aus, gehen die Übersetzungen dahinter mit aus.
    Nicht neu gemerkt (also nicht mit angeschaltet) wird, was im Profil einem anderen Profil gehört oder dort
    einzeln aus Default herausgenommen ist (Ausnahme, Haupt-Mod kommt hin: `_translations_taken_out()`, auch ohne
    Trennung; beides über `_translations_forbidden()`, für das offene Profil in `_translations_follow_here()`);
    schon Gemerktes bleibt gemerkt. Nicht mehr Geteiltes (Teilen aus, in Default aus) folgt dagegen wie jede
    Übersetzung der Haupt-Mod. Gesichert wird nur, wenn sich An/Aus ändert – nicht für die Merk-Liste allein.
  - Ohne Teilen läuft kein Abgleich: dann `_translations_follow_load()` beim Laden (`_split_translations()`), nicht
    solange das Spiel läuft; mit Teilen nur, wenn eben neu verknüpft wurde (der Abgleich lief vor dem Verknüpfen) –
    dann zieht auch `_shared_forced` nach (`_translations_forced()`).
  - Anschalten ohne eingeschaltete Haupt-Mod verweigern Reiter „Übersetzung“, Haken einer sichtbaren
    Übersetzung und „Aktiviere Ausgewählte“ (auch „… alle“, „… im Trenner“; geht die Haupt-Mod mit an – auch über
    eine Kette gemerkter Übersetzungen –, ist es erlaubt; eine von der Körper-Sperre gesperrte Haupt-Mod zählt nicht) – `_translations_need_main()`, Toast `translation.main_off`, gehört die Haupt-Mod einem anderen
    Profil `translation.main_elsewhere`; die Übersetzung bleibt aus und gemerkt (ihre Haupt-Mod ist ja aus).
  - Die Merk-Liste steht in der Sicherung (`backup_io`; ein Profil ohne sie in der Sicherung wird beim
    Zurückspielen geleert); CSV-Import leert sie für das offene Profil, „Übersetzungen“ aus (Einstellungen)
    in allen Profilen; Umbenennen zieht sie mit, Löschen und Lösen nehmen die Namen heraus (`_translations_unrest()`); gibt es keine
    Verknüpfung mehr, leert der Wächter alle Merk-Listen.
- Schalter im Reiter = Weg des Hakens: aus Default Geteiltes (`_shared_forced`) lässt sich nur ausschalten (nimmt
  es aus dem Profil heraus). Bei getrennten Profilen geht es dann nur über Default wieder an (Toast); ohne
  Trennung schaltet der Haken sie als eigene Mod an (wie in der Liste). Gesperrt für Körper anderer Familien,
  danach Konflikte neu. Geht es nicht, springt der Schalter zurück.
- Vorschlag: CamelCase wird zerlegt; Übersetzungen (`looks_like_translation`) sind keine Kandidaten; Füllwörter wie
  Archiv/Skript/Stimme/Ergänzung zählen nicht; Gleichstand → kürzerer Name. Sprache nur abgesetzt („DE - …“,
  „… - German“, „[FR]“) oder neben einem Übersetzungswort – „French Glam …“, „CZ Scorpion“ sind keine.
- Versionen: führendes „v“ und Leerzeichen zählen nicht; leeres `translationSeen` → kein ⚠.
- Zähler (bewusst so): Trenner zählen sichtbare Zeilen (ohne Übersetzungen, wie Presets/Kleiderschrank), „aktiv x von
  y“ zählt alles, was ins Spiel geht – Übersetzungen eingeschlossen.

## 6j. Suche mit Auswahl (`anvil/core/mod_search.py`, `_mainwindow/search.py`, seit 15.12.2026)

- Nur bei **Profile trennen**: Knopf `#modSearchScope` vorn **im** Suchfeld (wie eine Browser-Adressleiste): Der
  Rahmen `#modSearchBox` (`_search_box`) hält Knopf, Strich `#modSearchDivider` (`_search_divider`, 1 px, nur mit
  Knopf sichtbar) und Feld; `_search_setup()` gibt den Rahmen zurück (beide Aufbauten). Wahlen (`SCOPES`): Überall (`all`),
  Dieses Profil (`profile`), Kleiderschrank: Wo liegt sie? / Wohin geht sie? (`wardrobe_place`/`wardrobe_targets`,
  nur mit Kleiderschrank), Von Default weitergeleitet (`shared`), Presets (`presets`, nur bei Spielen mit Presets).
  Gemerkt in QSettings `ModList/search_scope`. Ohne Trennen sind Knopf und Strich weg; der Rahmen sieht dann aus
  wie das alte Feld.
- Fokus: Nach FocusIn/FocusOut von Feld oder Knopf setzt `_search_box_focus` (per `singleShot(0)`, erst dann steht
  der Fokus fest; ein offenes Menü nimmt ihn dem Feld nicht) am Rahmen `fieldFocus = Feld oder Knopf hat Fokus`
  und poliert neu – nicht `focus`, das ist eine feste, nur lesbare Qt-Eigenschaft. Der Knopf hat den Eventfilter
  nur dafür (keine Größen-Behandlung). Bildschirmleser: `setAccessibleName` mit vollem Namen. `:hover` und `[fieldFocus="true"]`
  am Rahmen ersetzen die Kante, die sonst `QLineEdit:hover/:focus` zeichnet.
- **Dieses Profil** und die drei **Mit Update**-Wahlen filtern die Liste (und den Kleiderschrank) selbst
  (`_search_list_text` → `_on_filter_changed`, `_search_box_scope` = False). Alle anderen Wahlen
  lassen die Liste ungefiltert und zeigen Treffer in der Box `SearchPopup` (`anvil/widgets/search_popup.py`):
  Kind des Hauptfensters (kein eigenes Fenster – Wayland), nimmt nie den Fokus; Tasten über einen Eventfilter am
  Suchfeld (↑/↓, Enter, Esc; Strg+K per `ShortcutOverride` vor dem Textfeld). 150 ms Verzögerung beim Tippen
  (Enter/Pfeile während der Wartezeit suchen sofort; Linksklick ins Feld bei zugeklappter Box und Text darin
  öffnet sie wieder, `_search_reopen`), höchstens 150 Zeilen + „… N weitere“
  (`row_limits`: reicht der Platz nicht, bekommt der Kleiderschrank mindestens ein Drittel).
- `mod_search.search(Source, text, scope)` rechnet ohne Qt. `Source` baut `_search_source`: Namen/Autoren/Presets/
  Frameworks einmal je geladener Liste (Zwischenspeicher, `_search_reset` leert ihn), Reihenfolgen, an/aus, Besitzer,
  Weiterleitungen und Kleiderschrank bei **jedem** Tippen frisch. Überall: je Profil nur eigene Mods
  (`mod_owners.owns`), ohne Kleidung, Presets, Frameworks, fremde Einträge und den versteckten Kleiderschrank-Trenner;
  geteilte Mods erscheinen dadurch nur bei Default. Die Suche schneidet nichts ab; gekürzt wird nur in der Box.
- Gefunden wird nach Anzeigename, **Ordnername** und Autor (alle Wörter müssen vorkommen). Ein Trenner, Unter-Trenner
  oder Fach als Treffer bringt alle seine Mods als eingerückte Zeilen mit (ein Hauptfach wie „Kopf & Gesicht“
  auch die Kleider seiner Unterfächer, `Source.subgroups` aus `wardrobe_groups.tree`; Zusätze stehen dort direkt nach
  ihrer Haupt-Mod, nicht in ihrem eigenen Fach). Eine passende Haupt-Mod bringt ihre Zusätze als eingerückte Zeilen mit
  (`Source.addons`, 6g „Zusätze“); passt nur der Zusatz, steht er allein. Minus-Wörter gelten auch für diese
  mitgebrachten Zeilen (`_minus_free`: kein Minus-Wort in Name, Ordner, Autor). Der Ordnername gilt seit 15.12. auch im
  normalen Listenfilter (`proxy._entry_matches_filter`).
- Wahl: Sprung ins Profil (wie ein Klick auf die Profil-Leiste), `ModListView.reveal_mod` klappt Trenner,
  Unter-Trenner und Gruppe über der Mod auf (bei einem Trenner-Treffer nichts darüber). Verknüpfte Übersetzung →
  ihr Original. Unsichtbar (Filter) → Toast. Kleiderschrank: `WardrobePane.select` (alle Ebenen, sonst „Alle zeigen“).
  Presets: `ModListView.select_preset`. Bei `shared` und `wardrobe_targets` danach `ForwardingDialog`
  (`anvil/dialogs/forwarding_dialog.py`, Tabelle Mod | Profile, bei Trenner/Fach eine Zeile je Mod, bei einer
  Haupt-Mod dazu je Zusatz eine, `forwarding_rows`).
- Kürzel: Strg+K = Suchfeld, Strg+Umschalt+K = Überall. Strg+F bleibt beim Filter.
- **Mit Update** (seit 20.12.2026, `UPDATE_SCOPES`, im Menü unter einem Strich) – keine Box, die Ansicht filtert
  sofort, auch bei leerem Feld; Text grenzt weiter ein:

  | Wahl | Mod-Liste | Kleiderschrank |
  |---|---|---|
  | `updates_all` | nur Mods mit Update | nur Kleidung mit Update |
  | `updates_list` | nur Mods mit Update | normal |
  | `updates_wardrobe` (nur mit Kleiderschrank) | normal | nur Kleidung mit Update |

  `_search_apply_updates` (aus `_on_filter_changed`, also auch nach Profilwechsel und Neuladen; bekannte Namen für
  Minus-Wörter aus `proxy._known_names`, nicht neu gelesen) setzt
  `proxy.set_only_updates` (prüft `row.update_info` – dieselbe Regel wie die Spalte Version, übersprungene Version =
  kein Update) und `WardrobePane.set_search(Query | None)` → `wardrobe_filter.search`: nur Zeilen mit `"update"`, ein
  passender Fach- oder Haupt-Mod-Name bringt deren Kleidung mit Update mit, eine Haupt-Mod ohne Update bleibt als
  Rahmen für ihre Zusätze mit Update (ein passendes Fach bringt die Zusätze auch mit, wenn ein Minus-Wort die Haupt-Mod
  ausschließt), leere Fächer fallen weg, bei der Suche ist alles aufgeklappt (der gemerkte Klapp-Zustand bleibt);
  Wechsel auf `updates_all`/`updates_wardrobe` klappt den Bereich auf (`bar.expand`; nicht, wenn er versteckt ist – der Klapp-Zustand gilt für alle Spiele; mit Haupt-Profil nur `updates_wardrobe`, siehe 6l). Hinweis „Nur
  Kleidung mit Update“ bzw. „Keine passende Kleidung mit Update“. Leiste über der Liste: „Nur Mods mit Update“
  (+ Text); ihr ✕ leert das Feld und schaltet auf „Dieses Profil“ zurück. Die Wahl wird gemerkt, gilt aber nach
  einem Neustart nicht (Start mit „Dieses Profil“ – ein Filter, der fast alles versteckt, sähe aus wie verlorene Mods). Kein Nexus-Abruf – Stand der letzten
  Update-Prüfung; Frameworks und Presets bleiben in ihren Bereichen.
- **Leere Trenner fallen weg – bei jedem Filter** (Text, Mit Update, Filter-Knopf; seit 20.12.2026,
  `proxy._row_visible`): Ein (Unter-)Trenner ist nur zu sehen, wenn in seinem Block (bis zum nächsten Trenner;
  beim Unter-Trenner bis zum nächsten Trenner oder Unter-Trenner) eine Mod durchkommt. Passt der **sichtbare** Name
  eines Trenners zum Text (`_sep_name_fits`: nur der Name ohne „_separator“, nur mit echten Suchwörtern – „-wort“
  allein passt auf keinen), kommen alle seine Mods mit (Minus-Wörter und die übrigen Filter gelten für sie weiter);
  ein passender Unter-Trenner hält seinen Trenner. Ist neben dem Text noch ein anderer Filter aktiv, bleibt auch ein
  passender Trenner nur stehen, wenn darunter eine Mod durchkommt. Je Zeile Trenner/Unter-Trenner darüber:
  Zwischenspeicher `_parents` (geleert mit `_ranks`). Weil Qt bei `dataChanged` nur die geänderte Zeile neu
  prüft, filtert der Proxy bei aktivem Filter einmal gebündelt neu (`_refilter_timer`; nicht bei reinen
  Aussehens-Rollen `_LOOK_ROLES`).
- Lage und Breite: Der Eventfilter hängt auch an den Eltern des Suchfelds (`_SearchKeys.watch`, Eigenschaft
  `searchWatched`) – Fenstergröße, Filter-Leiste, Trennlinien legen die Box neu (`SearchPopup.place`), immer unter
  den ganzen Rahmen (`_search_anchor()`, auch in `show_rows`). Der Knopftext „⌕  Name  ▾“ wird nach dem Platz
  gekürzt (Feld behält ≥ 150 px, ganz eng nur „⌕▾“; voller Name im Tooltip) – gerechnet nur aus der Breite der
  Such-Zeile `_search_row`, ihren festen Nachbarn, den Rahmenkanten und dem Strich, nie aus Rahmen, Knopf oder Feld
  selbst (die der Text verändert; sonst schaukeln sie sich auf). Der Rand des Knopfs wird gemessen wie Qt selbst
  (`fm.size(TextShowMnemonic, …)`) – mit `horizontalAdvance` rundet er je nach Text anders und der gekürzte Text
  springt bei jedem Aufruf (in Cyberpunk gemessen). Lange Mod-Namen in
  der Box werden gekürzt (Tooltip voll). Eine Zeile wird nur durch echte Mausbewegung gewählt (ohne Scrollen), nicht weil die Box
  unter dem ruhenden Zeiger aufgeht – Enter nimmt sonst immer die oberste.
- Aussehen nur per QSS: `#modSearchBox` (+ `:hover`, `[fieldFocus="true"]`), `#modSearchBox QLineEdit` (ohne Kante und
  Fläche), `#modSearchDivider`, `#modSearchScope` (flach, `txt2`, Hover in Akzent; `::menu-indicator` aus), `#searchPopup`, `#searchPopupScroll`,
  `#searchPopupInner`, `#searchHit[current="true"]`, `#searchHitIcon`, `#searchHitName` (fett), `#searchHitPlace`,
  `#searchHitEnter`, `#searchPopupEmpty` (auch „… N weitere“), `#forwardingTitle`; Rahmen/Auswahl in Cyberpunk und Cyber-Red überschrieben
  (Cyber-Red: Rahmenkante und Knopf-Hover in `{{r_select}}`).
- **Verfeinern (seit 18.12.2026):** `mod_search.parse_query(text, names)` zerlegt in `Query(words, without, phrase)`:
  `-wort` (Minus am Wortanfang, mehr als nur „-“) schließt aus; heißt einer der `names` genau wie der ganze Text
  (z. B. „-4x- NSFW …“), gilt das Minus nicht. Nur Minus-Wörter: die Box sucht nichts, die Liste blendet nur aus.
  Minus-Wörter prüft auch die Liste nur gegen die eigene Zeile (Name, Ordner, Autor), Pflicht-Wörter dort auch
  gegen Kategorie und verknüpfte Übersetzungen (`query_fits(q, target, own)`). Die Ausnahme „ein Name heißt genau
  so, dann kein Minus“ prüft die Liste mit denselben Namen wie die Box (`mod_search.all_names`, über
  `proxy.set_known_names` aus `_search_known_names`; nur gebaut, wenn ein „-“ im Text steht).
  `query_fits` gilt in der Box und im Listenfilter (`proxy._text_query`, zwischengespeichert je Text und
  Eintragsliste; `set_mod_entries` leert den Speicher, die Liste wird teils an Ort und Stelle geändert). `same_name` vergleicht ohne
  Groß/klein und doppelte Leerzeichen: `Hit.exact`, genaue Treffer (oder Trenner/Fächer mit genauem Kind) stehen
  vorn (stabile Sortierung). Box: Marke `#searchHitExact` „✓ genau“; ohne genauen Treffer oben grau
  `search.no_exact` (`SearchPopup.show_rows(note_text=…)`).
- **In Mod-Liste zeigen** (Knopf `#searchPopupToList` „In Mod-Liste zeigen: Profil“, nur bei `all`/`shared`, auch
  Strg+Enter): gilt für die per **Tastatur** gewählte Zeile (`SearchPopup.list_row`; Überfahren mit der Maus zählt
  nicht, sonst träfe der Weg zum Knopf die unterste Zeile); hat eine eingerückte Zeile keinen Knopf, gilt ihr
  Trenner darüber (die erste nicht eingerückte Zeile, selbes Profil), sonst ist der Knopf weg (z. B. Kleidung, sie steht in keiner Mod-Liste); Zeilen ohne Profil
  (Kleiderschrank) haben keinen Knopf (`show_rows(list_texts=…)`). `_search_to_list` wechselt ins Profil
  (`_search_open_profile`), setzt `_search_in_list` – dann liefert `_search_list_text` den Suchtext auch außerhalb
  von „Dieses Profil“ – und klappt Mod oder Trenner auf (`_search_reveal`, verknüpfte Übersetzung → Original;
  ist sie im Filter nicht zu sehen, Toast `search.not_visible`). Der Listenfilter prüft bei einem Original auch
  Namen und Ordner seiner verknüpften Übersetzungen mit (`proxy.set_translations`, aus
  `_search_translation_names` bei jedem `_on_filter_changed` und nach `entries_changed` über
  `_search_entries_changed`, das bei jedem Filter auch `invalidateFilter` ruft) – nur solche, die wirklich in seiner
  Zeile stehen (Original in der Liste, die Übersetzung selbst nicht; nicht fremd, nicht `_owner_hidden`, keine
  Kette – wie `_translation_links`, das wegen seiner Log-Zeile nicht je Tastendruck läuft); `exact_names` nennt
  dann ihren Namen. Auch die Mods eines Trenner-Treffers haben den Knopf
  (die gefilterte Liste zeigt sie mit ihrem Trenner). Weitertippen
  filtert nur die Liste (Box bleibt zu, Klick ins Feld öffnet sie). Aus: leeres Feld, Wahl wechseln, ✕ der Leiste,
  oder eine Zeile der Box wählen (normaler Sprung, sonst verdeckte der Filter die Zeile).
- Leiste `FilterHint` (`widgets/_mod_list/filter_hint.py`, `#modListFilterHint`, `#modListFilterHintText`) über der
  Liste, solange nach Text oder „Mit Update“ gefiltert wird (`_search_update_hint`, auch nach `proxy.entries_changed`):
  „Nur Mods mit Update“ · „Liste gefiltert: „…“ · Genau so heißt: X“ bzw. „Keine Mod heißt genau so“
  (`proxy.exact_names`: Mods und Trenner nur, wenn der Filter sie zeigt; Trenner mit ihrem Namen ohne Endung). ✕ (`_search_list_off`): im
  Listen-Modus nur Liste frei (Text bleibt für die Box), bei „Dieses Profil“ Suchfeld leeren.
- Ziehen geht auch gefiltert (seit 21.12.2026, Marc: Treffer per Hand in einen Unter-Trenner schieben). Zwischen
  den Treffern liegen versteckte Mods und Trenner; Qt legte vor die **nächste sichtbare** Zeile, die Mod fiele dann
  in einen unsichtbaren Trenner. Darum rechnet `proxy.dropMimeData` bei `has_filter()` die Stelle selbst
  (`_filtered_drop_row`, gezogene Zeilen aus `_rows_in`): direkt **unter die sichtbare Zeile darüber**
  (Trenner/Unter-Trenner → Anfang seines Blocks; ins Leere → hinter die letzte); ganz oben → ab Quellzeile 0 (vor der
  ersten sichtbaren Zeile läge sonst ein versteckter Trenner). Ein gezogener Trenner springt – auch ganz oben – über
  die versteckten Zeilen dahinter bis zur nächsten sichtbaren Zeile oder zum nächsten (versteckten) Trenner – bei einem
  Unter-Trenner auch Unter-Trenner –, sonst schluckte er sie (z. B. freie Mods am Listenanfang); zwischen Gruppen-Kopf
  und versteckte Mitglieder derselben Gruppe kommt nichts (`group_name` der Quellzeilen). Stehen die gezogenen Zeilen
  sichtbar am Stück und wird in oder direkt an diesem Stück losgelassen (eine oder mehrere; bei mehreren zählen nur
  Mods, mitgewählte Trenner bewegt das Modell nicht): nichts (-1, `False`).
  Danach `_refilter_timer`; `_search_entries_changed` filtert bei jedem Filter neu. Versteckte Zeilen bleiben, wo
  sie sind; geschrieben wird wie beim normalen Ziehen (`_on_mods_reordered` → modlist.txt).

## 6k. Spiel-Patches (`anvil/core/game_patch.py`, `_mainwindow/game_patch.py` + `game_patch_logs.py`, seit 16.12.2026, nur Cyberpunk 2077)

Anlass: Always First Equip 2.2.3 (für Patch 2.51) brach auf Spiel 2.50 das Übersetzen **aller** Skripte ab;
am 15.12. liefen auf 2.51 neun Mods nicht (RED4ext lehnte sie ab, VNS stürzte ab). Eingeschaltet über das
Plugin-Attribut `GamePatchWatch = True` (nur `game_cyberpunk2077.py`); BG3 bleibt außen vor.

- **Neueste Version:** offizielle Steam-Neuigkeiten (`ISteamNews/GetNewsForApp`, kein Schlüssel,
  kein fremder Dienst). `patch_from_title()` liest „Patch 2.51 …“, „Update 2.3 …“, „… Update (2.5) is out“;
  Ankündigungen und Vorschauen (coming, overview, REDstreams …) zählen nicht, ein Trailer nur mit „is live“,
  „out now“ o. ä. Datum = erster Beitrag zu dieser Version.
  Einmal am Tag 9 s nach dem Laden der Instanz (`_game_patch_daily`, QSettings `GamePatch/last_check/<Instanz>`,
  gesetzt bei jeder fehlerfreien Antwort, auch ohne erkannten Patch), im Hintergrund-Thread.
  Abschaltbar: Einstellungen → Mod-Liste (`ModList/game_patch_check`, Standard an; der Haken steht nur bei
  Spielen mit `GamePatchWatch`, erklärt in `BaseGame`). Steam-Nummer über `steam_appid()` (Liste → erste).
- **Installierte Version:** RED4ext-Log („Product version: 2.50“). Bei Steam zusätzlich die `buildid` aus
  `appmanifest_1091500.acf`: Sie wird beim ersten Lesen eines neuen Logs gemerkt, samt Zuordnung
  buildid → Spielversion (`builds`). Ist `LastUpdated` jünger als der Start des Logs, hat Steam erst danach
  aktualisiert: dann merkt sich Anvil die buildid des Logs als unbekannt (`BUILD_UNKNOWN`) und trägt nichts
  in `builds` ein. Ist die jetzige buildid dort bekannt, gilt deren Version – so fällt auch
  ein Zurückrollen per Steam auf. Sonst: hat sie sich seit dem Log geändert und ist `LastUpdated` jünger als
  der Patch, gilt das Spiel als aktualisiert (`installed_version`).
- **Vergleich:** `game_key` liest die Nachkommastellen als Bruch: 2.5 = 2.50 < 2.51 < 2.6; 2.3 < 2.31; 2.12 < 2.2.
- **Ablage:** `game_patch.json` pro Instanz: `patch` (Version, Datum), `log` (mtime, Version, buildid),
  `builds` (buildid → Version), `seen` (gelesene Logs mit mtime; weggeräumte fallen heraus), `fw_ok`
  (Framework → Spielversion, mit der es laut Log lief), `file_versions` (Dateiversion → Spielversion, für CET).

### Empfindliche Mods und die Frage vor dem Update
- `sensitivity()`: `red4ext/plugins/**.dll` → „dll“, `r6/scripts/**.reds` → „script“, sonst nichts
  (Archive, Texturen, Lua brechen nicht). Frameworks gelten immer als empfindlich.
- Die Mod-Update-Prüfung merkt sich zur neuesten Datei `newestUploaded` und `newestGameVersions`
  (Spielversionen aus Name und Beschreibung, `mentioned_versions`; Mod-Versionen wie 2.2.3 zählen nicht) –
  ohne zusätzliche Nexus-Abfragen. Fehlt das Datum (alte Prüfung), zählt `nexusUpdated`.
  Frameworks: `FwResult.uploaded` und `FwResult.mentions` (genannte Spielversionen der Hauptdatei). Ein
  Framework gilt für einen Patch als bereit, wenn seine Hauptdatei nach dem Patch hochgeladen wurde oder
  den Patch (bzw. eine neuere Version) nennt (`mentions_game`).
- `update_risk()`: nur wenn das Spiel älter als der neueste Patch ist **und** die Mod empfindlich ist
  **und** (Datei nach dem Patch hochgeladen **oder** nennt eine Version zwischen installiert und Patch).
- Fragen (Standardknopf „Nicht holen“): `_update_get_entry(entry, ask_game=True)` (Rechtsklick, Update-Symbol,
  Kleiderschrank), `_fw_update_get` vor dem Framework-Fenster. „Alle Updates holen“: `UpdateItem.game_risk` –
  solche Zeilen stehen anfangs aus, Hinweis oben im Fenster; bleiben sie aus, nennt die Glocke sie danach
  (`_updates_batch_game_skipped`). Der Stapel ruft `_update_get_entry(..., ask_game=False)`.

### Sanduhr: Mods, die beim letzten Start nicht liefen
- Nach dem Spiel (`_unlock_ui` → `_game_patch_after_game`, 1,5 s später) und beim täglichen Lauf:
  jedes noch nicht gelesene `red4ext/logs/red4ext-*.log` und `r6/logs/redscript_rCURRENT.log` aus
  Spielordner und `.overwrite` (`_fw_log_roots`).
- RED4ext: „Loading plugin from '…\red4ext\plugins\X\Y.dll'“ + „is incompatible with the current patch“ →
  `owners()` sucht die Mod, die diese Datei mitbringt (Groß/klein egal, eingeschaltete zuerst) →
  `waitsForGame = <Version>`, `waitsReason = dll`, `waitsSince = <Patch-Datum>`, `waitsFile = <fileid>` in der meta.ini.
  „has been loaded“ mit gleicher oder neuerer Version nimmt sie weg (im selben Durchgang markiert und wieder
  gelaufen: keine Meldung). Wartet die Mod schon und läuft wieder eine andere Datei nicht, wird nur
  `waitsFile` auf diese Datei gesetzt (keine neue Meldung). `waitsFile` merkt sich nur eine Datei, die vor
  dem Start des gelesenen Laufs installiert war (`installDate` ≤ Start), sonst lief noch die vorige.
- redscript: `[ERROR …] At …\r6\scripts\….reds:Zeile` → `waitsReason = script`. Ein vollständiger Lauf
  („Compilation complete“) nimmt die Sanduhr eingeschalteter Mods weg. Version = die des letzten RED4ext-Laufs,
  der **vor** dem redscript-Lauf begann (Startzeit aus der ersten Zeile beider Logs – RED4ext schreibt bis
  zum Spielende, seine Änderungszeit ist das Ende der Sitzung).
- Logs einer älteren Spielversion als der installierten ändern nichts. Zurück auf das alte Spiel (2.51 → 2.50)
  lässt die Sanduhr stehen: Die Mod wartet weiter auf ein Update für 2.51.
- Anzeige: `ModRow.game_wait` → `game_wait.svg` in der Spalte „Version“ (das Update-Symbol hat Vorrang,
  der Tooltip nennt dann beides). `game_wait_ready()` in `rows.py`: „update“ = ein Update kam nach
  `waitsSince` (Tooltip „Update für <Version> ist da“); „installed“ = die installierte Datei ist nicht die,
  die nicht lief (`waitsFile`), und kam nach dem Patch (Tooltip „… ist installiert, nächster Start zeigt es“) –
  beide zählen für „alle wartenden Mods haben ein Update“. Wurde die Sanduhr gesetzt, bevor Anvil den Patch
  kannte, trägt `_game_patch_fill_since` das Datum nach. Die Zeile wird über `mod_entry_to_row` ganz erneuert.
  Die Sanduhr ist kein Knopf: `_update_icon_row` und `_update_symbol_clicked` reagieren nur bei `update_info`. Neue Sanduhren kommen gesammelt in die Glocke.
- Frameworks „liefen“ (`fw_ok`): RED4ext nach „RED4ext has been successfully initialized“, Plugins laut „has been loaded“ (Name oder Datei),
  redscript nach „Compilation complete“, CET über „Game version 3.0.88.x“ im letzten Startabschnitt des
  CET-Logs (über `file_versions`; steht dort „Unsupported game version“, zählt er nicht). Die Zeit im
  redscript-Log wird ohne Systemsprache gelesen (englische Monatsnamen, Qt stellt die Sprache um).

### Hinweise und die Frage vor dem Spielstart
- Neuer Patch (einmal pro Patch, `GamePatch/announced/<Instanz>`): Glocke + Fenster mit den Frameworks, die noch
  kein Update nach dem Patch-Datum haben – außer denen, die laut `fw_ok` schon mit ihm liefen, und außer
  Frameworks ohne Programmteil (`framework_sensitive`: keine DLL/ASI/EXE, z. B. Native Settings UI) –, dazu
  die Zahl eingeschalteter Mods mit RED4ext-Plugin ohne Update nach dem Patch und der Steam-Tipp
  „Nur aktualisieren, wenn ich das Spiel starte“. Läuft die Framework-Prüfung gerade, wartet die Meldung auf
  ihr Ende. Fehlt das Datum, startet Anvil sie einmal (`_game_patch_fw_asked`, nur mit `_updates_allowed`;
  nach jeder fertigen Framework-Prüfung gesetzt)
  und meldet danach (`_game_patch_announce_later`; `_on_fw_updates_done` ruft `_game_patch_refresh`).
- Einmal „alle Frameworks bereit“ (`GamePatch/fw_ready/…`) und „alle wartenden Mods haben ein Update“
  (`GamePatch/mods_ready/…`, auch auf dem neuen Patch selbst; `_on_updates_done` ruft `_game_patch_refresh`).
- Fehlt beim Framework-Update das Datum, fragt Anvil vorsichtshalber.
- **Spielstart** (Launch-Guard `_launch_allowed`: erst `_default_launch_blocked`, dann `_game_patch_launch_ok`): Steht in der appmanifest
  ein wartendes Update (`StateFlags & 2` oder `TargetBuildID ≠ buildid`), fragt Anvil, solange Frameworks fehlen
  („Nicht starten“ vorgewählt). Weiß Anvil den Patch nicht, fragt es vorsichtig ohne Liste. Nur beim Spiel
  selbst (`selected_binary() == GameBinary`, kein `GameLaunchViaProton`) – eigene Werkzeuge, REDprelauncher
  und Steam offline (keine Vormerkung) fragen nicht. Nur Steam; GOG/Epic nur der Hinweis.
- Grenzen: Manche Frameworks mit DLL brauchen gar kein Update (z. B. Input Loader) – bis zum ersten Start auf
  dem neuen Patch stehen sie zu Unrecht in der Liste; Abstürze wie VNS (geladen, dann „Failed to find the address“)
  erkennt das Log nicht.

## 6l. Haupt-Profil, Kleiderschrank-Profil, Körper-IDs (`anvil/core/main_profile.py`, `body_memory.py`, `wardrobe_places.py`, `wardrobe_ids.py`, seit 21.12.2026, nur Cyberpunk 2077)

Gilt nur bei getrennten Profilen (6d) und nur für Spiele ohne `plugins.txt`, deren Plugin
`GameModsInSeveralProfiles` setzt (heute Cyberpunk; `_MainProfileMixin._main_on()`). Andere Spiele
behalten Kopplung und Teilen (6c/6d) unverändert – der Code dafür bleibt.

- **Haupt-Profil = die Liste, die ins Spiel geht.** Kein echtes Profil: liegt neben dem Profil-Ordner in
  `.haupt/` (`main_dir()`; bei einem eigenen Profil-Ordner `.haupt-<Ordnername>`, damit zwei Instanzen sich
  keins teilen; ein verlinkter Profil-Ordner zählt am Ziel des Links), mit `modlist.txt` + `active_mods.json`,
  geschrieben nur von `main_profile.rebuild()` über `write_plain_modlist()`. Ausgerollt wird es über den
  Profilnamen `main_profile_name()` = `../.haupt` (alle Ausroll-Wege lesen `profiles_dir / profile_name`).
- **Aufbau (`compute()`):** Default zuerst (gewinnt immer), dann die fürs Spiel aktivierten Profile in der
  Reihenfolge der Profil-Leiste (`profiles_order.json`), das obere gewinnt; das Profil „Kleiderschrank“
  immer zuletzt (`wardrobe_last()`). Je Profil nur eingeschaltete Mods und die Trenner, unter denen etwas
  an ist. Eine Mod, die ein höheres Profil schon bringt, kommt nicht noch einmal.
- **Aktivierte Profile:** `.profiles/Default/main_profile.json` (`active`), damit es mit in die Sicherung
  geht. Ihr Dasein ist der Schalter (`in_use()`): „Auch in Profil“ (6d) gilt nicht mehr. Mit
  `use_main_profile=false` in der `.anvil.ini` ruht sie als `main_profile.json.off` (`pause()`), beim
  Wiedereinschalten kommt sie zurück. Schalter „Im Spiel“ an jeder Profil-Karte (Aufbau mit Kästen); im
  gewohnten Aufbau per Rechtsklick auf den Reiter („Im Spiel“, „Haupt-Profil ansehen“), ein Punkt ● vor
  dem Namen zeigt, was ins Spiel geht.
- **Ansicht:** Karte „Haupt-Profil“ ganz oben, nur ansehen (kein Ziehen, Schalten, Rechtsklick-Ändern;
  Installieren springt ins offene Profil zurück). Über ▾ neben PROFILE ausblendbar (QSettings
  `profiles/main_hidden`). Neuaufbau vor jedem Start und nach jeder Änderung.
- **Spiel-Einstellungen** (local INIs) gehören dem Haupt-Profil (`.haupt/game_settings`).
- **Kopplung entfällt:** „Koppeln mit“, „In Profilen aktivieren“, „Auch in Profil“ und das Fenster
  „Default für neues Profil“ sind im Haupt-Profil-Modus aus. Jede Mod gehört genau einem Profil.
- **Körper (`body_memory.py`, `_mainwindow/body_sleep.py`):** Alle Körper liegen in Default, nur der
  eingeschaltete steht in der Liste, „Alle zeigen“ holt die anderen grau zurück. Je Körper merkt
  `Default/body_memory.json` das An/Aus der übrigen Default-Mods (ohne Kleidung, Körper, Trenner).
- **Kleiderschrank als Profil (`_mainwindow/wardrobe_profile.py`):** festes Profil „Kleiderschrank“ ganz
  unten (`wardrobe_last()`, nur mit Haupt-Profil), nicht verschieb-/lösch-/umbenennbar, ohne eigene Karte
  bzw. eigenen Reiter, besitzt alle Kleidung. Der Ordnername bleibt deutsch, gezeigt wird `tr("wardrobe.title")`. Fächer sind Trenner, Unter-Fächer
  Unter-Trenner, Zusätze stehen unter ihrer Haupt-Mod; Plätze in
  `.profiles/Kleiderschrank/wardrobe_places.json`, Regeln in `wardrobe_places.py`. Angezeigt wird er als
  Bereich unter der Mod-Liste (`_mainwindow/wardrobe_pane_main.py`), der beim Aufklappen bis unter die
  Suche reicht; er liest und schreibt direkt `Kleiderschrank/active_mods.json`. „Fach umbenennen“ im
  Bereich benennt das Fach um wie ohne Haupt-Profil (`rename_state`, Filter, Log) und danach seinen Trenner
  (`_wardrobe_group_separator()` → `_rename_mod_folder_to(…, wardrobe_check=False)`, Ordner =
  `folder_part()`, „/“ erlaubt); die gemerkten Plätze ziehen mit; scheitert der Ordner, geht das Fach zurück.
  Zwei Fächer mit demselben Ordner-Teil („A/B“ und „A-B“) lehnen Umbenennen (Fach-Fenster und
  Trenner in der Liste, `_wp_rename_blocked`) und „Neues Fach“ ab (`wardrobe_groups.folder_taken()`);
  `_wp_sync` legt dafür kein zweites Fach an. Die stille Nummer gleichnamiger Trenner (`~2`) gehört nicht zum Fachnamen
  (`wardrobe_places.bare()`); ein Fach, das selbst auf „~Zahl“ endet, bekommt im Ordner „-Zahl“.
  „Mit Update – alle“ klappt den Bereich nicht auf (er deckte die gefilterte Liste zu), nur „nur
  Kleiderschrank“.
- **Körper-IDs (`wardrobe_ids.py`, Datei `.profiles/Kleiderschrank/wardrobe_ids.json`):** je Körper die
  Kleidung, die dazugehört, und ihr gemerktes An/Aus. Körperwechsel speichert den alten Stand und holt den
  neuen; fremde Kleidung ist versteckt. Rechtsklick → Kleiderschrank → „Gehört zu Körper …“; „?“-Kleidung
  fragt einmal das Fenster `dialogs/wardrobe_ids_dialog.py`.
- **ACU-Presets:** keine eigene Leiste im Haupt-Profil-Modus; Frage „Als ACU-Preset installieren?“ nur bei
  Paketen mit Preset **und** anderem Inhalt; Downloads-Rechtsklick „Als ACU-Preset installieren“.
- **Umstieg:** Beim ersten Start mit getrennten Profilen schaltet sich das Haupt-Profil von selbst an und
  das Profil „Kleiderschrank“ wird angelegt (mit Sicherung). Was in Default an ist, geht danach ins Spiel.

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
- Jedes Profil hat seine eigene `<Profil>/modlist.txt` (7d); `.profiles/modlist.txt` ist die
  Reihenfolge von Default für ältere Anvil-Versionen

### Fehlende modlist.txt (`ensure_global_modlist`, seit 28.11.2026)
- `_apply_instance` ruft im Standardpfad `mod_list_io.ensure_global_modlist()`
  (BG3 kehrt vorher zurück). Fehlt `.profiles/modlist.txt`, wird sie aus allen
  Ordnern in `.mods/` angelegt, alphabetisch, Trenner eingeschlossen.
- Der Aktiv-Status bleibt bei `active_mods.json` — in einer leeren Liste gälten
  alle Mods als neu und damit als aktiv.
- Eine alte `.profiles/<Profil>/modlist.txt` (aus Versionen vor der gemeinsamen
  Liste) wird dabei NICHT gelesen; die frühere Migration `migrate_to_global_modlist`
  ist entfernt, weil sie bei fehlender globaler Liste alte Profil-Dateien
  zurückholte und `active_mods.json` aller Profile überschrieb. Danach stellt
  `ensure_profile_modlists()` auf eine Reihenfolge pro Profil um (7d).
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
  (Ausnahme: die automatische Sicherung des Kleiderschranks räumt nicht auf, 6g)
- Dateizeiten vor 1980 (kann ZIP nicht) brechen das Anlegen nicht ab (`strict_timestamps=False`)
- Die Sicherung vor der Umstellung auf eine Reihenfolge pro Profil (7d) löscht keine älteren
- Alte Fassungen ersetzter Mods (Abschnitt 10.16) liegen als ganze Ordner in `Mod-Updates/` darunter;
  sie zählen nicht zu den 10 Sicherungen und werden nie von selbst gelöscht

### Inhalt der ZIP
| Eintrag in der ZIP | Quelle |
|---|---|
| `anvil-backup.json` | Formatkennung `{"version": 3}` (auch wenn es noch keine Reihenfolge gibt); 3 = mit Reihenfolge pro Profil |
| `profiles/modlist.txt` | `.profiles/modlist.txt` (Reihenfolge von Default, für ältere Versionen) |
| `profiles/<Profil>/modlist.txt` | Reihenfolge des Profils (7d) — nur nach der Umstellung, vorher wären es alte Dateien |
| `profiles/framework_state.json` | Framework-Zustand `.profiles/framework_state.json` |
| `profiles/frameworks.txt` | Framework-Liste für alle Profile, An/Aus und Reihenfolge (6) |
| `profiles/<Profil>/active_mods.json` | Aktiv-Status **jedes** Profils; verlinkte oder ungültige Profilordner werden ausgelassen (`safe_profile_directory()`) — gilt für alle Profil-Einträge |
| `profiles/<Profil>/plugins.txt` | Plugin-Reihenfolge und An/Aus des Profils |
| `profiles/<Profil>/groups.json` | Mod-Gruppen des Profils |
| `profiles/Default/shared_mods.json` | Mods aus Default für andere Profile (6c) |
| `profiles/Default/mod_owners.json` | Profile trennen: welche Mod welchem Profil gehört (6d) |
| `profiles/Default/wardrobe.json` | Kleiderschrank: Trenner, Gruppen, Kleidung, Wahl von Hand, Körper je Profil, Zusätze (6g; Zurückspielen allein macht einen Abgleich nicht rückgängig, siehe 6g „Zurück“) |
| `profiles/Default/main_profile.json` (bzw. ruhend `.off`), `profiles/Default/body_memory.json` | Haupt-Profil: Profile „Im Spiel“, An/Aus je Körper (6l) |
| `profiles/Kleiderschrank/wardrobe_ids.json`, `…/wardrobe_places.json` | Körper-IDs und Fächer der Kleidung (6l) |
| `profiles/profiles_order.json` | Reihenfolge der Profil-Leiste – bestimmt mit Haupt-Profil, welches Profil gewinnt (6l) |
| `profiles/<Profil>/translations_resting.json` | Übersetzungen, die mit ihrer Haupt-Mod angehen (jede einer ausgeschalteten Haupt-Mod, 6i) |
| `profiles/<Profil>/game_settings/<Datei>` | Kopie der Spiel-Einstellungen des Profils („Lokale INIs", Abschnitt 7c) |
| `categories.json` | Kategorien der Instanz |
| `properties.json` | eigene Eigenschaften der Instanz |
| `mods/<Mod>/meta.ini` | meta.ini jeder Mod und jedes Trenners (verlinkte Mod-Ordner bekommen beim Wiederherstellen keine) |
| `mods/<Mod>/fomod_choices.json` | gewählte FOMOD-Optionen der Mod (wie meta.ini) |

Nicht enthalten: Mod-Dateien, Downloads, `.anvil.ini` (Pfade), `.crash_help/` (Crash-Helper; Wiederherstellen beendet ein laufendes Halbieren, 6f), Fenster- und Filter-Zustand
(QSettings), Trenner-Zustand pro Profil (`ui_state.json`), Caches (`.modindex.json`,
`nexus_categories.json`, `nexus_requirements.json`, `framework_cache.json`, `framework_updates.json`, `game_patch.json` – die Sanduhr selbst steht in der `meta.ini` und ist damit gesichert), die echten Spiel-INIs im Dokumente-Ordner des Spiels
(`gameDocumentsDirectory()`, z. B. „My Games" im Prefix — nur die Kopien in den Profilen), die
BG3-eigenen Dateien (`bg3_modstate.json`, `bg3_separators.json`, `.data_overrides`) und
das errechnete Haupt-Profil `.haupt/` (wird nach dem Zurückspielen neu gebaut).

### Wiederherstellen
1. Erst wird die ganze ZIP gelesen — jede JSON-Datei, die geschrieben würde, muss gültig sein und den
   Typ haben, den ihre Lese-Funktion erwartet (`_JSON_TYPEN`: `active_mods.json`, `categories.json`,
   `properties.json`, `translations_resting.json` Liste; `groups.json`, `fomod_choices.json`, `framework_state.json`,
   `shared_mods.json`, `mod_owners.json`, `wardrobe.json` Objekt;
   INIs in `game_settings/` werden nicht geprüft) — und der neue
   Stand samt jetziger Reihenfolge und Aktiv-Listen ausgerechnet, dann geschrieben. Reihenfolge und
   Aktiv-Listen werden nach dem Schreiben nachgelesen (`mod_list_io` fängt Schreibfehler selbst ab). Scheitert das Lesen (`BadZipFile`, `zlib.error`, `OSError`, `ValueError`,
   `TypeError`, `RuntimeError`, `NotImplementedError`), ist nichts verändert → Meldung `toast.backup_restore_failed`.
   Scheitert erst das Schreiben, wird trotzdem neu geladen → Meldung `toast.backup_restore_partial`.
   Beides kommt als `RestoreError` (mit `teilweise` und `einstellungen`). Erfolg liefert
   `RestoreResult` (`mit_reihenfolge`, `einstellungen` = Profil → Namen der Spiel-Einstellungen,
   die aus der Sicherung in die Kopie geschrieben wurden; auch bei einem Fehler mittendrin). Geschrieben werden nur Einträge, die in der ZIP stehen — ältere Sicherungen ohne die
   neuen Dateien lassen diese unberührt. Ausnahme: Die jetzige `mod_owners.json` verliert ihr
   `known`, auch wenn die Sicherung keine enthält (6d); jedes Profil, dessen An/Aus zurückkommt, bekommt
   seine `translations_resting.json` aus der Sicherung oder eine leere (sonst schaltete der Wächter, 6i,
   eine dort ausgeschaltete Übersetzung wieder an). `also` (Mods in mehreren Profilen) kommt mit
   der Datei zurück und übersteht das folgende `auto_sort()`.
2. Reihenfolge und Aktiv-Status werden über `mod_list_io` geschrieben (`write_profile_modlist`
   mit `propagate=False`, `write_active_mods`; ohne Profil Default `write_global_modlist`), nie als
   Rohkopie. Jedes Profil bekommt seine gesicherte Reihenfolge, zusammengeführt mit seiner jetzigen;
   eine Sicherung mit Format unter 3 gibt jedem Profil die gemeinsame (`profiles/modlist.txt`) —
   damals galt sie für alle. Bei Format 3 bekommt ein Profil, das die Sicherung kennt, aber ohne eigene
   Liste, ebenfalls die gemeinsame; ein Profil, das sie gar nicht kennt (später angelegt), behält
   seine Reihenfolge. Default schreibt die gemeinsame Liste mit,
   auch das wird nachgelesen.
3. Mods, die erst nach der Sicherung dazukamen, bleiben hinter ihrem bisherigen Vorgänger (meist also
   unter ihrem Trenner; hat der Vorgänger den Trenner gewechselt, wandert der Mod mit) und behalten in
   jedem Profil ihren An/Aus-Zustand (`_merge_order`).
   Enthält die Sicherung keine Reihenfolge (Instanz war beim Sichern neu), bleiben jetzt aktive Mods an;
   was in der Sicherung an war, geht zusätzlich an.
4. Profile und Mods, die es nicht mehr gibt (gelöscht, umbenannt), werden übersprungen — sie kommen
   weder in die modlist.txt noch in eine active_mods.json zurück (sonst meldet der Deployer sie als
   „folder missing"), und es werden keine Ordner für sie angelegt. ZIP-Namen mit `""`, `.` oder `..`
   als Teil werden übergangen.
5. `groups.json`, `properties.json`, `fomod_choices.json`, `shared_mods.json`, `wardrobe.json` kommen 1:1 zurück,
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
   `fomod_choices.json`, `shared_mods.json`, `mod_owners.json`, `wardrobe.json`, `translations_resting.json` werden in `backup_io` nicht beschrieben. Bei `meta.ini` werden nur
   verlinkte Mod-Ordner übersprungen; eine verlinkte `meta.ini` in einem echten Ordner und eine
   verlinkte `categories.json` werden wie bisher durchgeschrieben (`write_bytes` folgt dem Link).
6. `framework_state.json`: nur für Frameworks, die jetzt installiert sind
   (`get_installed_frameworks()`, vom MainWindow als `frameworks=` übergeben), und nur `active`.
   `version` beschreibt die jetzigen Dateien, `locked` bleibt unverändert stehen; ein Framework ohne jetzigen
   Eintrag bekommt `locked: false` (wie frisch installiert). Alle anderen Einträge bleiben, wie sie
   sind. Ist die jetzige Datei unlesbar oder kein Objekt,
   gilt sie wie in `framework_state.load()` als leer.
   `frameworks.txt` (`_merge_fw_liste`): die jetzige Liste behält Reihenfolge und neue Einträge, nur
   An/Aus der jetzt installierten Frameworks kommt aus der Sicherung. Ältere Sicherungen ohne
   `frameworks.txt` liefern An/Aus aus `active` in `framework_state.json`.
7. Vor dem Spiel: Kategorien, Eigenschaften und Gruppen neu laden, Filter zurücksetzen, Liste neu laden.
8. Echte Spiel-Einstellungen (nur `_restore_backup` → `_restore_live_settings`, nicht `backup_io`):
   Besitzer der echten Dateien bestimmt `live_owner()` (Marker-Pfad; ohne Marker das Profil, das ins
   Spiel geht – `_deploy_profile_path()`, in gekoppeltem Default das gekoppelte (6d) – wie in `_switch`; Marker `-`/leer → niemand, dann bleibt das Spiel unberührt). Andere Profile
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
10. Sicherungen bis v1.9.0 enthalten nur die alte Profil-`modlist.txt` aus der Zeit vor der gemeinsamen
   Liste. Die wird NICHT zurückgeschrieben (nur Format 3 liest Profil-Listen); die Reihenfolge bleibt wie
   sie ist, Meldung `toast.backup_restored_no_order`.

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
  wurde gelöscht) → gehört dem aktuellen Profil (in gekoppeltem Default: dem gekoppelten,
  `_deploy_profile_path()`, 6d). Wer nie das Profil wechselt, hat nie einen Marker.
- Profilwechsel (`_swap_profile_settings` → `switch_profile_settings` → `_switch`): nur wenn das Spiel
  nicht läuft und das Aufräumen sauber war (`_purge_left_clean_settings`: Purge erfolgreich und die
  Custom-INI ohne Anvil-Archive). Erst die echten Dateien beim Besitzer speichern (`save_to_profile`;
  nur wenn der Besitzer aus dem Marker kommt, mit `prune`: im Spiel gelöschte Dateien fliegen aus
  dessen Kopie), dann die Kopie des neuen Profils
  einspielen (`restore_from_profile`: Dateien, die dem neuen Profil fehlen, werden im Spiel gelöscht;
  bei Fehler Rückbau), dann Marker schreiben. Ein neues Profil ohne Kopie startet mit dem jetzigen Stand.
  Ist ein Besitzer-Ordner weg, wird nichts gespeichert. Option aus → `clear_owner()`.
- Profilwechsel, Koppeln/Lösen und Trennung an/aus tauschen zwischen den Profilen, die ins Spiel gehen
  (`_deploy_profile_path()` – Default → gekoppeltes Profil, 6d).
- Vor dem Spielstart: `_swap_profile_settings(aktuell, aktuell)` (aktuell = `_deploy_profile_path()`) holt einen ausgelassenen Tausch nach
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

## 7d. Eigene Reihenfolge pro Profil (`anvil/core/mod_list_io.py`, seit 29.11.2026)

Jedes Profil hat seine eigene Ladereihenfolge mit eigenen Trennern in `.profiles/<Profil>/modlist.txt`.
Umsortieren, Trenner anlegen, Installieren, Sammlungen und Presets ändern nur die Liste des aktuellen
Profils (`_read_order()` / `_write_order()` in `_mainwindow/helpers.py`, Ziel `_order_profile()`).
Ausnahme seit 05.12.2026: geteilte Mods bei getrennten Profilen – Default und das gekoppelte Profil
ziehen sich gegenseitig nach, andere Profile ziehen in Default Verschobenes nach (6d, „Gleiche Reihenfolge“).

- **Lesen:** `read_profile_modlist(profil)` — nach der Umstellung die eigene Datei; vorher oder ohne
  eigene Datei `.profiles/modlist.txt`. Damit liest kein Profil je eine leere Liste (sonst gälten beim
  Einlesen alle Mods als neu und damit als an).
- **Schreiben:** `write_profile_modlist(profil, namen)` stellt vorher um (falls nötig), schreibt die
  Datei und für Default auch `.profiles/modlist.txt` (ältere Anvil-Versionen kennen nur diese — sie
  sehen dann die Reihenfolge von Default). Was die anderen Profile noch nicht kennen, kommt dort dazu
  (`_add_to_other_profiles()`): **Mods ganz oben** (aus — Entscheidung Marc), **Trenner ganz unten**,
  damit ein neuer Trenner keine Mods des anderen Profils unter sich zieht. `propagate=False` lässt die
  anderen in Ruhe (Wiederherstellen, Abgleich, neues Profil).
- **Alle Listen:** `rename_mod_globally()` / `remove_mod_globally()` / `put_first_everywhere()`
  (Script Merger, `_merged_` ganz oben) gehen über `_each_modlist()`: jede Profil-Datei und
  `.profiles/modlist.txt`.
- **Umstellung** (`ensure_profile_modlists()`, beim Laden der Instanz über
  `_switch_to_profile_orders()` in `_mainwindow/instances.py`, BG3 kommt dort nicht hin): vorher legt
  Anvil eine Sicherung an (`backup_<Zeit>.zip` in `.backups/`, ohne ältere zu löschen; scheitert sie,
  wird trotzdem umgestellt — es geht nichts verloren). Dann bekommt jedes echte Profil (keine
  Symlinks) die bisherige gemeinsame Liste — im Spiel ändert sich nichts, kein Profil wird leer. Eine
  alte `<Profil>/modlist.txt` aus Versionen vor der gemeinsamen Liste wird nicht gelesen, sondern als
  `modlist.txt.old` beiseitegelegt. Erst wenn alle Profile geschrieben sind, kommt die Markierung
  `.profiles/profile_modlists.json` (`{"version": 1, "shared": <sha256>}`); scheitert etwas, läuft es
  beim nächsten Mal noch einmal. `shared` ist der Abdruck dessen, was Anvil zuletzt **erfolgreich** in
  `.profiles/modlist.txt` geschrieben hat (`write_global_modlist` → `_remember_shared`). Alle Listen
  werden über eine Zwischendatei geschrieben (`_write_list`: `.anvil_tmp` + `os.replace`; einen Symlink
  beschreibt es durch) — ein Absturz hinterlässt nie eine halbe Liste. Gemessen an einer Kopie der echten Cyberpunk-Profile (7 Profile, 535 Einträge): jede
  Liste gleich der gemeinsamen, kein An/Aus geändert, der anschließende Abgleich verschiebt nichts.
- **Neues Profil** (`_on_profile_created`): Reihenfolge von Default (was Default noch nicht kennt, oben),
  **keine Mod an** (Entscheidung Marc: „leer“). Was Default mit ihm teilt, schaltet der Abgleich ein.
- **Profilwechsel** liest die Liste neu ein (`_reload_mod_list()`), `_apply_active_state` gibt es nicht
  mehr. Umbenennen nimmt die Datei mit dem Ordner mit, Löschen mit ihm weg.
- **Ausrollen** (Marc: ja, nur *welche* Liste): `ModDeployer.deploy()` (`_mod_deployer/deploy.py`),
  `OverlayStage` (`overlay_staging.py`), `GRBDeployer` (`grb_deployer.py`), BA2-Packen
  (`_game_panel/deploy.py`) und die REDmod-Prüfung (`_game_panel/redmod.py`) lesen die Reihenfolge
  des Profils, mit dem gestartet wird (`read_profile_modlist(profiles/<Profil>)`). Wie ausgerollt
  wird, ist unverändert. Ebenso Sammlungs-Export, Script Merger (`tools.py`).
- **Aus Default Geteiltes** steht im Zielprofil an seinem Platz, neu geteilt ganz unten – bei getrennten
  Profilen direkt über seinem Nachbarn aus Default (6c); im gekoppelten Profil nach Default ausgerichtet
  („Gleiche Reihenfolge“).
- **Zurück auf eine alte Version:** Die liest `.profiles/modlist.txt` = Reihenfolge von Default für
  alle Profile. Hat beim nächsten Laden jemand anderes die gemeinsame Liste geschrieben
  (`shared_changed_elsewhere()`: lesbar, nicht leer, Abdruck weicht vom Merker ab), wird sie nach einer
  Sicherung die Reihenfolge von Default (`_switch_to_profile_orders()`, Log
  `log.profile_order_from_old_version`, ohne Sicherung `…_no_backup`); was dabei neu ist, kommt in die
  anderen Profile oben und aus. Die anderen Profile behalten ihre Reihenfolge. Weicht sie aus einem
  anderen Grund ab (eben von `ensure_global_modlist()` alphabetisch neu angelegt, Schreibfehler, leer),
  wird sie aus Default nachgeschrieben — nie umgekehrt.
- **Profil ohne eigene Liste** (von einer älteren Version oder von Hand angelegt): bekommt beim Laden
  eine Kopie der Reihenfolge von Default (`fill_missing_profile_modlists()`), sonst folgte es ihr
  dauerhaft.
- **Meldungen:** Umstellung mit Sicherung `log.profile_orders_created`, ohne (Sicherung gescheitert)
  `log.profile_orders_created_no_backup`. Eine neue oder leere Instanz (leere gemeinsame Liste) wird
  still umgestellt, ohne Sicherung — es gibt nichts zu sichern (`instance_manager.create_instance`
  legt weiter nur die leere gemeinsame Liste an; umgestellt wird beim ersten Laden, BG3 nie).
- **Neue Ordner auf der Platte** (von Hand nach `.mods/` kopiert): `scan_mods_directory` reiht sie wie
  bisher ins offene Profil ein (an). `_store_new_folders()` (am Anfang von `_split_shared()`) schreibt
  die Reihenfolge gleich, damit sie in den anderen Profilen oben und **aus** stehen — sonst gälten sie
  dort beim nächsten Wechsel wieder als neu und gingen an —, und trägt sie im offenen Profil in
  `active_mods.json` ein (sonst wären sie beim nächsten Start aus). `_default_order()` stellt Namen, die
  Default noch nicht kennt, oben ein (nie unter einen geteilten Trenner).
- Referenz: `profile.cpp` — jedes Profil hat seine `modlist.txt` (`getModlistFileName()`); „Neu“
  (`profilesdialog.cpp` `on_addProfileButton_clicked`) legt sie leer an (`touchFile`, `profile.cpp`
  Z. 98), „Kopieren“ (`on_copyProfileButton_clicked` → `Profile::createPtrFrom` → `copyFilesTo`)
  kopiert die Dateien eines anderen Profils. Unterschiede: Abschnitt 10.2.
- BG3 ist unberührt (eigene Reihenfolge über den Installer, `modsettings.lsx`).

---

## 8. Separatoren

- Ordner in `.mods/` mit Suffix `_separator` (z.B. `naked_separator/`)
- Werden vom Deployer ÜBERSPRUNGEN (keine Symlinks)
- Können nicht aktiviert/deaktiviert werden
- Dienen nur zur visuellen Gruppierung in der GUI
- Beim Sortieren der Mod-Liste bleiben sie als Überschriften stehen; sortiert wird innerhalb ihres Blocks (siehe 8b)
- Kompatibel mit MO2-Format
- **Auffang-Trenner „Nicht einsortiert“** (`anvil/_mainwindow/separators.py`): Neue Mods ohne Zielzeile
  landen darunter; Anvil legt ihn beim ersten Zugang an (Schlüssel `catchall_separator` in `.anvil.ini`).
  Er heißt **immer** so: Anerkannt wird nur ein Trenner mit `separator.catch_all_default` aus einer der
  7 Sprachdateien (`_sammel_namen()`, damit ein Sprachwechsel keinen zweiten erzeugt). Umbenannt wird er
  ein normaler Trenner — `_follow_separator_rename` leert den Schlüssel, der nächste Zugang legt wieder
  „Nicht einsortiert“ an (Marc, 08.12.2026). Der Preset-Trenner folgt dagegen dem Umbenennen.
- **Unter-Trenner** (seit 11.12.2026, `anvil/core/subseparators.py`): eine Ebene, Ordner
  `<Name>_subseparator`. Der Name endet bewusst NICHT auf `_separator` – alle Block-Regeln (Teilen,
  Zielordner, Besitz, Konflikte, Deploy) sehen ihn als leere Mod, ein Trenner gilt
  also bis zum nächsten Trenner, auch für die Mods seiner Unter-Trenner. Ein Unter-Trenner hat keinen
  Schalter, keinen Zielordner, keine Markierung und zählt nirgends als Mod (aktiv-Zahl, Profilkarten,
  CSV, Crash-Helper, „Auch in“, Nexus-Abfrage, Instanz-Auswahl). Eigene Regeln:
  - Anzeige: `ModRow.is_subseparator`, `ROLE_IS_SUBSEPARATOR`; jede Zeile kennt ihren Unter-Trenner
    (`sub_parent`, `ROLE_SUB_PARENT`, neu berechnet in `_recalculate_sub_parents`). Gezeichnet
    eingerückt und kursiv (`GroupNameDelegate._paint_separator_modern(indent=…)`), seine Mods mit
    feiner Linie (`_paint_sub_child`). Zuklappen über dieselbe Menge `_collapsed_separators`; ein
    zugeklappter Trenner versteckt auch die Unter-Trenner. Spaltensortierung: ein Unter-Trenner beginnt
    einen eigenen Block (`_build_ranks`).
  - Ziehen: `_move_sub_block` nimmt den Unterblock mit; bei getrennten Profilen nimmt
    `apply_visible_move` auch Unsichtbares im Unterblock mit (Sonderfall dort, wie beim Trenner).
    „In Trenner verschieben“ mit einem Unter-Trenner in der Auswahl: er wandert samt Unterblock ans
    Ende des Ziels (`_move_sub_to_separator`).
  - Anlegen (`_ctx_create_subseparator`, `subseparators.new_position`): vor der gewählten Mod; ist ein
    Trenner gewählt, ans Ende seines Blocks; ohne Auswahl ans Ende des letzten sichtbaren Blocks
    (`end_of_visible` – dahinter stehen oft unsichtbare Trenner anderer Profile). Namen mit `/`, `\`, `.`, `..`
    lehnen Trenner, Unter-Trenner und Umbenennen ab (`_separator_name_ok`, nicht im BG3-Zweig). In
    anderen Profilen setzt `subseparators.place_new` einen neuen Unter-Trenner ans Ende seines Trenners
    (ohne Trenner vor den ersten Trenner) – dort fängt er keine Mods des Profils ein (wie 7d).
  - Einfügen „in Trenner X“ (In Trenner verschieben, Profil verschieben mit Trennerwahl
    `place_in_group`, Auffang `catch_all_position`, Neues aus Default `_move_to_bottom` →
    `subseparators.insert_pos` – springt nur zu einem Unter-Trenner im selben Block –, Installieren/Ablegen auf einem zugeklappten Trenner
    `_block_insert_row`): vor den ersten Unter-Trenner. Ziel Unter-Trenner bzw. Mod aus einem
    Unterblock in Default: ans Ende dieses Unterblocks. Beim Angleichen bleiben Unter-Trenner stehen
    (`follow_order`); `align_blocks` nimmt einen Unter-Trenner in einen anderen Trenner nur mit, wenn
    unter ihm keine eigene Mod des Profils steht – so behalten eigene Mods ihren Unterblock. Eine eigene
    Mod, die im neuen Trenner hinter seinen Mods steht, gerät dabei in seinen Unterblock – gewollt: sie
    herauszuziehen hieße, sie über geteilte Mods springen zu lassen, und das änderte die Ladereihenfolge. Eine einzeln
    geteilte Mod, deren Trenner im Ziel weder geteilt noch fest verdrahtet ist, kommt wie bisher „ganz
    unten“ an (`_bottom_position`) – steht dort ein Unter-Trenner, landet sie in ihm; für die
    Ladereihenfolge ist das gleich, ein eigener Fall dafür würde Mods aus einem Unterblock reißen. Profil verschieben mit
    Trennerwahl stellt mitgewählte Mods ohne Unterblock vor die mitwandernden Unter-Trenner.
  - Teilen: `shared_names` nimmt einen Unter-Trenner mit, wenn darunter eine geteilte Mod mitkommt
    (auch einzeln geteilt), mit Hauptschalter nur über eine eingeschaltete; einen Unter-Trenner teilen teilt seine Mods mit. Getrennte Profile: sichtbar, wenn eine
    eigene Mod darunter steht (`visible_names`), Besitzer wie beim Trenner aus seinen Mods
    (`auto_sort`), `move()` nimmt den Unterblock mit.
  - Gruppen dürfen keine Unter-Trenner-Grenze überschreiten. Sammlungen exportieren ihn als Trenner
    mit vollem Ordnernamen. Fremde Namen auf `_subseparator` werden entschärft (`clean_name`).
  - BG3 hat keine Unter-Trenner (`_ctx_create_subseparator` bricht ab).
- **Gleichnamige Trenner** (seit 21.12.2026, Marc: je Bereich ein Unter-Trenner „deaktiviert“): Der Name ist
  der Ordner, also eindeutig. Ist er vergeben, bekommt der neue Ordner still eine Nummer –
  `deaktiviert~2_subseparator`, dann `~3` (`subseparators.free_folder`: Anlegen von Trenner, Unter-Trenner und
  Preset-Trenner, Umbenennen; dort zählt der eigene alte Ordner als frei – gleicher Ordner zieht nur den
  meta.ini-Namen nach). Angezeigt wird die Nummer nie: einzige Stelle ist `subseparators.separator_display`
  (`mod_list_io.separator_label` und `mod_search.separator_label` rufen sie, `mod_entry` über
  `separator_label`); Lösch-Rückfrage, Statuszeilen, Updates-Fenster und Crash-Helper zeigen `separator_label`.
  Trenner-Namen auf `~Zahl` lehnt `_separator_number_ok` ab (`dialog.separator_number_name`, beim Umbenennen
  nach dem Abschneiden der Endung) – nur bei Trennern, Mods dürfen so heißen. Sammlungen exportieren und
  importieren den Ordnernamen samt Nummer (Rundweg; andere Programme zeigen „HUD~2“). Wo gleiche Namen
  nebeneinander stehen, nummeriert `subseparators.number_duplicates` die Haupt-Trenner: „HUD (2)“ (zählt weiter, wenn es den Namen schon gibt) (Profil
  verschieben mit Trennerwahl, In Trenner verschieben, Default-Fenster; Unter-Trenner stehen dort unter ihrem
  Trenner). Die Suche-Box zeigt bei einem Unter-Trenner seinen Trenner. Verglichen wird immer über den Ordner
  (Crash-Helper „Mod wechselt den Trenner“: `separator_of(…, folder=True)`). Der BG3-Zweig bleibt bei
  „existiert bereits“.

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
- **Verschieben nur bei Priorität aufsteigend.** Die Abfrage dafür ist
  `is_priority_order()` (Proxy, von `ModListView` durchgereicht). Liefert sie
  `False`, sind gesperrt: Ziehen (`_DropTreeView.startDrag` sendet
  `reorder_blocked` → Hinweis in der Statusleiste), Ablegen von Mod-Zeilen
  (`canDropMimeData`/`dropMimeData` im Proxy) und „In Trenner verschieben"
  (Menüpunkt ausgegraut, `_ctx_move_to_separator` in `_mainwindow/mod_actions.py`
  bricht ab). Ein Filter sperrt nichts: gefiltert legt `_filtered_drop_row` unter die sichtbare Zeile darüber (6j). Beim Ziehen von Mods zeigt `_mod_list/drop_target.py`, wohin sie fallen (seit 21.12.2026, Marc: „ich sehe nicht, dass ich die Mods in den Trenner legen kann“): Qt-Linie aus (`setDropIndicatorShown(False)` nur bei `MIME_MOD_ROWS`), eigene Linie in `QPalette.Text` (im dunklen Design weiß), eingerückt um 2 (Trenner) bzw. 3 (Unter-Trenner) Schrifthöhen – ungefähr wie eine Mod darin –, Rahmen in der Akzentfarbe (`QPalette.Link`) um den Ziel-Trenner. Gerechnet wird wie beim Ablegen: Zeile wie Qt (`_proxy_row`: Rand oben/unten, sonst Mitte, auf der Spaltenkante vor die Zeile – Qt gibt dort `parent` = Zeile weiter), dann `target_rows` (bei Filter `_filtered_drop_row`, sonst Proxy-Zeile → Quelle; Ziel = nächster Trenner darüber ohne die bewegten Mods – mitgewählte Trenner bleiben stehen und zählen, ein einzelner Gruppen-Kopf bewegt seine ganze Gruppe; zugeklappt-versteckt → der sichtbare darüber). Qt lehnt jedes Ablegen auf einer gewählten Zeile ab (`droppingOnItself`), und beim Filtern liegt der Ziel-Trenner oft mitten in der Shift-Auswahl (Marc 21.12.: „geht einzeln, aber nicht mehrere“). Darum liefert `selectedIndexes()` während `super().dragMoveEvent`/`dropEvent` nichts (`drop_target.checking`, wie die Referenz mit `m_inDragMoveEvent`); bewegt wird nach den gezogenen Zeilen im MIME, die Auswahl selbst bleibt. Mehrere Mods am Stück, an eigener Stelle losgelassen, lehnt das Modell ab (`_move_multiple_rows` → False): sonst würde gespeichert und andere Profile nachgezogen, ohne dass sich etwas ändert. Reiner Trenner-Zug: nur die Linie. Keine Marke bei sortierter Liste, von Qt abgelehntem Zug, Ablage an eigener Stelle (gezogene Mods sichtbar am Stück, Linie daran – mit und ohne Filter) oder wenn das Modell ablehnt (`_rejected`: Trenner/Unter-Trenner/Gruppen-Kopf in den eigenen Block, mehrere nur Trenner). Nach Auto-Rollen und Auto-Aufklappen rechnet `retrack` mit der gemerkten Mausposition und Annahme des letzten `dragMoveEvent` neu (`_drop_pos`; `QCursor.pos()` kennt die Maus unter Wayland während des Ziehens nicht). Ein Archiv, das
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
- Spalte „Markierungen“ (`COL_MARKERS`, seit 09.12.2026): eigene Markierung pro Mod
  (`anvil/core/mod_markers.py`, Menü `_mainwindow/marker_menu.py`), eine pro Mod, Werte
  `translation`, `flag`, `star`, `warning`, gespeichert als `[General] marker = …` in der meta.ini
  (gilt in allen Profilen). Anzeige als Symbol (DecorationRole, SVGs in `styles/icons/markers/`),
  Tooltip = Name, Sortierung in Menü-Reihenfolge vor „≡“ (Dateinamen bleiben). Trenner und fremde
  Dateien bekommen keine; ein zugeklappter Trenner zeigt die Fahne auch für markierte Kinder.
  Unbekannte Werte in der meta.ini werden ignoriert. BG3 bekommt das Menü nicht.
- Zusatzspalten hängen hinten an (die Nummern 0–6 bleiben stabil), sind
  standardmäßig aus und kosten keinen neuen Plattenzugriff (Ausnahme „Auch in“, siehe Tabelle):

| Spalte | Konstante | Datenquelle |
|---|---|---|
| Installiert am | `COL_INSTALLED_AT` | meta.ini `installDate` (`ModEntry.install_date`, beim Zeilenbau einmal in einen Zeitstempel umgerechnet) |
| Größe | `COL_SIZE` | `ModEntry.total_size` aus der ModIndex-Statistik (`.modindex.json`) |
| Download-Datum | `COL_DOWNLOAD_DATE` | Archiv laut meta.ini `installationFile`, ohne Treffer über den Archivnamen Rückfall auf den Mod-Ordner aus der Archiv-`.meta`; Werte aus dem ohnehin laufenden Downloads-Scan, nachgereicht per Signal `GamePanel.downloads_scanned` → `ModListModel.set_archive_stats()`; fehlt das Archiv, bleibt das Feld leer |
| Archivgröße | `COL_ARCHIVE_SIZE` | wie Download-Datum (beide lesen über `ModListModel.archive_info()`) |
| Auch in | `COL_ALSO_IN` | `modlist.txt` + `active_mods.json` der anderen Profile (`_mark_also_rows`, 6d); nur angeboten bei `GameModsInSeveralProfiles`, getrennten Profilen und nicht in Default (`set_also_in_available`), dort von Anfang an sichtbar; fehlt sie kurz (Default, anderes Spiel), springt die Sortierung still auf Priorität und kommt mit der Spalte zurück; Zeichnen `AlsoInDelegate` |

Die Konstanten stehen in `anvil/models/_mod_list_model/constants.py` (über `mod_list_model` importierbar).

- **Spaltenbreiten = reine Anzeige:** Die Breiten der Mod-Liste werden weder
  gespeichert noch gelesen (`_widen_visible_columns()` in `widgets/_mod_list/columns.py`); einen Schlüssel
  `modlist/column_widths` gibt es nicht mehr. Nur Frameworks- und
  Presets-Bereich behalten ihren `PersistentHeader` (`frameworks`, `presets`).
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
- Frameworks- und Presets-Bereich sind nicht sortierbar (Frameworks: Reihenfolge aus
  `frameworks.txt` (6); Presets: Position = Ladeindex).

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
- **Ordner fehlt** (seit 15.12.2026, `anvil/_mainwindow/storage_missing.py`,
  `anvil/dialogs/storage_missing_dialog.py`): Vorher lud Anvil das Spiel bei *jedem*
  fehlenden selbst gewählten Ordner nicht und zeigte nur einen Toast – die leere Liste
  sah aus, als wären alle Mods gelöscht (Marc hatte den Download-Ordner gelöscht).
  `_blocking_unavailable_storage()` (`helpers.py`) lässt den Download-Ordner aus: fehlt
  nur er (`_missing_downloads()`), lädt das Spiel normal, Downloads sind aus
  (`clear_downloads_dir()`), und ein Fenster (`open()`, nicht blockierend, per
  `QTimer.singleShot(0)` erst nach dem Aufbau) bietet „Ordner neu anlegen“ – nur,
  wenn der Ordner darüber existiert und nicht leer ist oder ein Mountpunkt ist
  (`may_create`; ein leerer Ordner darüber ist oft der Einhängepunkt einer fehlenden
  Platte) –, „Anderen Ordner wählen …“ (gespeichert wie in Einstellungen → Pfade, im
  Instanzordner als `%INSTANCE_DIR%/…`) und „Später“ (Standard-Taste; je Instanz und
  Pfad in dieser Sitzung nicht mehr von selbst). Vor jedem Download (nxm-Link, Einzel-
  und Framework-Update über `_handle_nxm_link`, „Alle Updates holen“, Collection)
  prüft `_downloads_ready()`: Ordner wieder da → übernehmen (`_use_downloads_dir`),
  sonst Fenster erneut; Collection und „Alle Updates holen“ enden dann mit
  `status.no_downloads_folder`, statt je Mod 90 s ins Leere zu warten. Fehlt ein anderer Ordner
  (Mods, Profile, Overwrite, Sicherungen, Cache, Frameworks), bleibt das Spiel
  gesperrt, aber ein Fenster sagt „Deine Mods sind NICHT gelöscht“: „Nochmal
  versuchen“ (`switch_instance`), „Anderen Ordner wählen …“ (nur mit passender
  Marker-Datei oder passendem Inhalt, `looks_like`: Mods = mindestens die Hälfte der
  Mods aus der Default-`modlist.txt` (ohne sie ein Unterordner mit `meta.ini`),
  Profile = umgekehrt dieselbe Hälfte-Probe gegen den Mod-Ordner – fehlt der auch,
  gegen einen gleichnamigen Ordner neben den gewählten Profilen; gibt es keinen, reicht
  eine `modlist.txt` –, Frameworks = ein Unterordner, Overwrite/Cache = kein Unterordner
  mit `meta.ini` oder `modlist.txt`, Sicherungen = jeder nutzbare Ordner; nie ein Ordner,
  der ein anderer Speicherort der Instanz ist, darin liegt oder ihn enthält
  (`_overlaps`), nie einer im Instanzordner eines anderen Spiels (`_other_instance`) und
  nie einer, dessen Marker-Datei zu einer anderen Instanz oder einem anderen Bereich
  gehört; sonst Meldung, nichts geändert, das Fenster kommt wieder),
  „Schließen“. Fehlen Profile und Mods, fragt das Fenster zuerst nach den Profilen
  (`_blocking_unavailable_storage`), damit der Mod-Ordner danach an ihrer
  Reihenfolge geprüft wird. Solange das Spiel gesperrt ist, sind Profilleiste und
  Framework-Bereich leer (die Leiste auch abgeschaltet), und Anvil installiert, lädt
  und legt nichts an (`_storage_blocked_notice` in `_install_archives_now`,
  `_try_install_as_framework`, `_on_fw_archives_dropped`, `_on_fw_active_toggle`,
  `_on_fw_context_menu`, `_downloads_ready`, im Rechtsklick der Mod-Liste, beim Anlegen
  von Trennern und in den Profil-Handlern) und öffnet das Fenster erneut. „Neu laden“
  (F5) wirkt dann wie „Nochmal versuchen“ (`_storage_retry_if_blocked`), und
  `_reload_mod_list` liest ohne Profil nichts. Wird die Platte während der Sitzung
  abgezogen, schreibt `_write_current_modlist` nicht in den verschwundenen
  Profil-Ordner. Ein leerer Ordner unter `/mnt`,
  `/media`, `/run/media` oder `/var/mnt`, der kein Mountpunkt ist und noch auf derselben
  Platte wie diese Wurzel liegt (`st_dev`, `_empty_mount_point`), gilt als fehlende
  Platte: dort wird weder angelegt noch gewählt, das Dateifenster startet dann im
  Home-Ordner. Verschwindet der Download-Ordner während der Sitzung, merkt es
  `_downloads_ready()` (nutzbar?), und der Download-Worker legt den Zielordner gar
  nicht mehr an, sondern bricht mit Fehler ab. Einklapp-Zustand der Trenner und
  gemerkte Filter werden bei gesperrtem Spiel nicht gespeichert (`_save_ui_state`). Der Abbau einer Instanz schließt
  offene Fenster (`_close_missing_windows`). „Mods dauerhaft im Spielordner lassen“
  rollt nach `switch_instance` derselben Instanz nur aus, wenn das Laden geklappt hat.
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
| Anvil Cyberpunk, Anvil Cyber-Red | **Kästen** (`boxes`, Entwurf A) | `layout.py`, `menus.py` (☰/?) | `layout/main_splitter`, `layout/v_splitter`, `layout/top_splitter` |

- Gewählt wird **nur beim Start**: `MainWindow.__init__` liest `style/theme`,
  `layout_for_theme()` → `self._layout_mode`, `self._classic_layout`, und
  `set_active_layout()` (modulweit, für `dark_theme` und den Einstellungsdialog).
  Die Farben wechseln weiter live; der Aufbau bleibt bis zum Neustart.
- **Gemeinsamer Kern:** alle Mixins (Mod-Liste, Deploy, Profile, Downloads, BG3 …) sind
  dieselben. Unterschiede nur an Weichen mit `self._classic_layout`: Bau
  (`_build_classic_layout`/`_build_layout`, `_build_classic_menu_bar`/`_build_menu_bar`,
  `create_toolbar(classic=…)`, `GamePanel(classic=…)`), Größen (`_layout_splitters()`,
  `_apply_splitter_locks()`, Speichern/Wiederherstellen), Spielsperre (`_lock_ui`:
  `_splitter` + Menüleiste bzw. `_v_splitter` + Fenster-Aktionen; die Glasschicht
  über der Mod-Liste ist in beiden Aufbauten dieselbe, siehe unten), Alt-Taste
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
  Cyber-Red hat einen eigenen Text (`layout_switch.text_boxes_red`); ist der Hinweis schon
  offen und wechselt man zwischen Cyberpunk und Cyber-Red, wird nur der Text neu gesetzt.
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
│ Filter │ Suche                               ││ Cover, Check-in ▾  │
│ Panel  │ Mod-Liste                           ││ Plugins · Daten ·  │
│        │ Presets / Frameworks / Kleiderschr. ││ Spielstände · DLs  │
└──────────────────────────────────────────────┘└────────────────────┘
Log · Statusleiste
```

- Stand wie vor dem Umbau (Commit d9d05bc), Code aus der Git-Geschichte zurückgeholt.
  Titelzeile = `TitleBarSpan` (`instance_dropdown.py`) über der Menüleiste.
  Seitenleiste ziehbar ab `PANEL_MIN_WIDTH`, Griff 6 px (`_MAIN_HANDLE_MODERN`),
  beim Vergrößern wächst nur die Mod-Liste.
- `anvil-layout.qss` wird hier **nicht** angehängt (`boxes_active()` in
  `_load_modern_theme`) — ihre Regeln für den Start-Knopf (Check-in) und das Filter-Panel würden ihn ändern.

#### Aufbau mit Kästen (`anvil/_mainwindow/layout.py`, Designs Cyberpunk und Cyber-Red)

```
┌ Werkzeugleiste: ☰ · Instanzen · Ordner · Plugins · Aktualisieren · Sicherung …  Instanz  … Hell/Dunkel · Glocke · ? ┐
├ Downloads · Spielstände · Daten · Plugins ─────────────┐┌ Frameworks ─────────┐   layoutTopSplitter
├ Profile ┐┌Filter┐┌ Mods (Kopf + Suche) ──────────────┐┌ Mod-Details ──┐          mainSplitter
│ Karten  ││ »    ││ Liste                              ││ Reiter         │
│ Einst.  ││ ✓ ✕  ││ Presets / Kleiderschrank           ││                │
│ CHECK-IN││ ▲ ⚠  ││                                    ││                │
└─────────┘└──────┘└────────────────────────────────────┘└────────────────┘
Log (CollapsibleSectionBar) · Statusleiste
```

- Spielauswahl: `CenteredSlot` (`anvil/widgets/instance_dropdown.py`) ersetzt den `toolbarSpacer`, nimmt
  den freien Platz und setzt die Auswahl auf die Mitte der **ganzen** Leiste (bei schmalem Fenster so weit
  versetzt, dass sie nichts überdeckt). In den eckigen Designs (Cyberpunk, Cyber-Red; `square`) ist `InstanceDropdown` fest
  `CYBER_WIDTH` (260 px) breit, zeigt unten nur „Profil: …“, kürzt mit „…“ und hat Name, Store und Profil
  im Tooltip; Dunkel/Hell: Mindestbreite, kein Tooltip (`apply_theme_metrics`).
- `_LayoutMixin._build_layout()` baut alles unterhalb der Werkzeugleiste. Kästen sind
  `PanelBox` (`anvil/widgets/panel_box.py`, objectName `panelBox`, Titel `panelBoxTitle`).
- **GamePanel bleibt Steuerobjekt** (Spiel, Downloads, Start, Deploy), steht aber
  unsichtbar im Fenster (`_game_panel.hide()`, Eltern = zentrales Widget, damit Dialoge
  das Hauptfenster finden). Seine Reiter `_tabs` ziehen in den Kasten oben links,
  `_start_btn`, `_exe_btn` und `_link_btn` (Verknüpfung) in die Profil-Spalte. Unter dem Start-Knopf
  steht kein Programmname mehr (seit 04.12.; das Programm zeigt der Tooltip), der Seiten-Knopf
  „Einstellungen“ hat kein Zahnrad.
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
  zeigen nichts. Seit 30.11.2026 nur wenige Reiter (`_TABS`): Übersicht,
  CET-Codes (seit 21.12.2026 eigener Reiter, nur Cyberpunk und nur, wenn die Mod welche hat),
  Dateien, Voraussetzungen, Konflikte. Kategorien, Textdateien, INI, Bilder, ESPs und der
  Preset-Reiter gibt es nur noch im Detail-Dialog (Doppelklick).
  - **CET-Codes** (`_build_cet`, `_has_cet` liest die Textdateien einmal je Mod): die Codes aus den `.txt`
    der Mod (`core/cet_codes.py`: `Game.…(…)`, bloße `Items.x` werden zu
    `Game.AddToInventory("Items.x", 1)`; höchstens 300, Dateien bis 1 MB) mit „Kopieren“ je
    Zeile und „Ganze Textdatei zeigen“ (`widgets/mod_details_cet.py`). Die Übersicht zeigt die Nexus-Infos.
  - **Voraussetzungen**: `_build_presets_tab` für jede Mod mit Nexus-ID (GraphQL, ohne
    API-Kontingent). Der Lade-Faden hängt nicht an der Seite, sondern bis zu seinem Ende in
    `_LAUFEND` — der Kasten räumt die Seite bei jedem Mod-Wechsel weg. Läuft für dieselbe Mod
    schon ein Abruf (`_ABRUFE`), hängt sich die neue Seite an; eine abgehängte Seite fragt nicht.
  Die Pfeile der Reiterleiste wechseln zusätzlich den Reiter (`_step_tab`) —
  Qt schob beim ersten Klick oft nur wenige Pixel, das wirkte tot.
- **Framework-Update (seit 01.12.2026; Abgleich der Mod-Ordner seit 11.12.2026 ohne Ablage (BG3) für alle, mit Ablage nur für weiter ausgerollte):** Mit Ablage (6) schreibt
  `install_framework` in `.frameworks/<Name>/`. Echte Framework-Ordner (passend zu
  `GameDirectInstallMods`) lässt der Deploy aus, der Umzug räumt sie weg – kein Abgleich. Ordner, die
  der Deploy weiter ausrollt (Spiele ohne die Liste, z. B. F4SE als normale Mod, oder abweichender
  Name), gleicht `_sync_framework_mod_folders(…, quelle=Ablage, nur_ausgerollte=True)` ab, sonst
  gewänne die alte Fassung. Ohne Ablage schreibt `install_framework` nur in den Spielordner.
  Liegt dasselbe Framework auch in `.mods/` (`managed_framework_mods()`), zieht
  `_after_framework_install()` → `_sync_framework_mod_folders()` (`_mainwindow/frameworks.py`) den
  Mod-Ordner nach: neue Dateien hinein (alte erst lösen — Hardlinks in die Overlay-Stufe), in den
  Musterordnern des Frameworks (`pattern` mit `/`) fliegt raus, was die neue Version nicht mehr hat,
  `meta.ini` bekommt die Version. Sonst legt OverlayFS die alte Version aus `.mods/` über den
  Spielordner (der Symlink-Weg hatte dafür nur den Reverse-Sync je Datei). Danach Toast + Protokoll.
- **Vorschaubild von Nexus (seit 30.11.2026):** über den Reitern (`_PictureLabel`, Kastenbreite,
  höchstens 16:9; Klick öffnet die Nexus-Seite). Die Adresse (`picture_url`) steht als
  `nexusPicture` in der `meta.ini` — geschrieben von der Einzel- und Sammelabfrage
  (`nexus.py`), über den nxm-Download (`DownloadTask.mod_picture` → `.meta`) und beim Installieren
  aus der `.meta` in die `meta.ini` (`install.py`). Fehlt sie bei einer Mod mit
  Nexus-ID, fragt `_update_details_picture()` (`_mainwindow/mod_picture.py`) je Sitzung einmal
  über `NexusAPI.picture_info()` (Tag `mod_picture:`, Fehler ohne Meldung) nach.
  `PictureLoader` (`core/nexus_picture.py`, QThread + urllib, nur https `*.nexusmods.com`,
  auch nach Weiterleitungen, höchstens 8 MB, nur was `QImage` als Bild liest; bei unter 20
  Rest-Abfragen pro Stunde wird nicht gefragt; Bildhöhe höchstens 280 px) legt das Bild einmal in
  `AnvilBasePaths.nexus_pictures`
  (`<Basis>/cache/nexus-bilder/<spiel>_<modid>_<kurzwert der adresse>.<endung>`); eine neue
  Adresse gibt eine neue Datei. Nur im Aufbau mit Kästen (`_connect_mod_picture`).
- **Keine Menüleiste:** Alle Aktionen sind `QAction`s am Fenster (`_window_action`,
  `self.addAction`) — so wirken die Kürzel ohne Menü. ☰ (`_main_menu`) enthält alles
  außer Hilfe, ? (`_help_menu`) die Hilfe. Beim laufenden Spiel sperrt `_lock_ui()` den
  `_v_splitter`, die Werkzeugleiste **und** die Fenster-Aktionen (`_locked_actions`).
- **Glasschicht der Spielsperre** (`anvil/widgets/glass_lock.py`, `_build_lock_overlay` in
  `layout.py`, beide Aufbauten): `GlassLock` liegt über `_mod_list_view`, Eltern ist aber
  `central` – eine ausgeschaltete Liste reicht keinen Klick an ihre Kinder weiter, der
  Rechtsklick zum Entsperren käme sonst nie an. Die Lage folgt der Liste über einen
  eventFilter (Move/Resize) und `resizeEvent`; `sync()` setzt die Lage sofort und nimmt das
  Bild gebündelt (150-ms-Timer) und nur bei neuer Größe neu auf – verglichen in logischen
  Pixeln (`_captured_size`), `grab()` liefert bei Skalierung Geräte-Pixel
  (`_center_lock_overlay` heißt nur noch so). Das Bild der Liste wird per `grab()` aufgenommen
  und mit `soften()` (klein- und wieder großrechnen) weichgezeichnet, nicht bei jedem Zeichnen.
  `_lock_ui` zeigt das Glas erst nach dem Ausschalten der Splitter – jede Aufnahme zeigt
  dieselbe ausgeschaltete Liste. Schleier aus `veil_color()`: auf dunklem Design `panel`, auf
  hellem `bg` mit 10 % `txt` (dunkler), in den eckigen Designs (`square`: Cyberpunk, Cyber-Red) 12 % `accent` dazu.
  Rechtsklick → `unlock_requested` → `_on_unlock_clicked` (wie vorher der Knopf). Läuft das Spiel
  noch, steht im Rechtsklick-Menü der Mod-Liste und der Frameworks oben „Wieder sperren“ (`_can_relock_game`,
  `_relock_game` → `_lock_ui` mit dem gemerkten `_lock_game_name`). `_unlock_ui` löscht den Namen
  beim Spielende, `_relock_game` prüft vor dem Sperren noch einmal – endet das Spiel bei offenem
  Menü, bleibt Anvil nicht in „Spiel läuft“ hängen.
- **Spiel-Glas über den Frameworks** (seit 11.12.2026, ersetzt das Framework-Glas mit 5-Minuten-Uhr):
  Im gewohnten Aufbau liegt die Framework-Liste in `_mod_list_view` und damit unter `_lock_overlay`.
  Im Aufbau mit Kästen steht sie im eigenen Kasten `_fw_box`; dort legt `_build_lock_overlay` ein
  zweites `GlassLock` darüber (`_fw_lock_overlay`, sonst `None`). Beide laufen über `_game_glasses()`
  (`_lock_ui`, `_release_ui_lock`, `_center_lock_overlay`): gleicher Text, gleicher Rechtsklick
  (`_on_unlock_clicked`), Spielende gibt beide frei; „Wieder sperren“ im Framework-Menü legt sie
  wieder auf (`_fw_add_relock`). Kasten weg (keine Frameworks) → kein Glas
  (`isVisibleTo(central)`).
- **Größen:** `layout/main_splitter`, `layout/v_splitter`, `layout/top_splitter`
  (`_layout_splitters()` in `view_state.py`). `_apply_splitter_locks()` läuft **nach**
  `restoreState`: Griffe 6 px (`LAYOUT_GAP`), nichts klappt weg, beim Vergrößern wächst
  nur die Mitte bzw. der untere Teil. Mindestbreiten: Profile 200 px
  (`PROFILE_MIN_WIDTH`), Mod-Details 260 px (`DETAILS_MIN_WIDTH`).
  **Filter-Splitter fest:** Griff gesperrt, 1-px-Linie.
- **Optik:** `anvil/styles/modern/anvil-layout.qss` wird angehängt, solange dieser Aufbau
  läuft — auch nach einem Live-Wechsel zu Dunkel/Hell bis zum Neustart (gleiche Selektoren
  gewinnen dort), Cyberpunk-Zusätze in `anvil-cyberpunk.qss`, die des Aufbaus (CHECK-IN,
  Kastenkanten, Mod-Kopf) in `anvil-cyberpunk-layout.qss` — auch die nur bei Kästen. Cyber-Red
  hängt danach `anvil-cyber-red.qss` und (nur bei Kästen) `anvil-cyber-red-layout.qss` an,
  bei Kästen und B (nur leuchtend) zusätzlich `anvil-cyber-red-lines.qss` (siehe 8c).
  Keine `setStyleSheet()`-Aufrufe in den neuen Widgets.

### Layout: Bereiche unter der Mod-Liste (`anvil/widgets/_mod_list/sections.py`, Maße in `common.py`)

- Ein senkrechter Splitter teilt Mod-Liste, Presets, Frameworks und den
  Kleiderschrank (6g, nur Cyberpunk, ganz unten; der Bereich
  „Aus Default“ ist seit 29.11.2026 weg, 6c). Die
  Bereiche haben je eine `CollapsibleSectionBar` (34 px,
  `_SECTION_BAR_HEIGHT`). Zugeklappt ist der Bereich genau so hoch wie seine
  Leiste.
- **Fenstergröße:** Wächst das Fenster, bekommt nur die Mod-Liste den Platz
  (Stretch 1, alle Bereiche 0) – die Bereiche behalten ihre Höhe. Schrumpft es, gibt zuerst
  die Mod-Liste nach, aber nie unter 120 px (`_MOD_LIST_MIN`, Mindesthöhe der
  Liste im Splitter); danach die Bereiche.
- **Grundregel: offen heißt sichtbar.** `_TREE_MIN_VISIBLE` = 90 px ist eine
  Sicherheitsgrenze (Leiste + Spaltenkopf + eine Zeile ergeben höchstens 88 px).
  Der Kleiderschrank hat über seiner Liste noch eine Zeile („Alle zeigen“, „Neu prüfen“) – seine Grenze
  ist um deren Höhe größer (`WardrobePane.min_visible()`, `_min_visible()` in `sections.py`).
  Die Starthöhe eines offenen Bereichs ist 130 px, mindestens aber seine Grenze + 40 px
  (Kleiderschrank). Klick und Ziehen lassen einen offenen Bereich bei 90 px oder weniger nie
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
  selbst. Ziel ist die gemerkte Höhe, sonst 220 px (`_SECTION_OPEN_HEIGHT`); ein Bereich mit
  `open_share` (Kleiderschrank) bekommt stattdessen diesen Anteil von Liste + Bereich. Den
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


### Leisten nach links einklappen (`anvil/widgets/collapsible_bar.py`, 14.12.)

- `CollapsibleSectionBar(..., slide_left=True)`: nur bei den Leisten ACU-Presets (`mod_list.py`) und Kleiderschrank (`_mod_list/wardrobe.py`).
  Frameworks-, Log- und BG3-Leiste bleiben unverändert.
- Zugeklappt und ohne Maus darüber ist die Leiste nur so breit wie Strich und ▶ (`_stub_width()`, Text nur „▶“).
  `enterEvent` und `leaveEvent` fahren sie animiert auf und zu: eine wiederverwendete `QPropertyAnimation` auf `maximumWidth`, 150 ms.
- Auf- und Zuklappen (Klick, `expand()`, Ziehen) geht **sofort** ohne Animation, und das Layout wird gleich aktiviert. Sonst wären die Knöpfe in der Leiste kurz zu schmal zum Klicken.
- Die Einstellung `ModList/slide_bars` (Mod-Liste, Standard an) wird über `slide_enabled()` aus derselben festen Datei gelesen wie im Einstellungsdialog (`~/.config/AnvilOrganizer/AnvilOrganizer.conf`).
  `CollapsibleSectionBar.refresh_slide()` wendet sie sofort an (WeakSet, gelöschte Leisten werden übersprungen).
- Die Breite wird bei Theme-, Stil- und Schriftwechsel sowie beim Anzeigen neu berechnet.
- **Schwebend über der Liste** (`anvil/widgets/_mod_list/slide_dock.py`, `SlideDock`): Ist die Einstellung an und die Leiste zu, hängt das Dock sie aus ihrem Bereich und legt sie unten links über den Viewport der Mod-Liste.
  Der Bereich bekommt Mindest- und Höchsthöhe 0, im Splitter Höhe 0, und sein Griff wird **flach** (0 px, gesperrt). `bar._docked` sorgt dafür, dass `_apply_state` die 0 nicht wieder auf Leistenhöhe setzt.
  Verstecken (`setVisible(False)`) hält bei Griffen nicht: `QSplitter` blendet sie bei jedem Neuberechnen wieder ein. Deshalb ist der Splitter ein `DockSplitter`, dessen `_FlatHandle` mit `flat = True` als `sizeHint` 0 meldet.
  Die Höhen setzt das Dock sofort, umgehängt wird per `QTimer.singleShot(0)`, nie mitten im Mausklick der Leiste.
  Signal `state_applied` (nach jedem `_apply_state`) und `CollapsibleSectionBar._slide_listeners` (für `refresh_slide`) halten das Dock aktuell, ebenso Show/Hide der Bereiche.
  Versteckter Bereich = kein Stummel. `setMask` auf die Leisten lässt Klicks und Rollen daneben zur Liste durch.
  `_drag_section` tut bei einem schwebenden Stummel nichts. `_close_section` nimmt `min(Leistenhöhe, maximumHeight)`.
  Kommt das Loslassen einer gedrückten Leiste nie an, wartet `_move_bars` höchstens 20 × 50 ms (solange keine Maustaste mehr gedrückt ist) und setzt `_press_y` dann zurück.
- **Weiterrollen** (`_DropTreeView.set_extra_bottom`, `updateGeometries`, `_content_bottom` in `tree.py`): Solange Stummel schweben, setzt `SlideDock._place` die Dock-Höhe als Zusatzplatz.
  Die Liste lässt sich dann so weit unter die letzte Zeile rollen, dass die letzten Mods über den Stummeln stehen und ihr Schalter frei ist.
  Passt die Liste ganz hinein, wird nur gerollt, wenn die Stummel Zeilen verdecken. `updateGeometries` merkt sich den Rollwert vor `super()` (das kürzt ihn auf das natürliche Maximum) und stellt ihn danach wieder her.
  Auch `scrollTo` (Tastatur, Auswahl, Sortieren) rechnet bei Qt den Rollbereich neu. Deshalb kommt der Zusatzplatz danach wieder dazu, und ein nur gekürzter Rollwert wird zurückgesetzt. Eine Zielzeile rückt so weit hoch, dass sie nicht unter den Stummeln steht.
  Die Trenner-Markierungen der Scrollleiste (`scrollbar.py`) rechnen den Zusatzplatz heraus.
- **Durchsichtig** (14.12.): Ein schwebender Stummel steht mit `STUB_OPACITY` (0,5) halb durchsichtig über der Liste (`QGraphicsOpacityEffect`, kein Stylesheet). Bei Hover wird er voll sichtbar (`update_opacity`, 150 ms OutCubic wie die Breite).
  Offene Leisten und Einstellung aus: immer voll. Der Effekt wird erst angelegt, wenn eine Leiste zum ersten Mal durchsichtig sein soll.
  Nach dem Umhängen (`_move_bars`) setzt das Dock `_hover` auf `underMouse()`, also auf Qts eigenen Stand. Die Deckkraft wird bei jedem Wechsel von `_docked` in `update_all` sofort angepasst, auch ohne Ereignisschleife dazwischen.
- **Ziehen über die Stummel:** Der Baum meldet `drag_active` (eigenes `startDrag` sowie Drag-Enter/-Leave/-Drop von außen). Das Dock und seine Leisten sind dann `WA_TransparentForMouseEvents`, damit Auto-Rollen und Ablegen über den Stummeln weitergehen.
- **Knöpfe in der Leiste:** `CollapsibleSectionBar.set_tool_allowed(widget, ok)` zeigt einen Knopf nur, wenn er etwas zu tun hat, und auch dann nur bei offener Leiste. Beispiel: „Unpassende aus (N)“ bei N > 0. Im Stummel steht so nur „▶“.
  Mit `when_collapsed=True` steht der Knopf auch zugeklappt da, aber nur wenn die Einstellung aus ist. So bleibt „Unpassende aus“ wie früher sichtbar.

---


## 8c. Design-System (`anvil/styles/dark_theme.py`, seit 28.11.2026 drei Designs, seit 11.12.2026 vier)

Es gibt nur noch moderne Designs. Alle vier kommen aus **einem** Token-Template
`anvil/styles/modern/anvil-modern.qss`; Platzhalter wie `{{accent}}` ersetzt
`_load_modern_theme()`. Das QSS wird immer auf die **QApplication** gesetzt
(`apply_theme(app, …)`), nie aufs Fenster – sonst überdeckt es die Live-Vorschau.

**Menü-Linien** (seit 11.12.2026): `QMenu::item` hat in allen Designs `border-bottom: 1px solid
{{line}}`, `QMenu::separator` ist 2 px hoch (Gruppen-Strich). Darum setzt Code keine eigenen
`addSeparator()` mehr zwischen gleichartige Einträge (Test `test_menu_lines.py`).

| Design | Gespeichert (`style/theme`) | Farbwahl | Icons |
|---|---|---|---|
| Dunkel | `Anvil Dunkel` | Akzent `style/accent`: teal, violet, blue, magenta | `modern/dark/` |
| Hell | `Anvil Hell` | Akzent wie Dunkel | `modern/light/` |
| Cyberpunk | `Anvil Cyberpunk` (Anzeige „Cyberpunk“) | Farbpaar `style/cyber_pair` | `modern/cyberpunk/` |
| Cyber-Red | `Anvil Cyber-Red` (Anzeige „Cyber-Red“, in allen Sprachen) | Variante `style/red_variant` | `modern/cyber-red/` |

- **Schriftgrößen:** Grundschrift `* { font-size: 12px }` gilt fürs Hauptfenster. Alle Fenster
  (Dialoge) bekommen über `QDialog QWidget { font-size: 14px }` größere Schrift (Marc, 08.12.2026);
  Regeln mit ID (`#…`) gewinnen und sind in Dialogen auf 12–17 px angehoben. Spaltenköpfe in
  Dialogen 12 px. Menüs (`QMenu`: Rechtsklick, ☰, ?) ebenfalls 14 px. Schrift nie per `setStyleSheet` im Widget setzen – `objectName` + Regel im QSS.
  Widget-eigenes `setStyleSheet` gewinnt in Qt **immer** gegen das Design; wo es (alt) noch
  Schriftgrößen setzt (Mod-Detail, Instanz-Assistent), sind sie auf 13–14 px angehoben.
  Feste Dialoggrößen (Einstellungen, FOMOD, Instanz-Manager) über
  `ui_helpers.fixed_size_on_screen()` – nie größer als der freie Bildschirm.
- **Menüleiste und Werkzeugleiste** (`{{chrome}}`, auch `#crashBezel`): in Dunkel die Farbe der Kästen
  (`panel`), in Hell `panel2`; seit 16.12.2026 auch in Cyberpunk (`#0b0f16`) und Cyber-Red (`#140c11`)
  `panel` – vorher fast schwarz (Marc: „die soll die Farbe bekommen wie die GUI“).
- **Linkfarbe:** QSS kennt keine; `apply_theme()` setzt `QPalette.Link`/`LinkVisited` der
  QApplication auf `{{accent}}` (`_apply_link_color()`).
- **Name „Anvil Cyberpunk“:** „Cyberpunk“ allein war ein altes klassisches Theme.
  `migrate_theme_settings()` stellt jeden nicht-modernen Namen (also auch das alte
  „Cyberpunk“) beim Start auf „Anvil Dunkel“ um – das neue Design ist davon nicht betroffen.
- **Farbpaare** (`MODERN_CYBER_PAIRS`, Hauptfarbe + Zweitfarbe): neon = Türkis + Magenta
  (Standard), classic = Gelb + Türkis, matrix = Grün + Türkis, blood = Rot + Türkis,
  violet = Violett + Türkis, ember_bright = Orange + Türkis, deepsea_bright = Blau + Türkis
  (`MODERN_CYBER_BRIGHT_PAIRS`); dazu je eine matte Schwester (`MODERN_CYBER_DARK_PAIRS`, seit
  12.12.2026 sieben): night = Petrol + Magenta (das matte Neon), classic_m, matrix_m, blood_m,
  violet_m (gedämpft + Petrol), ember = Orange + Petrol, deepsea = Blau + Türkis. Schwestern
  heißen gleich (`pair_label_key()` → `settings.pair_<name>`). Haupt- und Zweitfarbe
  der matten Paare haben zum Hintergrund mindestens Kontrast 4,5 (beide sind Schriftfarben).
  Lesen mit `pair_pref(settings)`, unbekannte Werte → neon.
  Die Palette hat dann zusätzlich `accent2`/`accent2_soft` (Zweitfarbe), `line` und
  `hov` werden aus der Hauptfarbe abgeleitet (leicht leuchtende Rahmen).
- **Cyberpunk-Aufbau:** Template wie immer, danach werden alle `border-radius` auf 0
  gesetzt (`_square()`) und `modern/anvil-cyberpunk.qss` **hinten** angehängt – gleiche
  Selektoren dort gewinnen. Darin: umrandete Knöpfe (Hauptfarbe; Zweitknöpfe wie
  Abbrechen/Zurück/Hell in `{{button2}}`/`{{button2_soft}}` = Zweitfarbe, bei pinker Zweitfarbe –
  Paare neon und night, `_is_pink()` – die Hauptfarbe), Monospace für Spaltenköpfe, Leistentitel,
  Zahlen und Statuszeile, Bereichsleisten mit 3-px-Akzentkante. Dunkel und Hell bleiben
  dadurch byte-gleich.
- **Laufzeit-Palette für Paint-Code:** `theme_color(rolle)` liefert den aktiven Token.
  Cyberpunk und Cyber-Red setzen zwei Schalter: `square` (eckig) und `mono` (Monospace).
  Paint-Code fragt `theme_radius(px)` (gibt im eckigen Design 0), Widget-eigenes QSS
  läuft durch `theme_corners(qss)`. Benutzt in: Mod-Liste (Schalter, Trennerbalken,
  Konflikt-Badge, Kategorie-Pill), Profilleiste, Cover-Knopf, Kategorie-Chips im
  Mod-Detail, Log-Bereich, Toast, Instanz-Chip (Werkzeugleiste),
  Instanz-Manager (Auswahl, Chips, Farbfelder), Spielkacheln im Assistenten, Glasschicht
  der Spielsperre, Zeitleiste des Crash-Helpers (`page_sessions.py`).
  Der Log-Bereich setzt sein QSS nur beim Anlegen – nach einem Live-Wechsel
  behalten vorhandene Einträge ihre Form bis zum Neustart.
  Kanten-Farbe `line` im Cyberpunk: aus der Hauptfarbe gemischt, bis der Kontrast
  zum Hintergrund mindestens 1,8 ist (`_cyber_line()`).
  Version und Priorität der Mod-Liste kommen bei `mono` über die
  FontRole des Modells in Monospace.
- **Einstellungen → Style** (`anvil/widgets/_settings_dialog/style.py`): vier
  Design-Karten; bei Cyberpunk werden statt der Akzentzeile die Farbpaare gezeigt
  und bei Cyber-Red die Varianten, je in zwei Reihen „Leuchtend“/„Matt“ (`_twin_rows()`,
  `QGridLayout`: die matte Schwester steht genau unter der leuchtenden). Diese Knöpfe sind
  schmaler (`#accentCard[twin="true"]`, Symbol 22 px), damit sieben nebeneinander auch auf
  Russisch passen. Akzent-, Paar-, Varianten- und Dichte-Knöpfe
  sind `_BoldSafeButton`: das QSS zeigt den gewählten Knopf fett, Qt misst aber mit der
  normalen Schrift – die Klasse plant die Breite für fett mit ein.
  Gespeichert wird in `accept()`, `reject()` stellt Design, Akzent, Dichte, Paar und Variante zurück.
- **Cyber-Red** (seit 11.12.2026, `anvil/styles/cyber_red.py`): warmes Schwarz-Rot nach der
  Crash-Doctor-Vorlage, Aufbau und Ecken wie Cyberpunk (`BOX_THEMES` in `dark_theme.py`).
  Statt eines Farbpaars **zehn Varianten** (`VARIANTS`): classic, red, teal, calm, yellow und
  je eine matte Schwester `<name>_m` (`MATTE_VARIANTS`, aus der leuchtenden abgeleitet: jede
  Farbe matt, nur `badge` bleibt leuchtend; Rot matt ist ganz ohne Gelb, Rahmen des aktiven
  Profils und „AKTIV“ türkis; die frühere Variante `matte` = `classic_m`,
  `variant_pref()` stellt sie um). Varianten geben jeder **Rolle** eine Farbe aus `COLORS`
  (Rot, Türkis, Gelb, Weiß, je leuchtend und matt): `title`, `frame`, `switch`, `button`, `button2`, `start`, `count`,
  `select`, `menu`, `profile` (Rahmen aktives Profil), `badge` („AKTIV“), `shared`
  („aus Default geteilt“, nie gleich `ok`/`warn`/Schrift – sonst verwechselbar).
  Trennlinien zwischen den Kästen hat nur das leuchtende B „Rot“ (`LINES`, `variant_lines()` → Token `r_divider`,
  sonst `line`); die anderen trennen wie Cyberpunk.
  Profilnamen (`#profileCardName`, nur im Aufbau mit Kästen): hellrot bei Klassik, Rot und Gelb
  (`PROFILE_NAMES`, matt → `red_m`), sonst Schriftfarbe; das aktive Profil türkis
  (`profile_name_colors()` → Tokens `r_profile_name`, `r_profile_name_on`). Weil der Name am
  Zustand der Karte hängt, poliert `ProfileCard.set_active()` auch das Namens-Label neu.
  Gesperrt (Spiel läuft) werden die Namen grau (`:disabled` → `txt3`) wie in den anderen Designs.
  `dark_theme._red_palette()` liefert dafür die Tokens `r_<rolle>`, `r_<rolle>_soft`,
  `_hover`, `_text`; `accent` = Schalter-Farbe (auch für Paint-Code), `accent2` = geteilt,
  `hov` = Auswahl, `button2` = Zweitknöpfe; ausgewählte Zeilen sind neutral hell
  (`row_select`, 12 % Weiß), sonst wären sie in Klassik und Rot (leuchtend wie matt) kaum von „geteilt“ zu unterscheiden. `line` ist fest (`#2c2227`, `BASE`), nicht wie
  bei Cyberpunk aus der Hauptfarbe gemischt. Ladereihenfolge: Template (+ `anvil-layout.qss`
  nur bei Kästen), `_square()`, `anvil-cyberpunk.qss`, `anvil-cyberpunk-layout.qss` (nur bei
  Kästen), dann `anvil-cyber-red.qss` (Farben der Rollen) und `anvil-cyber-red-layout.qss`
  (nur bei Kästen: Kastenkante, CHECK-IN, Profil-Karten), zuletzt `anvil-cyber-red-lines.qss`
  (nur bei Kästen **und** einer Variante mit Linien). Cyberpunk selbst bleibt
  unverändert. Gelbe Trennlinien zwischen den Kästen malt der Splitter-Griff (Verlauf, Mitte
  1/3, beim Überfahren/Ziehen breiter); zwischen Filter-Leiste und Mod-Liste liegt nur der
  feste Filter-Splitter (ohne Namen, Griff in `{{line}}`, nie gelb — sonst zwei Linien), dort malen `#filterStrip` und neben dem offenen Filter-Panel dessen Inhalt
  (`#filterPanelBody`) die Linie (`border-right`). `FilterPanel` selbst malt kein QSS (eigene
  QWidget-Unterklasse ohne `WA_StyledBackground`); zugeklappt ist der Inhalt versteckt.
  Lesen mit `cyber_red.variant_pref(settings)`, unbekannte Werte → classic.
  `apply_theme()`/`load_theme()` haben dafür den Parameter `variant`.
- **Hell/Dunkel-Knopf in der Titelzeile** (`anvil/_mainwindow/notifications.py`):
  aus Dunkel, Cyberpunk **und** Cyber-Red geht es nach Hell, aus Hell nach Dunkel. Paar und
  Variante bleiben gespeichert und sind beim nächsten Wechsel zu Cyberpunk/Cyber-Red wieder da.
- **Design und Aufbau:** Dunkel/Hell gehören zum gewohnten Aufbau, Cyberpunk und Cyber-Red zum
  Aufbau mit Kästen (`layout_mode.layout_for_theme()`, siehe 8b). Wechselt ein Design die Familie,
  gelten die Farben sofort, der Aufbau nach „Jetzt neu starten“.
- **Neue Widgets:** kein `setStyleSheet()` – das Theme-QSS wird vererbt. Wer doch
  eigene Farben/Ecken malen muss, nimmt `theme_color()` + `theme_radius()`.

---

## 9. Was NIEMALS passieren darf

1. **NIEMALS** Mod-Dateien direkt ins Game-Verzeichnis kopieren (nur Symlinks, außer Frameworks und GameCopyDeployPaths)
2. **NIEMALS** die Ordnerstruktur in `.mods/` verändern (Flatten nur für den obersten Wrapper-Ordner des Archivs, NICHT für Game-Verzeichnisse wie archive/, bin/, r6/). Gilt für **bestehende** Mod-Ordner; wie ein Mod beim Installieren erst zusammengebaut wird, regelt Abschnitt 5 (Groß-/Kleinschreibung)
3. **NIEMALS** Frameworks in `.mods/` oder modlist.txt ablegen
4. **NIEMALS** modlist.txt ändern ohne auch active_mods.json zu aktualisieren (bei Rename/Delete)
5. **NIEMALS** eine Reihenfolge an `mod_list_io` vorbei lesen oder schreiben. Jedes Profil hat seine eigene `<Profil>/modlist.txt` (`read_profile_modlist` / `write_profile_modlist`, für Rename/Delete `rename_mod_globally` / `remove_mod_globally`, die jede Liste anfassen). `.profiles/modlist.txt` ist nur die Reihenfolge von Default für ältere Versionen — sie wird mitgeschrieben, gelesen vor der Umstellung, für ein Profil ohne eigene Datei, beim Laden zum Vergleich mit Default (`shared_changed_elsewhere()`, eine ältere Version kann sie geändert haben, 7d), von `_each_modlist()` (Rename/Delete) und in `backup_io` (Sicherung, Wiederherstellen ohne Profil Default, Nachlesen nach dem Schreiben). Eine alte `<Profil>/modlist.txt` aus Versionen vor der gemeinsamen Liste wird nie gelesen. Einzige Ausnahme fürs Schreiben ohne Profil-Logik: das errechnete Haupt-Profil `.haupt/` über `write_plain_modlist()` (6l)
6. **NIEMALS** den Deploy-Mechanismus (Symlinks, Kopien, Manifest, Purge, Frameworks) ändern ohne ausdrückliche Zustimmung von Marc. Das schließt ein: `mod_deployer.py` samt Unterpaket `anvil/core/_mod_deployer/` (`deploy.py`, `purge.py`, `load_order.py`, `paths.py`), `GamePanel.silent_deploy`/`silent_purge` (`anvil/widgets/_game_panel/deploy.py`), GameCopyDeployPaths, GameDirectInstallMods, install_framework(), die Purge-Logik, `originals.py` (Merkzettel), und alles was bestimmt wie Dateien ins Game-Verzeichnis gelangen. Das Haupt-Profil (6l) ändert daran nichts: es leitet nur den Profilnamen um (`main_profile_name()` → `../.haupt`), den der Deployer wie jeden Profilnamen liest.
7. **NIEMALS** die Mod-Ordnerstruktur durch Flatten zerstören
8. **NIEMALS** einen Eintrag, der nur aus der ANZEIGE genommen wird (alte Framework-Ordner in `.mods/`, Presets, bei getrennten Profilen die Mods und Trenner der anderen Profile), beim Umsortieren seine Position in der modlist.txt verlieren lassen. Ohne Trennung: `merge_hidden_order()` — Ausgeblendetes hängt am vorherigen sichtbaren Nachbarn. Mit Trennung: `apply_visible_move()` — nur das Gezogene bewegt sich, alles Unsichtbare bleibt stehen (6d). Aus Default Geteiltes ist nicht ausgeblendet, es steht gedämpft in der Liste (6c)
9. **NIEMALS** Code ändern ohne vorher MO2-Referenz zu lesen (`/home/mob/Projekte/Fremd-Mod Manager/mo2-referenz/src/`)
10. **NIEMALS** eine Reihenfolge (modlist.txt, plugins.txt) aus einer sortierten Ansicht schreiben. Mod-Liste: Ansichtszeilen immer über `mapToSource` in Quellzeilen umrechnen, Verschieben nur solange `is_priority_order()` gilt. Plugins-Tab: `_persist_plugin_tree_order()` bricht in der ersten Zeile ab, solange nicht nach Index aufsteigend sortiert ist — diese Sperre darf nicht entfernt werden (siehe 8b)

---

## 10. Bekannte Unterschiede zu MO2 (bewusst anders)

1. **Physisches Deploy statt VFS** — Linux hat kein USVFS. Symlinks sind die Alternative.
2. **Getrennte Dateien** — modlist.txt (Reihenfolge, je Profil wie in der Referenz, `profile.cpp` `getModlistFileName()`) + active_mods.json (Aktiv-Status). Anders als die Referenz schreibt Anvil zusätzlich `.profiles/modlist.txt` als Reihenfolge von Default mit (ältere Versionen), und ein neues Profil beginnt nicht mit einer leeren `modlist.txt` (Referenz „Neu“: `touchFile`, `profile.cpp` Z. 98; dort hängt `refreshModStatus` nicht gelistete Mods an), sondern mit der Reihenfolge von Default und ohne eingeschaltete Mod (7d). „Kopieren“ (`createPtrFrom` → `copyFilesTo`) gibt es in Anvil nicht.
3. **modlist.txt nicht invertiert** — Einfacher zu lesen. Deployer reversed intern.
4. **Framework Direct-Install** — MO2 verwaltet keine Frameworks. Anvil hält sie in einer eigenen
   Ablage und kopiert sie nur während des Spiels ins Game-Dir (Overlay: in die Schicht), siehe 6.
4b. **Eigene Bereiche statt einer Liste** — MO2 zeigt jede Mod in einer einzigen Liste und filtert höchstens. Anvil zieht ganze Mod-Klassen (Frameworks, Charakter-Presets, Kleidung im Kleiderschrank, 6g) in eigene Bereiche unter der Liste. Aus Default geteilte Mods stehen gedämpft in der Liste (6c).
4c. **Mods hängen voneinander ab (Zusätze im Kleiderschrank)** — In der Referenz ist jede Mod unabhängig; Abhängigkeiten kennt sie nur zwischen Plugins (Masters). Anvil verbindet im Kleiderschrank Zusätze mit ihrer Haupt-Mod (Name, Archive, `modid` der `meta.ini` – nur Ziffern > 0, dieselbe Nummer allein führt nur zu einer Frage) und verteilt und schaltet sie gemeinsam; die Haupt-Mod kann dabei aus Default in den Kleiderschrank wandern (6g „Zusätze“).
4d. **Ziehen bei Filter mit fester Ablage-Regel** — Die Referenz lässt in der gefilterten Liste ziehen und zeigt einen roten Rahmen mit „Filter aufheben“. Anvil lässt auch ziehen, rechnet die Stelle aber selbst (`_filtered_drop_row`: unter die sichtbare Zeile darüber; ganz oben an den Listenanfang; gezogene Trenner hinter versteckte Zeilen; nicht in Gruppen hinein; an eigener Stelle nichts), damit nichts in einen versteckten Trenner fällt und kein Trenner versteckte Mods schluckt; bei Text/Mit Update steht die Leiste mit ✕ (6j). (18.–20.12.2026 war Ziehen beim Filtern gesperrt.)
4e. **Passender Trenner bringt seine Mods mit** — In der Referenz bleibt ein Trenner beim Filtern stehen, wenn er selbst oder eines seiner Kinder passt; seine übrigen Mods bleiben aber versteckt (dazu eine Wahl Trenner filtern/immer zeigen/immer verstecken). Anvil zeigt bei passendem Trenner-Namen alle seine Mods (Marcs Wunsch 20.12.2026: wer einen Trenner sucht, will seinen Inhalt sehen) und versteckt Trenner ohne passende Mod immer – keine eigene Wahl (6j).
4f. **Gleichnamige Trenner** — Die Referenz lehnt einen zweiten Trenner mit gleichem Namen ab. Anvil legt ihn mit
   stiller Nummer im Ordnernamen an (`deaktiviert~2_subseparator`) und zeigt sie nie (siehe 8) – Marc will je
   Bereich einen Unter-Trenner „deaktiviert“. In der modlist.txt steht der Ordnername samt Nummer.
4g. **Haupt-Profil (6l, nur Cyberpunk mit getrennten Profilen)** — In der Referenz rollt das Spiel genau die `modlist.txt` des gewählten Profils aus (`profile.cpp` `getModlistFileName()`). Anvil fasst mehrere fürs Spiel aktivierte Profile zu einer errechneten Liste `.haupt/` zusammen (Default zuerst, dann nach der Profil-Leiste); ein Trennername darf darin mehrfach stehen (je Profil ein Block).
5. **Deploy nur während des Spiels** — Nach dem Spiel räumt Anvil wieder ab; mit „Mods nach
   Spielende liegen lassen“ bleiben Symlinks und Kopien bis zum nächsten Abräumen (kein VFS, das
   beendet wird).
5a. **Fehlende Ordner werden nicht angelegt** — Die Referenz legt beim Start alle Ordner still an
   (`OrganizerCore::bootstrap()` → `createDirectory`). Anvil lädt ein Spiel ohne Mod-, Profil- oder
   andere Ordner nicht (nichts landet unter einem fehlenden Mountpunkt) und sagt es in einem Fenster;
   ein fehlender Download-Ordner allein sperrt nicht (8b „Ordner fehlt“).
5b. **Löschen nimmt eine Mod in mehreren Profilen nur aus diesem Profil** — Die Referenz löscht beim
   Entfernen immer den Mod-Ordner (`ModListViewActions::removeMods`). Bei „Eine Mod in mehreren Profilen“
   (6d, nur Cyberpunk) bleibt der Ordner, solange noch ein anderes Profil die Mod hat.
5c. **Abbrechen bei neuer Kleidung entfernt eine schon installierte Mod** (seit 15.12.2026) — Die Referenz
   bricht ab, bevor der Mod-Ordner entsteht (`RESULT_CANCELED`), und löscht sonst in den Papierkorb
   (`shellDelete`). Anvil fragt erst nach dem Installieren (WolvenKit braucht die entpackten Dateien): „Abbrechen“
   im Fenster „Neue Kleidung – wohin?“ entfernt die neuen Mods nach einer Rückfrage endgültig
   (`_delete_mod_folders`), außer sie sind inzwischen irgendwo an; das Download-Archiv bleibt (6g).
6. **Zwischengespeicherte Dateilisten** — MO2 liest den Mod-Baum bei jedem Refresh neu
   (`DirectoryRefresher::refresh()`). Anvil merkt sich die Dateiliste je Mod in
   `.modindex.json`, sonst dauert der Start bei mehreren hundert Mods zu lange.
   Ob eine Mod neu eingelesen werden muss, entscheidet ein Abdruck über alle
   Ordner der Mod (Pfad + Änderungszeit, blake2b). Die Zeit des Wurzelordners
   allein genügt nicht — eine Datei, die in einem Unterordner umbenannt wird,
   ändert sie nicht. Nicht erkannt wird ein an Ort und Stelle überschriebener
   Dateiinhalt; die Dateiliste stimmt dann trotzdem, nur die Größenangabe nicht.
   Der Deployer prüft zusätzlich vor jeder Mod (`ModIndex.refresh()`) und meldet
   über `DeployResult.missing_sources`, wenn eine Mod nicht vollständig ins Spiel
   gelangt ist. Das blockiert den Spielstart bewusst **nicht**.
7. **Zielpfade nach Schreibweise angeglichen** — kein Unterschied im Ansatz,
   sondern derselbe Mechanismus an anderer Stelle. Die Referenz löst die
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
   Anvil legt eine ZIP mit Reihenfolge, Aktiv-Status, Plugin-Liste, Gruppen und
   Spiel-Einstellungen **aller** Profile, dazu Kategorien, Eigenschaften, Framework-Zustand und
   allen meta.ini/FOMOD-Auswahlen an (Abschnitt 7b). Mods und Plugins, die nach der Sicherung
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
   zeigt in jedem Profil alle Mods. Seit 05.12.2026 schreibt Anvil bei getrennten Profilen auch die
   `modlist.txt` anderer Profile: das mit Default gekoppelte Profil bekommt für Geteiltes die Reihenfolge
   von Default (und umgekehrt), andere Profile ziehen verschobene geteilte Mods nach („Gleiche
   Reihenfolge“ in 6d). In der Referenz schreibt eine Prioritätsänderung nur die Liste des eigenen
   Profils (`profile.cpp`, `setModPriority` → `doWriteModlist`).
13. **Fenster „Was ist neu“** — einmal nach einem Update (`anvil/core/whats_new.py`, Einstellungen
   `General/last_seen_version` und `General/last_seen_notes`; frische Installation ohne Instanzen
   zeigt es nicht). Texte in `whats_new.*`. **Bei jedem Release den Text neu schreiben UND
   `NOTES_ID` ändern** — mit alter Kennung geht das Fenster nicht auf (lieber keins als ein altes).
   Ausnahme: Ein reiner Paket-Release ohne Neues in Anvil (z. B. 2.0.1, nur Flatpak-Laufzeit) lässt
   `NOTES_ID` stehen — wer die Vorversion schon hat, sieht kein Fenster, wer älter ist, bekommt deren Text.
   Knopf „Changelog öffnen“ führt zum CHANGELOG auf GitHub.
   **Aufbau von `whats_new.items`** (seit 2.0.2): eine Zeile je Eintrag — `# Gruppe`, `- Name | kurze
   Beschreibung`, `- Punkt ohne Namen`. `parse_items()`/`items_html()` machen daraus Rich-Text
   (Gruppe groß + fett, Name fett, Beschreibung darunter) in einer Scroll-Fläche; die Schriftgröße
   (14 px) kommt aus dem Theme (`#whatsNewDialog QLabel` in `anvil-modern.qss`). Alle 7 Sprachen
   brauchen dieselbe Gliederung (Test `tests/test_whats_new_gestaltung.py`).
   **Release (seit 2.0.0, 07.12.2026):** veröffentlicht wird auf GitHub (`./release.sh X.Y.Z` von `main`).
   Der CHANGELOG-Abschnitt `## [X.Y.Z]` ist Pflicht und wird der Release-Text (englisch) — fehlt er,
   bricht `release.sh` vor dem Versionssprung ab (Beta: Text „Release vX.Y.Zb1“). GitLab ist nur
   Sicherungskopie: `release.sh` pusht direkt nach dem Veröffentlichen Zweig + Tag
   zusätzlich nach `gitlab`, ohne Release/CI (nach einem Build-Abbruch von Hand: `git push gitlab <Zweig> <Tag>`).
14. **Neue Mod landet bei der Auswahl** (seit 02.12.2026) — Die Referenz nimmt nur die Zeile unter dem
   Rechtsklick (`modlistviewactions.cpp`, `findInstallPriority`): die neue Mod kommt über die Mod, bei
   einem Trenner ans Ende seines Blocks; Menü, Knopf und Download-Reiter installieren ans Ende.
   Anvil nimmt bei „Mod installieren …“ (Menü, Knopf, Rechtsklick) und im Download-Reiter die
   **Auswahl** in der Mod-Liste (`ModListView.install_row_for_selection`): ausgewählte Mod → direkt
   darunter; Trenner → erste Mod darin, zugeklappt ans Ende (wie beim Hineinziehen, `tree.py`).
   Ohne Auswahl oder bei Sortierung nach einer anderen Spalte als Priorität: Auffang-Trenner wie bisher.
   Die Stelle wird vor dem Framework-Vorfilter als **Ordnername** gemerkt (`_install_anchor` /
   `_row_for_anchor` in `anvil/_mainwindow/install.py`), weil ein mitinstalliertes Framework die
   Liste neu lädt und Zeilennummern und Auswahl dabei verloren gehen. Das gilt auch fürs Ablegen
   an einer Stelle und innerhalb von `_install_archives` (dort lädt z. B. das Ablegen von Presets
   neu). „Ganz unten“ heißt „hinter der letzten eigenen Zeile“: ein unterwegs angehängter
   Preset-Trenner bleibt hinter der neuen Mod. Fremde Zeilen (von Hand ins Spiel kopiert, stehen
   unten und nicht in der modlist) zählen dafür nicht. Eine ersetzte Mod behält ihren Platz.
15. **Nexus-Dateinamen mit Leerzeichen** (`anvil/core/nexus_filename_parser.py`) — Neben
   `Name-ID-1-2-3-Zeitstempel.zip` kommen Downloads als
   `Name ID Version JJJJ-MM-TTThh-mmZ Kennung.zip`. `parse_spaced_nexus_name` liest Name, ID und
   Version in drei Regeln, in dieser Reihenfolge: (1) Version aus einem Teil, beginnt mit Ziffer
   oder `v`; (2) ein Wort (`beta`, `r3`), nur wenn der Name nicht auf eine Zahl mit mindestens
   2 Stellen endet; (3) mehrteilig (`1.0 beta`) oder ganz ohne. `spaced_nexus_mod_name` liefert für
   `suggest_name` den Namen ohne Datum. Grenze: Steckt in einer mehrteiligen Version noch eine Zahl
   mit mindestens 2 Stellen (`AK 203 204 1978 2.0 beta …`, `AudioXL 33442 12 beta …`,
   `Mod for 2077 2.12 12345 1.0 beta …`), ist nicht eindeutig, wo Name, ID und Version liegen –
   dann keine ID. Grundsätzlich mehrdeutig bleiben Fälle wie `Mod 2077 1234 <Zeit>`. Trägt ein Name die ISO-Zeit, passt aber nicht, gibt
   `extract_nexus_mod_id` **None** zurück: vorher las der Rückfall die ID aus dem Datum („11“), der
   Name passte nicht zur vorhandenen Mod und es entstand eine zweite Mod statt der Frage „Ersetzen?“.
16. **Mod-Updates** (`anvil/core/nexus_updates.py`, `anvil/_mainwindow/updates.py`, seit 03.12.2026;
   Referenz: `mainwindow.cpp` `nxmUpdatesAvailable`/`nxmModInfoAvailable`, `modinforegular.cpp`
   `updateAvailable`, `installationmanager.cpp` `testOverwrite`) —
   Gezählt wird die **installierte Datei**: Nexus führt eine Kette alte Datei → neue Datei
   (`file_updates`); deren letztes **noch angebotenes** Glied (nicht OLD_VERSION/ARCHIVED/REMOVED,
   nicht versteckt) ist das Update genau dieser Datei. Ohne Nachfolger in der Kette gilt eine
   **später hochgeladene Datei mit demselben Titel und derselben Art** als Update
   (`newer_same_title`; nicht bei OPTIONAL/MISCELLANEOUS; ein Patch der Art UPDATE ersetzt keine Hauptdatei; eine als alt markierte eigene Datei bekommt so keinen Nachfolger, es bleibt beim Hinweis „als alt markiert“) – Autoren verknüpfen neue Hauptdateien oft nicht.
   **Abweichung:** Die Referenz nimmt ohne Nachfolger (Haupt-/Update-Datei) und bei unbekannter Datei
   die **Version der Mod-Seite**. Anvil nicht: bei Varianten (Lite/Full, Kopf/Körper) und Optionen
   gäbe das Fehlalarme. Eine neue Datei mit **anderem** Titel und ohne Kettenverweis bleibt deshalb
   unbemerkt, solange der Autor die alte nicht als alt markiert.
   - **Prüfung** im Hintergrund (`_UpdateWorker`, QThread, blockierende urllib-Abfragen; geschrieben
     wird nur im Haupt-Thread): einmal `updated.json?period=1m` für das Spiel, `md5_search` für nie
     geprüfte Mods ohne Nexus-Nummer, deren Archiv noch im Download-Ordner liegt, dann `files.json`
     nur für Mods, die nie geprüft wurden, sich seit der letzten Prüfung geändert haben oder älter als
     28 Tage geprüft sind. Unter 20 Restabfragen (Stunde oder Tag) hält sie an.
   - **Wann** (Abweichung: die Referenz prüft nur von Hand und nach einer Installation, nie von
     selbst): einmal am Tag beim Laden der Instanz (`Updates/last_check/<Instanz>` in den
     Einstellungen; nur gesetzt, wenn die Prüfung nicht abbrach), nach jeder Installation für die neuen
     Ordner (Einstellung „nach Installation prüfen“) und über „Nach Mod-Updates suchen“
     (☰, Menüleiste, Rechtsklick → Nexus-Infos). Jeder installierte Ordner wird sofort beim
     Installieren als „berührt“ gemerkt (`_updates_mark_touched`, unabhängig von der Einstellung):
     das Ergebnis einer laufenden Prüfung für ihn wird verworfen und – bei eingeschalteter
     Einstellung – danach eigens geprüft. Instanzwechsel hält eine laufende Prüfung an, Beenden
     wartet höchstens 25 s. Läuft gerade eine Installation (`_install_depth`), wartet jede
     Prüfung, bis sie fertig ist (`_updates_deferred` → `_updates_resume`) – sonst läse sie die
     Einträge von vor dem Ersetzen. **Kein Erzwingen** (Abweichung, Referenz: „Force-check“ für ausgewählte
     Mods): auch von Hand gilt Sammelabfrage + 28-Tage-Regel, wegen des Abfragelimits.
   - **Installierte Datei finden:** `fileid` (aus der Download-`.meta`, sonst aus einer früheren
     Prüfung) → `installationFile` = `file_name` auf Nexus (auch mit `_1`/` (1)`) → versteckt
     archivierte Datei über `old_file_name`/`old_file_id` der Kette → erst dann Dateititel = Ordnername
     (`find_by_title`), nur wenn eindeutig. Die Version allein reicht **nicht** (Varianten wie Kopf/Körper tragen oft dieselbe).
   - **meta.ini** (`UpdateResult.meta()`): `fileid`, `newestFileId`, `newestFileName`, `newestVersion`,
     `fileCategory`, `nexusUpdated`, `lastUpdateCheck`, `newestUploaded`, `newestGameVersions` (6k; immer
     geschrieben, leer ohne bekannte neueste Datei), bei Bedarf `modid`. Die Referenz kennt keine
     Spielversion; Anvil fragt vor Updates, die nicht zum Spiel passen (6k). `version` wird nur
     geschrieben, wenn keine echte da ist (leer oder Platzhalter `d<Jahr>.<Monat>.<Tag>.0`) oder die
     Mod frisch geladen wurde (`fileid` aus der `.meta`, noch nie geprüft) – die `.meta` trägt die
     Version der Mod-Seite, die Prüfung die der Datei. `nexusFileStatus` (immer 1) wertet Anvil
     nicht aus, dafür `fileCategory`. „Nexus-Infos abrufen“ schreibt `newestVersion` nicht mehr.
   - **Anzeige** (`update_info` in `models/_mod_list_model/rows.py`, nur nach einer Prüfung,
     `lastUpdateCheck`): Datei bekannt → anderes `newestFileId` = Update, außer die eingetragene
     Version ist schon so neu (der Archivname kann von einer älteren Installation stammen, z. B.
     Frameworks); gleiche Datei, aber zurückgezogen → Hinweis „als alt markiert“ mit der Version der
     aktuellen Hauptdatei. **Abweichung:** auch ARCHIVED zählt als zurückgezogen (Referenz: nur 4/6) –
     der Autor bietet die Datei nicht mehr an. **Abweichung:** ist die eingetragene Version schon so
     neu wie die gemeldete, schweigen beide Hinweise (Update und „als alt markiert“); die Referenz
     meldet 4/6 immer (`modinforegular.cpp` `updateAvailable`). Grund: Der Archivname kann von einer
     älteren Installation stammen (Frameworks, von Hand nachgezogene Dateien) – die Mod ist dann aktuell. Datei unbekannt → wie bisher Versionsvergleich mit der
     neuesten Hauptdatei (`_version_newer`: Abschnitte an `-`, `_`, `+`, Leerzeichen und
     Zahl→Buchstabe; Nullen am Ende eines Abschnitts zählen nicht; `1.2-beta` liegt vor `1.2`), ohne
     eigene Version das Nexus-Datum nach `installDate` (+60 s; beim Platzhalter einen Tag Luft).
     `ignoredVersion` unterdrückt den Hinweis („Version X überspringen“ / „… wieder melden“).
     Filter „Update verfügbar“ (`PROP_HAS_UPDATE`), Glocke mit Anzahl (nur im Profil sichtbare Mods).
     Ein zugeklappter Trenner zeigt das Symbol, wenn eine Mod darunter ein Update hat
     (`_any_child_has_update`).
   - **Update holen** (Rechtsklick): neue Datei bekannt → Download wie ein nxm-Link (Premium);
     verweigert Nexus den Link (403, kein Premium), öffnet sich die Dateiseite. Datei unbekannt oder
     nur „als alt markiert“ → Dateiseite, und Anvil merkt sich Mod-Nummer **und Ordner**
     (`_update_mod_requests`: Mod-Nummer → {Ordner: Zeit}, mehrere Varianten je Seite möglich,
     verfällt nach 24 h).
   - **Ein Klick** (seit 05.12.2026): Klick auf das Update-Symbol in der Spalte Version
     (`_DropTreeView._update_icon_row`: das Dekorations-Rechteck plus 3 px rundherum, nicht die
     Versionsnummer; Hand-Zeiger beim Darüberfahren; nur Linksklick ohne Zusatztaste) meldet nach der
     Doppelklick-Zeit `update_clicked(Ordnername)` → `_update_symbol_clicked`, dasselbe wie der
     Rechtsklick. Ein Doppelklick verwirft das und öffnet wie bisher die Details. Jeder neue Mausdruck in
     dieser Zeit (auch rechts) meldet den offenen Symbol-Klick sofort, noch vor dem, was der Druck
     auslöst – nichts wird verschluckt. Den zweiten Druck eines Doppelklicks liefert Qt als
     Doppelklick-Ereignis; `QTreeView::mouseDoubleClickEvent` reicht genau dieses Ereignis an
     `mousePressEvent` weiter, wenn es auf einer anderen Zelle landet als der erste Druck (sonst
     `doubleClicked` → Details); dort zählt es (Typ ≠ `MouseButtonPress`) nie als Symbol-Klick, auch nicht
     auf dem Symbol der Nachbarzeile. Bewegt sich die Maus beim Klicken weniger als
     `startDragDistance()`, zählt es noch als Klick. Trenner und Gruppenköpfe klappen wie bisher bei
     jedem Linksklick (auch mit Strg/Umschalt); auf einem Trenner klappt der Klick aufs Symbol nur auf/zu.
     Läuft für dieselbe Datei schon ein Link oder Download
     (`_update_is_loading`, auch ein von Hand über die Nexus-Seite gestarteter), wird nicht erneut
     angefordert (beide schrieben in dieselbe `.part`); gibt es für die Datei noch keinen Auftrag, wird er
     eingetragen, und dieser Download ersetzt die Mod danach (ein vorhandener Auftrag bleibt). Ebenso im
     Stapel (dort „übersprungen“). Eine gescheiterte oder leere Link-Antwort räumt `_pending_nxm_links`
     immer ab (`_drop_pending_link`), auch ohne Update-Auftrag – sonst gälte die Datei bis zum Neustart
     als „wird schon geladen“. Ein zweiter nxm-Link derselben Datei, solange die erste Anfrage oder
     ihr Download noch läuft (`_update_is_loading`), schickt keine zweite Anfrage (`_handle_nxm_link`,
     Hinweis `status.nexus_already_requested`) – sonst schrieben zwei Downloads in dieselbe `.part`, oder
     die zweite Antwort fände nach einem Fehler der ersten keinen Eintrag mehr. „Anhalten“ im Stapel
     löscht eine offene Anfrage nicht, sondern markiert sie `verworfen`: ihre Antwort startet keinen
     Download; ein neuer Klick auf dieselbe Datei nimmt sie wieder auf, statt eine zweite zu schicken.
     **Abweichung:** die Referenz weist doppelte Links ebenso ab, zeigt dafür aber ein Meldungsfenster
     („Already Queued“ / „Already Started“); Anvil nur 5 s einen Text in der Statusleiste. Das Wiederaufnehmen
     einer verworfenen Anfrage gibt es dort nicht.
     **Abweichung:** die Referenz holt Updates nie selbst – ein Doppelklick auf „Version“ öffnet dort
     die Mod-Info, und nach der Prüfung setzt sie nur den Filter „Update verfügbar“.
   - **Alle Updates holen** (`anvil/_mainwindow/updates_batch.py`, Fenster
     `anvil/dialogs/update_all_dialog.py`; **Abweichung:** in der Referenz gibt es das nicht): Liste
     aller Mods mit Update-Hinweis, wie die Mod-Liste ohne Mods anderer Profile und ohne Presets
     (eigener Bereich und eigene Installationsweiche), gruppiert nach dem Trenner darüber, Schalter = `CheckboxDelegate` der Mod-Liste. Der Schalter an der
     Trenner-Überschrift schaltet die ganze Gruppe und bleibt an, solange eine Mod darin an ist (sonst sähe eine
     einzeln abgewählte Mod aus wie eine abgeschaltete Gruppe); ein Klick auf Name oder Version schaltet die Zeile mit
     (nur linke Taste, auch am Schalter; ein Doppelklick schaltet überall zweimal, ändert also nichts). Startgröße
     820 × 660, auf kleinen Bildschirmen auf den freien Platz begrenzt.
     **Abweichung:** die Referenz zeigt bei gruppierten Listen einen dritten Zustand „teilweise an“, ein Klick darauf
     schaltet dort alle ein; Anvil zeigt „an“, und ein Klick schaltet alle aus (der Schiebe-Schalter kennt keinen Halbzustand).
     „Direkt“ heißt `newest_file_id` bekannt und ≠ `file_id`; die anderen stehen grau ohne Wahl.
     Frameworks (`plugin.is_framework_mod` über die Dateien des Mod-Ordners) stehen ebenfalls grau: ihr
     Archiv liefe in `_install_archives` durch die Framework-Weiche, nicht durchs Ersetzen. FOMOD-Mods
     zeigen auch im Stapel ihren Dialog (vorbelegt, im Fenster als „Installer fragt nach“ markiert, erkannt an
     `fomod_choices.json`); Abbruch = „übersprungen“, der Stapel geht weiter.
     Die Menüeinträge sind gesperrt ohne API-Schlüssel, während ein Stapel läuft, solange das Spiel läuft
     oder wenn nichts zu holen ist
     (`_updates_get_all_refresh` an `aboutToShow`).
     Der Stapel (`_Stapel`) arbeitet streng nacheinander über den normalen Weg
     (`_update_get_entry` → nxm → Download-Manager → `_update_install_later` → `_install_archives`).
     Erfolg = der Auftrag in `_update_requests` wurde ausgetragen; steht er nach der Installation noch,
     zählt die Mod als „nicht ersetzt“ und der Auftrag wird entfernt – außer der Nutzer hat selbst
     abgelehnt (FOMOD abgebrochen, eingemischt + Nein: `_update_user_skipped`), dann „übersprungen“.
     Auch eine Ausnahme in der Installation lässt den Stapel weiterlaufen (`finally`). HTTP 429 → Halt.
     Eine Desktop-Verknüpfung (`anvil-launch:`) während des Stapels holt nur das Fenster nach vorn.
     Die Framework-Erkennung merkt sich ihr Ergebnis je Ordner und Änderungszeit.
     Ein angefordertes Update einer installierten Mod läuft nicht durch die Framework-Vermutung
     (`detect_possible_framework`, `_update_requested`) – auch beim Ein-Klick. HTTP 429 erkennt der
     Stapel an „429“ oder „Rate Limit“ (so meldet es `NexusAPI`) und hält mit eigenem Text an
     (`updates.batch_stopped_rate_limit`). Das Fortschrittsfenster ist
     fenster-modal und wird von der Modal-Prüfung in `_update_install_later` ausgenommen (andere
     Dialoge lassen weiter warten). Wache: 90 s ohne Download-Start → wartet der Download noch in der
     Schlange, weiter warten, sonst „keine Antwort von Nexus“. Link mit 403 → im Stapel **keine**
     Dateiseite im Browser; zwei 403 ohne einen Erfolg → Halt mit Premium-Hinweis. Spiel läuft vor dem
     nächsten Eintrag → Halt; Spiel startet nach dem Laden →
     Halt, der Auftrag des schon geladenen Archivs bleibt für den Download-Reiter. „Anhalten“ bricht
     den laufenden oder noch eingereihten Download ab; `setValue` des Fortschrittsfensters verarbeitet
     Ereignisse, deshalb prüft `_update_batch_next` danach erneut, ob angehalten wurde. Fertiger
     Download ohne passende `.meta` → „nicht installiert“, nächste. Eingemischte Mod + Nein im Stapel →
     `_update_skip_archive`, das Archiv wird gar nicht installiert (einzeln: wie bisher normal weiter).
     Der Toast öffnet das Fenster erst per `QTimer.singleShot(0)` (sonst löscht er sich mitten im Dialog). Instanzwechsel → `_update_batch_abort`. Nach einer Prüfung ohne
     Abbruch bietet ein anklickbarer Toast „Alle holen“ an (Zahl = was der Stapel selbst holen kann).
   - **Was offen blieb** (`_update_rest_*` in `updates_batch.py`, Fenster
     `anvil/dialogs/update_rest_dialog.py`, seit 05.12.2026): `_Stapel.rest` merkt sich je Mod
     (Ordner, Art, Grund) für „nicht geklappt“ und „übersprungen“ (auch was nach „Anhalten“ offen war).
     Am Ende baut `_update_rest_items` daraus die Zeilen – nur Mods, die laut `_updates_batch_groups`
     noch ein Update haben – und hängt die grauen Mods an („nur über die Nexus-Seite“; Frameworks nicht,
     abgewählte nicht). Gibt es Zeilen, kommt statt der Meldung dieses **nicht modale** Fenster; sonst wie
     bisher die Meldung. „Auf Nexus“ → `_update_open_page` (dasselbe wie das Update-Symbol einer grauen
     Mod: `_update_mod_request_add` + Dateiseite). Die geladene Datei installiert **nicht** von selbst
     (`_on_update_download_finished` kennt nur Datei-Aufträge): erst beim Installieren aus dem
     Download-Reiter erkennt `_update_target_for` die Mod über den Seiten-Weg und fragt nach. Erfolg →
     `_update_after_success` → `_update_rest_mark` → ✓, Knopf weg. Enter = „Schließen“ (Link-Knöpfe ohne
     autoDefault). „Nochmal versuchen“ → `_update_rest_retry`: braucht den API-Schlüssel, nur Ordner, die
     `_direkt` sind, nicht während Stapel oder Spiel; schließt die Liste und startet einen neuen Stapel.
     Kommt die Liste, stehen die Namen der aktualisierten Mods im Log (`updates.rest_updated_log`). Glocke: die Meldung trägt
     `action=_update_rest_reopen(gen)` (`Notification.action`, Klick im `NotificationPanel` schließt das
     Panel und ruft sie per `QTimer.singleShot(0)`); eine ältere Meldung (andere `gen`) öffnet nichts,
     Statuszeile „gibt es nicht mehr“. Instanzwechsel (`_update_batch_abort`) schließt die Liste.
   - **Ersetzen** (`_update_target_for`, in `_install_archives` nach Preset-/Framework-Weiche, vor
     FOMOD): ohne Rückfrage, wenn das Archiv der angeforderte Download ist; mit Rückfrage, wenn es
     genau die gemeldete neue Datei ist (`fileID` oder `newestFileName`) oder die gemerkte Mod-Nummer
     trägt (`.meta`, Dateiname, sonst `md5_search` in einem eigenen Thread hinter einem modalen
     Wartefenster). Nur die Mod-Nummer bekannt → Rückfrage mit Vorbelegung **Nein** (könnte eine
     Option sein); mehrere passende oder angefragte Ordner → Auswahl, welcher ersetzt wird, oder „als
     neue Mod“. Ohne Auftrag schlägt Anvil nur im Profil **sichtbare** Mods vor (Abschnitt 6d).
     „Neu installieren“ läuft nicht durch diese Erkennung. Ein Auftrag wird erst nach gelungener
     Installation ausgetragen (`_update_request_done`) – Abbruch im FOMOD oder gescheiterte Sicherung
     lassen ihn stehen. Das Wartefenster der `md5_search` lässt sich nicht wegklicken. Der **Ordnername bleibt**, deshalb bleiben modlist.txt
     jedes Profils, active_mods.json, geteilte Mods, Profil-Zuordnung und Gruppen gültig. Die alte
     Fassung wandert vorher nach `.backups/Mod-Updates/<Ordner> (<Version>)` (Abweichung: die
     Referenz sichert nur auf Wunsch, als `<Mod>_backup` im Mod-Ordner) – im Haupt-Thread, auf
     demselben Laufwerk ein Umbenennen, sonst erst ganz kopieren, dann löschen (`_verschieben`;
     bleibt vom Original ein Rest, wird nicht darüber installiert und der Pfad der Sicherung genannt);
     scheitert die Installation, kommt sie zurück (bleibt dabei nur in der Sicherung ein Rest, ist
     das kein Fehler). FOMOD-Auswahl der alten Fassung wird vorgeschlagen, Kategorie, Notizen usw.
     bleiben. **Abweichung:** die Referenz übernimmt die alte meta.ini ganz; Anvil lässt
     `_NUR_ALTE_FASSUNG` weg: `version`, `newestVersion`, `ignoredVersion` (ein Update setzt
     „überspringen“ zurück), `nexusUpdated`, `installDate`, `installationFile`, `fileid`,
     `newestFileId`, `newestFileName`, `fileCategory`, `lastUpdateCheck`, `merged`, `newestUploaded`,
     `newestGameVersions`. Dieselbe Liste gilt für
     „Alle ersetzen“. Erst nach gelungener Installation
     (`_update_after_success`) gelten alle `.meta` des alten Ordners als nicht installiert
     (`download_meta.mark_not_installed`; Umbenennen: `rename_installed`, ebenfalls alle), und die neue
     Fassung bekommt `installationFile` sowie die gefundene `modid`/`fileid` (auch aus `md5_search`).
     Fertig geladen während das Spiel läuft → keine automatische Installation, der Auftrag bleibt für
     den Download-Reiter; das verzögerte Einspielen prüft vorher, ob der Auftrag noch besteht.
   - **Zusammenführen** (Überschreiben-Dialog, `install_from_extracted`): mischt wie die Referenz die
     Dateien in den vorhandenen Ordner (neue gewinnen). Die meta.ini der Mod bleibt, eine meta.ini im
     Archiv wird nicht übernommen (Abweichung: die Referenz kopiert sie mit). Geleert wird
     `_NACH_ZUSAMMENFUEHREN` (`newestFileId`, `newestFileName`, `fileCategory`, `lastUpdateCheck`,
     `nexusUpdated`, `newestUploaded`, `newestGameVersions`) – die Mod wird neu geprüft – und `merged=true` gesetzt.
     **Abweichung:** Kommt das Archiv von **derselben** Mod-Seite und kannte die Mod ihre Datei (`fileid`
     und/oder `installationFile`), bleiben diese samt `version`/`newestVersion`; `fileid` und Version des
     Archivs werden nicht übernommen (sonst hielte die Anzeige die Mod für aktuell). Die
     Referenz übernimmt die Angaben des eingemischten Archivs. Grund: eingemischt wird oft nur eine
     Option – mit deren Datei kämen Updates der Hauptdatei nie mehr. Mischt jemand eine neuere Fassung
     derselben Datei ein, statt zu ersetzen, meldet Anvil das Update weiter (sichtbar, „Version
     überspringen“ stellt es ab). Ausnahme: ist die `fileid` des Archivs genau die gemeldete neue Datei
     (`newestFileId`) oder ein offener Datei-Auftrag **für diese Mod** (`_update_requests`; Seiten-Aufträge
     zählen nicht, sie verfallen nach 24 h), gilt die Mod danach als aktuell – Datei und Version
     kommen aus der `.meta`, der Auftrag wird ausgetragen. Von einer **anderen** Seite (z. B. Übersetzung) gilt wie in der
     Referenz das neue Archiv ganz (`modid`, `fileid` aus dessen `.meta`, sonst leer), auch dessen `version`
     (in `doInstall` ist `merge` immer `false`, die Bedingung „nicht kleiner“ greift dort nie).
     Eine Mod mit `merged=true` ersetzt Anvil auf keinem Weg ohne Rückfrage („Update holen“, gemeldete
     neue Datei, Auswahl): Vorbelegung **Nein**, mit dem
     Hinweis, dass die eingemischten Dateien mit in die Sicherung kommen (`_update_ask_merged`). Nach
     einem Ersetzen fällt `merged` weg (steht in `_NUR_ALTE_FASSUNG`).
   Ohne `.meta` (oder mit einer `.meta` ohne `modID`, wie Anvil sie beim Ausblenden selbst anlegt)
   schreibt Anvil beim Installieren weiter **keine** Version aus dem Dateinamen, aber immer `installationFile` (Archivname) – damit findet die nächste Prüfung die Mod per `md5_search`.
17. **Spielsperre als Glasschicht** (seit 03.12.2026) — Die Referenz (`uilocker.cpp`,
    `createOverlay`) legt eine Schicht über die ganze Oberfläche mit einem Kasten und den
    Knöpfen Unlock / Exit Now / Cancel. Anvil sperrt dieselben Teile wie vorher, zeigt aber
    nur über der Mod-Liste ein weichgezeichnetes Glas mit Schloss und kleinem Hinweis; es gibt
    keinen Knopf, entsperrt wird per **Rechtsklick** aufs Glas. Grund: eine ruhige Fläche wie
    beim damaligen Framework-Schloss (seit 04.12. ebenfalls ein Glas, 19) statt eines Fensters (Entscheidung 03.12., `PLAN-sperre-glas.md`).
    Folge: Entsperren per Tastatur gibt es nicht mehr.
18. **Default mit einem Profil koppeln** (seit 04.12.2026) — Die Referenz kennt keine Sammlung:
    Jedes Profil startet sich selbst. Anvil lässt bei getrennten Profilen in Default bleiben und
    startet das gekoppelte Profil (6d, `coupling.py`). Grund: Marc sortiert und installiert in der
    Sammlung und will nicht für jeden Start das Profil wechseln (`PLAN-default-kopplung.md`).
19. **Frameworks nur gesperrt, solange das Spiel läuft** (seit 11.12.2026) — Die Referenz sperrt ihre
    Oberfläche nur während des Spiels. Anvil hatte erst eine Sperre je Framework, ab 04.12.2026 ein
    Dauer-Glas über der ganzen Liste mit „Entsperren“ für 5 Minuten. Seit 11.12.2026 gilt wie bei der
    Mod-Liste: Spielstart → gesperrt, Spielende → frei, keine Uhr. Grund: Marc fand das Dauer-Glas mit
    Uhr unnötig (`PLAN-framework-sperre-spiel.md`).
20. **Overlay als globaler Kernel-Mount** (seit 14.08.2026, gehärtet 04.12.2026) — Die Referenz legt ihr
    VFS nur über den gestarteten Prozessbaum (`usvfsconnector.cpp`). Anvil hängt das Overlay direkt am
    Spielordner ein, damit auch ein Start über Steam die Mods sieht. Folge: Der Mount überlebt Anvil und
    muss aktiv abgeräumt werden (nach dem Spiel, beim nächsten Start). Root nur über den geprüften Helfer
    (5, „OverlayFS-Deploy“). Die Schicht baut ein Kind im eigenen Benutzer-Namensraum mit den Rechten des Nutzers;
    der Helfer hängt sie nur noch an (`move_mount`).
---
21. **Nexus-Collections** (seit 05.12.2026) — Die Referenz kennt keine Collections (nur der Nexus-eigene
    Manager). **Link:** `anvil/core/nexus_collections.py` nimmt `nxm://<spiel>/collections/<slug>[/revisions/<n>]`
    oder die Nexus-Seite (nur Hosts nexusmods.com/www./next.), fragt die Revision per GraphQL v2
    (`collectionRevision`, API-Key) und lädt das Paket über `/v2/collections/…/download_link` (CDN braucht einen
    User-Agent, höchstens 64 MB) – ein .7z mit `collection.json`. Namen vom Autor laufen durch `clean_name`
    (nur druckbare Zeichen, Leerraum zusammengefasst, Mod 120 / Collection 60 Zeichen; ein Name auf
    `_separator` wird zu „… separator“, sonst wäre die Mod ein Trenner). Kein HTML aus Nexus: Kopf und Zusammenfassung im
    Fenster, der Kopf der Rest-Liste, das Etikett des Fortschrittsfensters und die Abschlussmeldung sind
    `PlainText` (ebenso jede Zeile der Log-Leiste, `LogEntry`), Tooltips laufen durch `plain_tooltip`; die Zusammenfassung höchstens 600 Zeichen. Ein Ordnername,
    der nach `_sanitize_name` auf `_separator` endet, wird zu „… separator“. Abgewiesen: BG3, ein
    anderes Spiel als die Instanz und **Spiele mit Plugin-Reihenfolge** (`PRIMARY_PLUGINS` gesetzt: Skyrim,
    Fallout, Starfield) – plugins.txt aus einer Collection zu übernehmen ist ein eigener späterer Schritt.
    **Plan:** `anvil/core/collection_plan.py`: `build_plan` (vorhanden = gleiche Mod- **und** Datei-Nummer, alle Kopien in `known_all`; dieselbe Mod in
    anderer Datei → `other`, im Fenster ein Hinweis;
    andere Quelle, `patches`, `fileOverrides` = nur von Hand), `deploy_order` (Phase, Platz, dann Regeln
    before/after als topologische Sortierung; Widersprüche fallen auf die Grundreihenfolge zurück),
    `anvil_order` = umgekehrt (oben gewinnt), `fomod_selection` (Schritte/Gruppen/Optionen per **Name**,
    sichtbare Schritte über die Flags, Pflicht-Optionen kommen immer mit; passt etwas nicht → None →
    FOMOD-Assistent, vorbelegt mit `fomod_prefill`; der Assistent wertet in `_gueltige_auswahl` nur Schritte
    aus, die der Reihe nach sichtbar sind – Vorbelegung verborgener Schritte zählt nicht), `needed_bytes`
    (Archiv + Mod = × `PLATZ_FAKTOR` 2, schon geladene × 1, plus einmal die größte Mod zum Entpacken; darunter
    warnt das Fenster nur) und `minimum_bytes` (jede neue Mod einmal in `.mods`, auch wenn ihr Archiv schon da ist – darunter ist
    „Installieren“ gesperrt). Die Zählzeile und die Hinweiszeile zu anderen Fassungen folgen dem Ziel: nur beim
    Ziel „aktuelles Profil“ ist die alte Fassung dort an. Tooltip je Zeile (der erste passende): vorhanden →
    ihr Ordner; Hand-Mod → Hinweis des Autors oder „von Hand“; sonst Hinweis des Autors; sonst bei `other` der
    andere Ordner. **Wiederverwenden:** Frameworks immer; ohne „Profile trennen“ alles; mit Trennung, was dem
    Zielprofil selbst gehört (nur beim Ziel „aktuelles Profil“, nach der Auswahl geprüft über `known_all`)
    oder was Default gehört und dort an ist (`set_targets` + `_sync_all_profiles`); sonst neu laden. Welche
    Kopie: `_collection_pick` (die des Zielprofils zuerst). Im Fenster rechnet `own_current` beim Ziel
    „aktuelles Profil“ dessen eigene Kopien nicht als Download. Ins Zielprofil eingeschaltet wird vor dem
    Abgleich, nicht-Default-Ziel zusätzlich über `_after_own_toggle` (sonst schaltet der Hauptschalter eine
    in Default ausgeschaltete geteilte Mod gleich wieder aus). Ziel
    Default: was dort aus war und geteilt ist (Rückgabe von `_sync_all_profiles`; hat sich ein anderes Profil
    geändert, zählen die Profilkarten neu – `_refresh_profile_counts`), geht durch den Hauptschalter auch in den geteilten Profilen an
    (Logzeile `collections.log_shared_too`). **Fenster:** `anvil/dialogs/nexus_collection_dialog.py`. Optionale Mods, die schon da sind, stehen bei den
    optionalen (aus, „schon da“) statt bei „vorhanden“ – sonst gingen sie ungefragt an. Hinweise des Autors
    je Mod (`instructions`) als Tooltip.
    Während es offen ist, gilt Anvil als beschäftigt (`_coll_fenster_offen`); danach wird Instanz/Beschäftigt
    erneut geprüft. Läuft eine normale Installation (`_install_depth`) oder ist ein modaler Dialog offen,
    lehnt der Link ab (`collections.busy_install`, Statuszeile + Log-Leiste); ein fertiges Abfrage-Ergebnis
    wartet (alle 3 s neu, `_coll_abruf` bleibt gesetzt = beschäftigt) – sonst liefe der Profilwechsel mitten in
    der Installation. `_collection_active` (Abfrage, Fenster oder Lauf) und „Alle Updates holen“ schließen sich
    gegenseitig aus (`_collection_busy`, `_updates_get_all_allowed`). **Ablauf:** `anvil/_mainwindow/collections.py` (`_Abruf` im Thread, sein Temp-Ordner per `temp_space.hold` vor dem Aufräumen geschützt; beim
    Beenden/Instanzwechsel abgekoppelt und über `_updates_stopped` abgewartet; `_Lauf` mit Zielprofil): `_handle_nxm_link` →
    Download-Signale → `_collection_install_now_for` (Installieren und Einsortieren in getrennten `try` – eine
    installierte Mod zählt auch, wenn das Einsortieren scheitert; `_collection_done` im `finally`, voller
    Datenträger hält an). meta-Dateien mit `ConfigParser(interpolation=None)` („%“ im Namen). Schon geladene Archive (ganz, `.meta` mit IDs) werden genommen, eine
    zweimal gelistete Datei nur einmal geladen. **Installation ohne Rückfragen** `anvil/_mainwindow/collection_install.py`,
    eigener Weg neben `_install_archives`: Preset-Weiche (kann bei Varianten fragen), Framework-Weiche
    (schon vorhanden laut `get_installed_frameworks` → bleibt; sonst `install_framework` +
    `_after_framework_install` + Begleit-Frameworks), Script-FOMOD → „nicht geklappt“, Name aus der Collection
    über `_unique_name`, meta.ini mit `collection=`, `.meta`-Vermerk, Ausblenden im Download-Reiter wie
    eingestellt, `_updates_mark_touched`. Bewusst **nicht**: Framework-Vermutung `detect_possible_framework`
    (fragt), Update-Prüfung nach der Installation (Collections legen Versionen fest; die tägliche Prüfung
    übernimmt), `_install_depth`. **Einsortieren** `_collection_place`: Trenner der Collection, darunter ihre
    Ordner in `anvil_order`; an geht nur der Trenner, **neu geladene Mods bleiben aus** (`enable=[]`, seit 07.12.:
    einschalten entscheidet der Nutzer, das Auswahlfenster sagt „kommt ausgeschaltet“), wiederverwendete schaltet
    `_collection_reuse` an; Charakter-Presets ebenso aus (`_install_presets_from(..., enable=False)`), Frameworks laufen sofort. meta `version`/`newestVersion` kommen aus der Collection (der Download kennt nur die
    neueste Fassung der Seite); ein neuer Block kommt **vor den ersten Trenner** (Mods ohne Trenner oben bleiben darüber, ohne
    Trenner ans Ende), ein vorhandener Trenner behält seinen Platz, wenn er im Zielprofil an ist
    (in anderen Profilen steht er nach 7d aus und ganz unten – dann gilt er als neu) und nicht das Ziel „neues
    Profil“ ist (`fresh`); eine doppelt gelistete Datei (gleiche Auswahl) wird nur einmal geladen und
    installiert, der zweite Eintrag nimmt denselben Ordner; der Trenner entsteht erst mit dem ersten Ordner (kein leerer Trenner). Ziel „neues Profil“
    (`_on_profile_created`): auch die wiederverwendeten Mods kommen unter den Trenner; Ziel „aktuelles Profil“:
    deine Ordnung bleibt, nur neue Mods stehen unter dem Trenner. Andere Profile bekommen neue Ordner nach 7d
    (oben, aus). **Nexus:** je Mod Mod-Info + Download-Link (wie bei „Alle Updates holen“). Link-Fehler →
    `_collection_link_failed` (vor `_update_download_failed` in `_on_nexus_error`): 429 hält an; ein 403 = „abgelehnt“ (`reason_refused`, kann
    wiederholt werden); zwei 403, ohne dass Nexus schon etwas geliefert hat (`nexus_geladen`) = kein Premium →
    anhalten. **Rest-Liste** =
    `UpdateRestDialog` (eigener Titel/Einleitung, `versions_only`, eigene Texte über `texts` – „Von Hand“/„Seite öffnen“ statt
    Nexus, Grund = Hinweis des Autors), Schlüssel `coll:<index>`; die Zusammenfassung zählt auch
    Wiederverwendetes; „Nochmal versuchen“
    nur im Zielprofil des Laufs, die Hand-Mods bleiben in der Liste; was inzwischen von Hand installiert wurde (gleiche Mod- und
    Datei-Nummer), wird nicht noch einmal geladen, sondern benutzt und einsortiert. Die Verknüpfung (`launch_instance_shortcut`)
    wird abgelehnt (`collections.busy`), solange eine Collection läuft. Die Vortex-Archiv-Reihenfolge wird
    nicht übernommen (bei Cyberpunk entscheidet der Dateiname; in echten Listen war sie leer).
22. **Framework-Updates, eigene Prüfung** (seit 09.12.2026) — Die Referenz prüft Mods, kennt aber keine
    Frameworks neben der Mod-Liste. Anvil prüft Frameworks für sich (`anvil/core/framework_updates.py`,
    `anvil/_mainwindow/fw_updates.py`): **einmal am Tag** 6 s nach dem Laden einer Instanz
    (`_fw_updates_daily`, QSettings `FwUpdates/last_check/<Instanz>` – gesetzt nur, wenn die Prüfung
    weder abgebrochen noch angehalten wurde und nicht alles scheiterte; nur mit API-Schlüssel und
    eingeschaltetem Nexus-Tracking wie `_updates_allowed`) und von Hand per Rechtsklick „Auf Updates
    prüfen“ im Framework-Bereich (prüft alle). Je installiertem Framework mit `nexus_id` eine
    `files.json`; Update = neueste **Hauptdatei** (`newest_main`; ohne MAIN-Datei die neueste nicht
    zurückgezogene) mit höherer Version. **Abweichung** von 10.16 (und der Referenz, die der Kette der
    installierten Datei folgt): Frameworks kommen oft von Hand oder als gewöhnliche Mod ins Spiel, ihre
    Datei-Nummer ist meist unbekannt – bekannt ist nur die Version aus dem Log. Ein Framework hat
    praktisch nur eine Hauptdatei, deshalb genügt sie. Nur dann kommt
    `changelogs.json` dazu (Zeilen zwischen installierter und neuer Version, neueste zuerst, höchstens 60).
    Ergebnis in `<Instanz>/framework_updates.json` (nicht geprüfte bleiben stehen), je Framework auch
    `uploaded` (Datum der neuen Hauptdatei) und `mentions` (genannte Spielversionen), beide für 6k. Haken für 6k: `_on_fw_updates_done` ruft
    `_game_patch_refresh`, `_fw_update_get` fragt vorher `_game_patch_fw_update_ok`. Die frühere
    Einzelprüfung (`update_check_framework`, Tag `fw_update:`) ist entfallen – sie schrieb bei
    unbekannter Version die **Nexus**-Version als installierte in `framework_state.json`.
    **Installierte Version** (`_fw_installed_versions`): Ist das Log jünger als die letzte Installation
    über Anvil (`read_framework_log_times` > `installed_at`, fehlt er: 0), gilt **nur das Log** – die
    `.meta` des Downloads und damit `framework_state.json`/`meta.ini` tragen die Version der Mod-Seite,
    nicht die der Datei (und Altdaten der entfallenen Einzelprüfung die Nexus-Version). Sonst die höchste
    aus Log, `framework_state.json` und
    `meta.ini` der verwalteten Mod-Ordner, deren `modid` leer ist oder zum Framework passt (ein Paket,
    das das Framework nur mitbringt, hat seine eigene Nummer). Platzhalter `d2025.11.12.0` und Texte
    ohne Zahl am Anfang („Final“) zählen nicht. Das Log liest das
    Spiel-Plugin (`read_framework_versions`/`read_game_version`, Standard leer); Cyberpunk:
    `anvil/core/framework_logs.py` – neuestes `red4ext/logs/red4ext-*.log` aus Spielordner und
    `.overwrite` („RED4ext (vX)“, „<Plugin> (version: X“, „Product version: X“ = Spielversion) und
    der letzte „CET version“-Eintrag im CET-Log (letzte 2 MB). **Anzeige:** Spalte 5 „Update“ im
    Framework-Bereich („→ 1.22.0“, Farbe `warn`, Update-Symbol), Spalte „Version“ zeigt die erkannte
    Version, die Leiste zählt „· n Update(s)“. Statuszeile und Protokoll nach jeder Prüfung; die Glocke
    bei Fund, beim Abfragelimit und immer, wenn von Hand geprüft wurde; dazu je Fund ein Glocken-Eintrag,
    dessen Klick das Update-Fenster öffnet (`_fw_update_get_by_name`, nur solange das Framework
    installiert ist) – unter dem Glas gibt es kein Rechtsklick-Menü. Jedes Paar (Instanz, Name, Version)
    kommt nur einmal in die Glocke (`_fw_updates_notified`); gescheiterte Abfragen stehen einzeln im
    Protokoll. **BG3** ist ausgenommen (Menüpunkt grau)
    (eigene Framework-Liste in `bg3.py`): `_fw_updates_check` und `_fw_refresh_panel` kehren dort sofort um.
    **Holen:** Rechtsklick „Update holen (x) …“ → `FrameworkUpdateDialog` (installiert, neu,
    Spielversion, Änderungen, Warnung zum Spiel-Patch; nie automatisch) → nxm-Weg wie bei Mods,
    Auftrag in `_fw_update_requests[(Mod, Datei)]`. Fertig geladen (`_on_fw_update_download_finished`)
    → `_try_install_as_framework(archiv, expect=Name)` (keine zweite Frage; ein anderes oder kein
    Framework im Archiv oder eine gescheiterte Installation gibt False → Warnung), während des Spiels
    alle 15 s neu versucht. Danach trägt `_fw_mark_installed` die Version der geholten Datei in
    `framework_state.json` und als `version`/`newestVersion` in die `meta.ini` der verwalteten Ordner ein (nur Ordner mit passender
    `modid`, nur wenn Mod- und Datei-Nummer zum Prüfergebnis passen) – die `.meta` des Downloads
    trägt nur die Version der Mod-Seite. Ohne Premium (403 im `_on_nexus_error` nach `_update_download_failed`) öffnet
    `_fw_update_download_failed` die Dateiseite; die nächste Datei derselben Mod (24 h) gilt als das
    Update. Instanzwechsel stoppt die Prüfung und leert die Aufträge, Beenden wartet auf sie (gemeinsamer
    Helfer `_stop_workers` in `_mainwindow/helpers.py`, auch für die Mod-Prüfung). Der Vergleich nutzt
    `version_key` aus `anvil/core/nexus_updates.py` (dieselbe Regel wie die Mod-Liste). Der Menüpunkt
    „Auf Updates prüfen“ steht auf jeder Zeile, sobald ein installiertes Framework eine Nexus-Nummer hat.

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
| `anvil/mainwindow.py` | `anvil/_mainwindow/` | layout (Kästen), layout_classic (gewohnt), layout_switch (Neustart-Hinweis), menus (☰/? und Aktionen), menus_classic (Menüleiste), view_state, instances, profiles, modlist, mod_actions, mod_context_menu, separators, groups, categories, presets, shared (Mods aus Default), owners (Profile trennen), multi_profile (Mod in mehreren Profilen), coupling (Default koppeln), frameworks, framework_menu, install, import_export, backup, storage, storage_missing (Ordner fehlt: Fenster), search (Suche mit Auswahl, Trefferbox, Sprung), folders, tools, conflicts, game_start, nexus, nexus_query, updates (Mod-Updates), updates_batch (Alle Updates holen), fw_updates (Framework-Updates), game_patch + game_patch_logs (Spiel-Patches, Sanduhr, 6k), crash_help (Crash-Helper), crash_order (Reihenfolge-Check), crash_scripts (Glocke „kein Mod-Skript läuft“, 6f), wardrobe (Kleiderschrank: Bereich, Menüs, Prüfung), wardrobe_sync (Kleiderschrank: Abgleich, hineinlegen, herausnehmen), wardrobe_groups (Kleiderschrank: feste Fächer, einsortieren, umbenennen), wardrobe_install (Kleiderschrank: neue Kleidung beim Installieren), wardrobe_addons (Kleiderschrank: Zusätze an ihrer Haupt-Mod), move_menu (Rechtsklick „In Profil verschieben“ mit Trenner-Wahl), marker_menu (eigene Markierungen), main_profile (Haupt-Profil: Schalter „Im Spiel“, Ansicht, Neuaufbau, 6l), body_sleep (nur ein Körper sichtbar, 6l), wardrobe_profile (Profil Kleiderschrank: Fächer als Trenner, Knöpfe, 6l), wardrobe_ids (Körper-IDs, 6l), wardrobe_pane_main (Kleiderschrank-Bereich im Haupt-Profil, 6l), translations (Übersetzungs-Mods, 6i), translation_follow (Übersetzung folgt ihrer Haupt-Mod, 6i), body_choice (Körper wählen, Sperre der Körper-Familien), body_buttons (Körper-Knöpfe über der Suche, 6h), collections + collection_install (Nexus-Collections), mod_picture (Nexus-Vorschaubild), notifications, bg3, helpers |
| `anvil/widgets/game_panel.py` | `anvil/widgets/_game_panel/` | tabs (Reiter, zwei Anordnungen), deploy, launch, proton_shims, redmod, watcher, executables, plugins, data_tabs, downloads, download_actions, items, helpers |
| `anvil/widgets/mod_list.py` | `anvil/widgets/_mod_list/` | sections, columns, extras (Frameworks/Presets), wardrobe (Kleiderschrank) + wardrobe_filter, tree, proxy, drop_target (Rahmen um den Ziel-Trenner beim Ziehen), delegates, scrollbar, slide_dock, filter_hint (Leiste „Liste gefiltert“), common |
| `anvil/models/mod_list_model.py` | `anvil/models/_mod_list_model/` | drag_drop, rows, constants |
| `anvil/widgets/profile_cards.py` | `anvil/widgets/_profile_cards/` | inline_edit, drag, widgets (Karte) — Aufbau mit Kästen |
| `anvil/widgets/profile_bar.py` | `anvil/widgets/_profile_bar/` | inline_edit, drag, styles, widgets — gewohnter Aufbau |
| `anvil/plugins/base_game.py` | `anvil/plugins/_base_game/` | detection, frameworks, hooks |
| `anvil/core/mod_deployer.py` | `anvil/core/_mod_deployer/` | deploy, purge, load_order, paths, result, originals |
| `anvil/core/bg3_mod_installer.py` | `anvil/core/_bg3_mod_installer/` | lifecycle, modlist, overrides, install, state, common |
| `anvil/core/grb_forge.py` | `anvil/core/_grb_forge/` | data, archive, append, fs, common (keine Hauptklasse – Modul reicht nur weiter) |
| `anvil/widgets/settings_dialog.py` | `anvil/widgets/_settings_dialog/` | ein Mixin je Reiter (`_build_<reiter>_tab()`) |
| `anvil/dialogs/mod_detail_dialog.py` | `anvil/dialogs/_mod_detail_dialog/` | eine Funktion `_build_<reiter>_tab()` je Reiter, editor, common |
| `anvil/dialogs/crash_help_window.py` | `anvil/dialogs/_crash_help_window/` | widgets, page_diagnosis, page_sessions, page_health (+ Voraussetzungen), page_mods, page_order (Reihenfolge), page_bisect, page_settings (+ Bericht) |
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
