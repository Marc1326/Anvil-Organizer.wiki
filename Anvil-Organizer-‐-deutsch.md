# Anvil Organizer (Deutsch)

Ein nativer Linux Mod Manager — die Open-Source Alternative zu Mod Organizer 2.

> ✅ **Funktional fertig** — Der allgemeine Funktionsumfang ist abgeschlossen. Weiterentwickelt werden Bugfixes, Game-Plugins und spielbedingt notwendige Zusatz-Apps.

## Unterstützte Spiele (7 Voll + 28 Beta)

### Volle Unterstützung

| Spiel | Engine | Hinweise |
|-------|--------|----------|
| Cyberpunk 2077 | REDengine 4 | CET, RED4ext, REDmod |
| Red Dead Redemption 2 | RAGE | ASI Loader |
| The Witcher 3: Wild Hunt | REDengine 3 | Script Merger Support |
| Baldur's Gate 3 | Divinity Engine | modsettings.lsx, NativeModLoader, BG3WASD |
| Skyrim Special Edition | Creation Engine | SKSE64 Proton Shim, BA2-Packing, plugins.txt |
| Fallout 4 | Creation Engine | F4SE Proton Shim, BA2-Packing, plugins.txt |
| Starfield | Creation Engine 2 | SFSE Proton Shim, Address Library |

### Beta (28 Spiele — Plugin bereit, Feedback willkommen)

| Spiel | Engine |
|-------|--------|
| Mount & Blade II: Bannerlord | TaleWorlds Engine |
| Blade & Sorcery | Unity |
| Control | Northlight Engine |
| Dark Souls: Remastered | FromSoftware Engine |
| Darkest Dungeon | Custom Engine |
| Divinity: Original Sin Enhanced Edition | Divinity Engine |
| Dragon Age 2 | Eclipse Engine |
| Dragon Age: Origins | Eclipse Engine |
| Dragon's Dogma: Dark Arisen | MT Framework |
| Elden Ring | FromSoftware Engine |
| Fallout 3 | Gamebryo |
| Final Fantasy VII Remake | Unreal Engine 4 |
| Hogwarts Legacy | Unreal Engine 5 |
| Kingdom Come: Deliverance | CryEngine |
| Monster Hunter: World | MT Framework |
| Morrowind | Gamebryo |
| NieR: Automata | Custom Engine |
| No Man's Sky | Custom Engine |
| Oblivion Remastered | Unreal Engine 5 |
| Sekiro: Shadows Die Twice | FromSoftware Engine |
| Stardew Valley | Custom (SMAPI) |
| Stellar Blade | Unreal Engine 4 |
| Subnautica | Unity |
| The Witcher | Aurora Engine |
| The Witcher 2 | REDengine |
| Valheim | Unity |
| Fallout: New Vegas | Gamebryo |
| Ghost Recon Breakpoint | AnvilNext / Forge |

## Funktionen

