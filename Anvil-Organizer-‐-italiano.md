# Anvil Organizer (Italiano)

Un gestore di mod nativo per Linux — l'alternativa open-source a Mod Organizer 2.

> ✅ **Funzionalità complete** — Le funzioni generali sono terminate. Lo sviluppo continua con correzioni di bug, plugin di gioco e applicazioni ausiliarie richieste da singoli giochi.

## Giochi supportati (7 completi + 28 Beta)

### Supporto completo

| Gioco | Motore | Note |
|-------|--------|------|
| Cyberpunk 2077 | REDengine 4 | CET, RED4ext, REDmod |
| Red Dead Redemption 2 | RAGE | ASI Loader |
| The Witcher 3: Wild Hunt | REDengine 3 | Script Merger |
| Baldur's Gate 3 | Divinity Engine | modsettings.lsx, NativeModLoader, BG3WASD |
| Skyrim Special Edition | Creation Engine | SKSE64 Proton Shim, impacchettamento BA2, plugins.txt |
| Fallout 4 | Creation Engine | F4SE Proton Shim, impacchettamento BA2, plugins.txt |
| Starfield | Creation Engine 2 | SFSE Proton Shim, Address Library |

### Beta (28 giochi — plugin pronto, feedback benvenuto)

| Gioco | Motore |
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

## Funzionalità

