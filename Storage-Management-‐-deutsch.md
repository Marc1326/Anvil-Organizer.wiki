# Speicherverwaltung

Verfügbar ab Anvil Organizer **v1.6.1**.

Anvil kann Mod-Manager-Daten in ein anderes Verzeichnis oder auf ein anderes Laufwerk verschieben. Die Pfade werden erst umgestellt, nachdem die kopierten Daten geprüft wurden.

## Assistent öffnen

Der Assistent ist über folgende Einträge erreichbar:

- **Sicherung → Speicherorte verschieben …**
- **Werkzeuge → Speicherorte verschieben …**
- **Einstellungen → Pfade → Speicher verwalten …**

## Migrationsumfang

- aktuelles Spiel
- mehrere ausgewählte Spiele
- alle Spiele
- vollständiges Anvil-Datenverzeichnis

Bei Spielmigrationen können Mods, Downloads, Profile, Overwrite, Backups, Cache oder die vollständige Instanz ausgewählt werden.

## Sicherheitsablauf

Anvil führt Migrationen in dieser Reihenfolge aus:

1. Quelle inventarisieren, ohne Symlinks zu verfolgen.
2. Ziel und verfügbaren Speicherplatz prüfen.
3. Daten in einem Hintergrundprozess kopieren.
4. Dateien und Symlinks prüfen. Verfügbar sind vollständige SHA-256- und schnelle Verifikation.
5. Konfigurierte Pfade atomar umstellen.
6. Instanz neu indexieren und vom neuen Ort deployen.
7. Quelldaten behalten.

Unterbrochene Kopien verwenden ein Journal und temporäre `.anvil-part`-Dateien und können fortgesetzt werden. Schlägt die Pfadumstellung, das Neuladen oder das Deployment fehl, stellt Anvil die vorherige Konfiguration wieder her. Quelldaten werden niemals automatisch gelöscht.

## Vollständiges Anvil-Verzeichnis verschieben

Die vollständige Basismigration wird geplant und während eines kontrollierten Neustarts ausgeführt. Laufzeitdateien wie der Single-Instance-Socket werden ausgeschlossen. Anvil übernimmt den globalen Basispfad erst nach erfolgreichem Kopieren und Prüfen.

Das Basisverzeichnis kann außerdem beim ersten Start ausgewählt werden.

## Externe Laufwerke und Wiederfinden

Ist ein konfigurierter externer Speicherort nicht verfügbar, arbeitet Anvil fail-closed: Ein fehlender Mountpfad wird nicht neu angelegt und es erfolgt kein stiller Fallback in ein anderes Verzeichnis.

Ein Fenster sagt, welcher Ordner fehlt – und dass deine Mods **nicht** gelöscht sind:

- **Nur der Download-Ordner fehlt:** Das Spiel lädt ganz normal, nur neue Downloads gehen nicht. Du kannst den Ordner neu anlegen (nur, wenn der Ordner darüber da und nicht leer ist – ein leerer Ordner ist oft der Einhängepunkt einer nicht angeschlossenen Festplatte), einen anderen Ordner wählen oder später entscheiden.
- **Ein anderer Ordner fehlt** (Mods, Profile, Overwrite …): Die Mod-Liste bleibt leer, bis der Ordner wieder da ist – so kann nichts deine echten Listen überschreiben. Schließe die Festplatte an und drücke **Nochmal versuchen**, oder wähle den Ordner, in dem die Daten jetzt liegen. Anvil nimmt ihn nur, wenn es dort die passenden Daten findet.

Verschobene Komponenten und vollständige Anvil-Verzeichnisse erhalten Identitätsmarker. Über **Einstellungen → Pfade → Verschobenen Speicherort finden …** kann ein Kandidatenordner ausgewählt werden. Anvil prüft den Marker und durchsucht niemals automatisch ganze Laufwerke.

## Empfehlungen

- Spiel vor der Migration schließen.
- Leeres Zielverzeichnis mit ausreichend freiem Speicher verwenden.
- Alte Quelle behalten, bis Anvil neu gestartet und die Instanz geprüft wurde.
- Quelle erst danach manuell entfernen.
- Unbekannte Speicherkonfigurationen zuerst mit einer Wegwerf-Instanz testen.

## Aktuelle Einschränkung

Baldur's Gate 3 ist vom generischen Spiel-Speicherassistenten ausgeschlossen, weil es ein eigenes Deployment- und Zustandsmodell verwendet. Die vollständige Migration des Anvil-Datenverzeichnisses ist davon unabhängig.