- Native Linux-Anwendung (Python + PySide6/Qt)
- Multi-Game-Unterstützung über Plugin-System
- Speicherverwaltung für einzelne Komponenten, Spielinstanzen und das vollständige Anvil-Datenverzeichnis
- Offenes Plugin-System — neue Spiele per UI hinzufügen
- Profile mit separaten aktiven Mods
- Unter-Trenner: eine Ebene unter einem Trenner, wie ein Unterordner (Rechtsklick → Alle Mods → Erstelle Unter-Trenner). Sie sind eingerückt, lassen sich zuklappen, ziehen (ihre Mods wandern mit), umbenennen und einfärben. Was ein Trenner regelt (Teilen aus Default, Zielordner, Profil), gilt weiter für seinen ganzen Block. Nicht für Baldur's Gate 3
- Mods eines Trenners schalten: Rechtsklick auf den Trenner → „Aktiviere alle im Trenner“ oder „Deaktiviere alle im Trenner“. Mods in seinen Unter-Trennern zählen mit. „Aktiviere alle“ (ganzes Profil) fragt vorher nach.
- Erstes Koppeln eines neu angelegten Profils an Default: ein Fenster fragt, welche Mods aus Default das Profil bekommt – von einem anderen Profil übernehmen, leer starten oder einzeln anhaken. Vorher wird gesichert
- Symlink-Deployment als Standard und optionales OverlayFS
- Nexus Mods API, Direkt-Downloads und nxm://-Links
- Konflikterkennung und Kategorien
- Framework-Erkennung und Direktinstallation
- Crash-Helper für Cyberpunk 2077 (☰ / Werkzeuge → Crash-Helper): sichert nach jedem Spiel die Logs, zeigt den Verdächtigen mit Beweisen, Sitzungen, Gesundheit und Voraussetzungen, Glocke bei neuem Absturz und „Halbieren“, um eine stille Mod zu finden; die Frühwarnung zeigt neue Fehler einer Mod („Riss“) schon vor dem Absturz und schlägt vor, was hilft (Mod ausschalten, Voraussetzung einschalten, Nexus-Seite); mit Advanced Crash Reporter prüft er außerdem, ob jede eingeschaltete Mod im Spiel ankommt; die Seite „Reihenfolge“ findet Mods, die sich im Spiel im Weg stehen (Patch unter dem Original, zwei Körper, Fuß-Mod zu viel, Varianten doppelt an …), erklärt warum und sortiert auf Knopfdruck richtig; unter „Stören sich“ zeigt sie Mods, die dieselbe Stelle im Spiel ersetzen oder laut Nexus ersetzt bzw. unverträglich sind, mit „Getrennt testen“ (Halbieren mit genau diesen zwei Mods) und „Ist gewollt“; mehrere Mods zum selben Thema (Fahren, Ripperdoc-Läden, Preise, Verkehr) kommen als Hinweis; rot gemeldet werden auch zwei Mods, die denselben Cyberware-Platz brauchen (z. B. Raven Gemini 3 und Edgerunner Expanded – ein Patch, der den Platz freigibt, wird erkannt); beim Installieren und beim Einschalten meldet die Glocke eine Mod, die sich mit einer eingeschalteten stört
- Spiel-Patches bei Cyberpunk 2077: Anvil fragt einmal am Tag bei Steam nach der neuesten Spielversion (abschaltbar: Einstellungen → Mod-Liste; Steam sieht dabei nur die IP-Adresse). Ist dein Spiel älter, fragt Anvil, bevor es ein Mod- oder Framework-Update holt, das wohl schon für den neuen Patch gemacht ist („Alle Updates holen“ lässt solche erst einmal aus), und bevor Steam das Spiel beim Start aktualisiert, solange Frameworks noch kein Update dafür haben. Mods, die beim letzten Start nicht liefen (RED4ext lehnt sie ab oder ihr Skript lässt sich nicht übersetzen), bekommen eine Sanduhr in der Spalte „Version“ – sie verschwindet, sobald die Mod wieder läuft
- Eigene Update-Prüfung für Frameworks: einmal am Tag auf Nexus, Anzeige im Framework-Bereich, vor dem Update Fenster mit installierter und neuer Version, Spielversion und Änderungen
- Sicherung und Wiederherstellung (eine ZIP pro Instanz: Ladereihenfolge, aktive Mods, Plugin-Liste, Gruppen und Spiel-Einstellungen aller Profile, Frameworks an/aus, Kategorien, Eigenschaften, meta.ini und FOMOD-Auswahl — keine Mod-Dateien). Beim Wiederherstellen werden im Spiel die INIs des Profils überschrieben, dem sie gerade gehören (meist das aktive) — nicht bei laufendem Spiel, ausgeschalteten „Lokalen INIs“ oder wenn das Aufräumen des Spielordners scheitert
- SKSE64-, F4SE- und SFSE-Proton-Shims
- BG3-Auto-Deploy nach modsettings.lsx
- Natives Ghost-Recon-Breakpoint-Forge-Deployment mit verifiziertem Backup und Restore
- Sieben Sprachen: EN, DE, ES, FR, IT, PT, RU

## Seiten

- [Bereitstellungsmethoden und OverlayFS](Deployment-Methods-‐-deutsch)
- [Installation](Installation-‐-deutsch)
- [Speicherverwaltung](Storage-Management-‐-deutsch)
- [Ghost Recon Breakpoint](Ghost-Recon-Breakpoint-‐-deutsch)
- [Game-Plugin erstellen](Create-Game-Plugin-‐-deutsch)
- [Migration von Windows](Migration-from-Windows-‐-deutsch)
- [Proton Tools](Proton-Tools-‐-deutsch)