- Applicazione Linux nativa (Python + PySide6/Qt)
- Supporto multi-gioco tramite sistema di plugin
- Gestione dello spazio di archiviazione per componenti, istanze di gioco e l’intera directory dati di Anvil
- Sistema di plugin aperto — aggiungere nuovi giochi tramite interfaccia (File → Crea plugin di gioco)
- Editor di plugin per modificare plugin di giochi esistenti
- Definizioni di framework basate su JSON
- Sistema di profili con mod attivi per profilo (meglio di MO2!)
- Sottoseparatori: un livello dentro un separatore, come una sottocartella (clic destro → Tutte le mod → Crea sottoseparatore). Sono rientrati e si possono comprimere, trascinare (le loro mod li seguono), rinominare e colorare. Ciò che regola un separatore (condivisione da Default, cartella di destinazione, profilo) vale ancora per tutto il suo blocco. Non per Baldur's Gate 3
- Attivare le mod di un separatore: clic destro sul separatore → «Attiva tutte nel separatore» o «Disattiva tutte nel separatore». Sono incluse le mod dei suoi sottoseparatori. «Attiva tutti» (tutto il profilo) chiede prima conferma.
- Primo collegamento di un profilo appena creato a Default: una finestra chiede quali mod di Default riceve il profilo – copiare da un altro profilo, iniziare vuoto o spuntarle una per una. Prima viene fatto un backup
- Distribuzione tramite link simbolici per impostazione predefinita, con OverlayFS opzionale
- Integrazione API Nexus Mods (SSO-Login, chiave API, download diretti, link nxm://)
- Scheda info Nexus — recupera dettagli del mod con un clic, visualizza nel dialogo dettagli
- Rilevamento conflitti con indicatori visivi
- Categorie mod con assegnazione primaria/secondaria
- Rilevamento automatico dei framework e installazione diretta (CET, RED4ext, F4SE, SFSE, SKSE64, ecc.)
- Framework Reverse-Sync — rileva versioni più recenti dei framework e le preserva
- Crash-Helper per Cyberpunk 2077 (☰ / Strumenti → Crash-Helper): salva i log dopo ogni partita, mostra il sospetto con le prove, sessioni, salute e requisiti, suona la campanella a ogni nuovo crash e la «Bisezione» trova una mod che non scrive nulla nei log; l’allerta precoce mostra i nuovi errori di una mod («crepa») prima del crash e propone cosa fare (disattivare la mod, attivare un requisito, pagina Nexus); con Advanced Crash Reporter controlla anche che ogni mod attiva arrivi nel gioco; la pagina «Ordine di caricamento» trova le mod che si intralciano nel gioco (una patch sotto il suo originale, due corpi, una mod dei piedi di troppo, varianti attive insieme …), spiega perché e riordina con un clic; in «Interferiscono» mostra le mod che sostituiscono lo stesso punto del gioco o che Nexus indica come sostituite o incompatibili, con «Prova separata» (bisezione solo con quelle due mod) e «Voluto»; più mod per lo stesso tema (guida, negozi dei ripperdoc, prezzi, traffico) compaiono come suggerimento; in rosso vengono segnalate anche due mod che richiedono lo stesso slot di cyberware (ad es. Raven Gemini 3 ed Edgerunner Expanded; una patch che libera lo slot viene riconosciuta); durante l'installazione e all'attivazione la campanella avvisa se una mod disturba una mod attiva
- Patch del gioco per Cyberpunk 2077: una volta al giorno Anvil chiede a Steam la versione più recente del gioco (disattivabile: Impostazioni → Lista mod; Steam vede solo l'indirizzo IP). Se il tuo gioco è più vecchio, Anvil chiede prima di scaricare un aggiornamento di mod o framework probabilmente già fatto per la nuova patch («Scarica tutti gli aggiornamenti» li esclude all'inizio), e prima che Steam aggiorni il gioco all'avvio finché i framework non hanno un aggiornamento. Le mod che non hanno funzionato all'ultimo avvio (rifiutate da RED4ext o con uno script che non compila) mostrano una clessidra nella colonna «Versione»; sparisce appena la mod torna a funzionare
- Controllo aggiornamenti dedicato ai framework: una volta al giorno su Nexus, mostrato nella sezione framework e, prima di aggiornare, una finestra con versione installata e nuova, versione del gioco e modifiche
- Separatori pieghevoli con colori personalizzati
- Drag & drop con selezione multipla: sposta più mod contemporaneamente
- Pannello filtri con chip di proprietà e categorie
- Backup e ripristino (uno ZIP per istanza: ordine di caricamento, mod attivi, elenco dei plugin, gruppi e impostazioni di gioco di tutti i profili, framework attivi/disattivi, categorie, proprietà, meta.ini e scelte FOMOD — nessun file dei mod). Il ripristino sovrascrive nel gioco gli INI del profilo a cui appartengono in quel momento (di solito quello attivo), tranne se il gioco è in esecuzione, «INI locali» è disattivato o la pulizia della cartella di gioco non riesce
- Controllo aggiornamenti solo per installazioni dal codice sorgente (git): Aiuto → Cerca aggiornamenti. Le versioni Flatpak, AUR e AppImage non cercano aggiornamenti da sole
- Browser salvataggi (visualizzazione saves, apertura nel file manager)
- Evidenziazione conflitti mod (clic su mod → vincitori verde, perdenti rosso)
- Dialogo dettagli mod con navigazione avanti/indietro e scheda immagini
- Gestore link NXM (download con un clic da Nexus Mods)
- Blocco gioco attivo — l'interfaccia è bloccata mentre un gioco è in esecuzione
- SKSE64 Proton Shim (abilita SKSE64 su Linux/Proton per Skyrim SE)
- F4SE Proton Shim (abilita F4SE su Linux/Proton — prima mondiale!)
- SFSE Proton Shim (abilita SFSE su Linux/Proton)
- BG3 lista mod unificata con auto-deploy su modsettings.lsx
- BG3 supporto framework (NativeModLoader, BG3WASD)
- Distribuzione nativa degli archivi Forge di Ghost Recon Breakpoint con backup e ripristino verificati
- Multilingue (7 lingue: EN, DE, ES, FR, IT, PT, RU)
- Pannello log per il debug

## Pagine

- [Metodi di distribuzione e OverlayFS](Deployment-Methods-‐-italiano)
- [Installazione](Installation-‐-italiano)
