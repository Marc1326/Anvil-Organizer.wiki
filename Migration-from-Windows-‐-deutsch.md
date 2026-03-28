# Migration von Windows zu Linux

Du willst deine Mods von Windows (MO2) nach Linux (Anvil Organizer) umziehen? Diese Anleitung zeigt dir alle Möglichkeiten.

## Voraussetzungen

- Anvil Organizer auf Linux installiert
- Zugriff auf deine MO2-Daten (eine der folgenden Methoden)

## Methode 1: GoodbyeWindows Toolkit (empfohlen)

[GoodbyeWindows](https://github.com/Marc1326/GoodbyeWindows) ist ein kostenloses Tool, das den Umzug automatisiert.

### Ablauf

1. **Windows:** GoodbyeWindows Exporter starten
2. **Windows:** MO2-Instanz auswählen → exportieren
3. **Transfer:** .gbw-Datei per USB, Cloud oder Netzwerk übertragen
4. **Linux:** GoodbyeWindows Importer starten → in Anvil importieren

### Export-Modi

| Modus | Größe | Was wird übertragen? |
|-------|-------|---------------------|
| Nur Metadaten (.gbw) | ~KB | Load Order, Nexus IDs, Kategorien — Mods müssen auf Linux neu heruntergeladen werden |
| Voll-Export | Mehrere GB | Alle Mod-Dateien + Metadaten auf USB/externe Festplatte |
| Netzwerk | Mehrere GB | Direkter Transfer über LAN (kein USB nötig) |

## Methode 2: NTFS-Partition direkt lesen (Dual-Boot)

Wenn du Windows und Linux auf dem gleichen Rechner hast, kannst du die MO2-Daten direkt von der Windows-Partition lesen.

### NTFS-Partition einbinden

**1. Partition finden:**

```bash
lsblk -f
```

Suche nach Partitionen mit `ntfs` oder `ntfs3` als Dateisystem. Typisch: `/dev/sda1`, `/dev/nvme0n1p3`, etc.

**2. Mount-Punkt erstellen:**

```bash
sudo mkdir -p /mnt/windows
```

**3. Partition einbinden:**

```bash
sudo mount -t ntfs3 /dev/sda2 /mnt/windows
```

Ersetze `/dev/sda2` durch deine tatsächliche Partition.

**4. Berechtigungen setzen (falls Zugriff verweigert wird):**

```bash
sudo mount -t ntfs3 -o uid=$(id -u),gid=$(id -g),fmask=0022,dmask=0022 /dev/sda2 /mnt/windows
```

**5. Automatisch beim Booten einbinden (optional):**

Füge diese Zeile in `/etc/fstab` hinzu:

```
/dev/sda2  /mnt/windows  ntfs3  defaults,uid=1000,gid=1000,fmask=0022,dmask=0022  0  0
```

> **Tipp:** Verwende die UUID statt `/dev/sdX` für zuverlässigeres Mounting:
> ```bash
> blkid /dev/sda2
> ```
> Dann in fstab: `UUID=XXXX-XXXX /mnt/windows ntfs3 defaults,uid=1000,gid=1000 0 0`

### MO2-Daten finden

Nach dem Einbinden findest du MO2 typischerweise unter:

```
/mnt/windows/Users/<Name>/AppData/Local/ModOrganizer/
/mnt/windows/Modding/MO2/
/mnt/windows/Program Files/Mod Organizer 2/
```

### Manuell kopieren

```bash
# Mods kopieren
cp -r "/mnt/windows/Users/<Name>/AppData/Local/ModOrganizer/Skyrim/mods/" ~/Mods/

# Load Order übernehmen
cat "/mnt/windows/Users/<Name>/AppData/Local/ModOrganizer/Skyrim/profiles/Default/modlist.txt"
```

## Methode 3: USB-Stick / Externe Festplatte

1. **Windows:** MO2-Ordner auf USB kopieren:
   - `mods/` — alle Mod-Ordner
   - `profiles/` — Load Order und Einstellungen
   - `ModOrganizer.ini` — Instanz-Konfiguration
2. **Linux:** USB einbinden (passiert meist automatisch)
3. **Linux:** Mods in Anvil-Instanz kopieren oder GoodbyeWindows Importer nutzen

## Methode 4: Netzwerk-Transfer (LAN)

Mit dem GoodbyeWindows Toolkit:

1. **Windows:** Exporter starten → "Netzwerk-Transfer" wählen
2. **Windows:** IP-Adresse und PIN werden angezeigt
3. **Linux:** Importer starten → "Netzwerk" wählen → IP + PIN eingeben
4. Daten werden direkt über dein lokales Netzwerk übertragen

> **Voraussetzung:** Beide PCs müssen im gleichen Netzwerk sein.

## Was wird übertragen?

| Daten | Automatisch? | Hinweise |
|-------|-------------|----------|
| Load Order (modlist.txt) | Ja | Wird in Anvil v2-Format konvertiert |
| Mod-Dateien | Je nach Methode | Bei Metadaten-Export müssen Mods neu heruntergeladen werden |
| Nexus-IDs | Ja | Ermöglicht Re-Download über Nexus Mods |
| Kategorien | Ja | Werden in Anvil-Kategorien übernommen |
| Profile | Ja | Alle Profile werden importiert |
| Plugin-Reihenfolge | Ja | Für Spiele mit Plugin-System (Skyrim, Fallout) |
| INI-Tweaks | Nein | Müssen manuell übernommen werden |
| FNIS/Nemesis-Daten | Nein | Müssen auf Linux neu generiert werden |
| Savegames | Nein | Müssen manuell kopiert werden |

## Checkliste für den Umzug

- [ ] Alle gewünschten Mods auf Windows notiert/exportiert
- [ ] Nexus Mod Manager API Key bereit (für Re-Downloads)
- [ ] Linux-Distro installiert mit Anvil Organizer
- [ ] Spiel auf Linux installiert (Steam/GOG mit Proton)
- [ ] Genug Speicherplatz für Mods
- [ ] Bei NTFS: Windows vollständig heruntergefahren (kein Hibernate/Fast Startup!)

> **Wichtig:** Deaktiviere den Windows-Schnellstart (Fast Startup), sonst kann die NTFS-Partition nicht sicher eingebunden werden! Einstellung unter: Systemsteuerung → Energieoptionen → Auswählen, was beim Drücken von Netzschaltern geschehen soll → Schnellstart deaktivieren.

## Fehlerbehebung

### "Permission denied" bei NTFS

```bash
# Prüfe ob Windows vollständig heruntergefahren wurde
sudo ntfsfix /dev/sda2

# Neu einbinden mit expliziten Rechten
sudo mount -t ntfs3 -o uid=$(id -u),gid=$(id -g) /dev/sda2 /mnt/windows
```

### NTFS-Partition ist schreibgeschützt

Windows Fast Startup war aktiv. Lösung:
1. Windows starten → Fast Startup deaktivieren → Herunterfahren
2. Oder: `sudo ntfsfix -d /dev/sda2` (entfernt das Hibernate-Flag)

### Mod-Dateien haben falsche Groß-/Kleinschreibung

Linux unterscheidet Groß-/Kleinschreibung, Windows nicht. Anvil Organizer behandelt das automatisch beim Deploy.
