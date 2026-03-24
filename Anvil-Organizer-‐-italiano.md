# Anvil Organizer (Italiano)

Un gestore di mod nativo per Linux — l'alternativa open-source a Mod Organizer 2.

> ⚠️ **Sviluppo iniziale** — Anvil Organizer è in fase di sviluppo attivo. Potrebbero verificarsi bug e modifiche.

## Giochi supportati

| Gioco | Motore | Stato |
|-------|--------|-------|
| Cyberpunk 2077 | REDengine 4 | ✅ Supporto completo |
| Baldur's Gate 3 | Divinity Engine | ✅ Supporto completo |
| The Witcher 3 | REDengine 3 | ✅ Supporto completo |
| Red Dead Redemption 2 | RAGE | ✅ Supporto completo |
| Skyrim Special Edition | Creation Engine | 🔧 In sviluppo (sistema di load-order in sospeso) |
| Fallout 4 | Creation Engine | ✅ Supporto completo (F4SE Proton Shim, impacchettamento BA2) |
| Starfield | Creation Engine 2 | ✅ Supporto completo (SFSE Proton Shim, Address Library) |
| Fallout: New Vegas | Gamebryo | ⚠️ Plugin pronto (non testato) |
| Fallout 3 | Gamebryo | ⚠️ Plugin pronto (non testato) |
| Morrowind | Gamebryo | ⚠️ Plugin pronto (non testato) |
| Oblivion Remastered | Unreal Engine 5 | ⚠️ Plugin pronto (non testato) |
| Elden Ring | FromSoftware Engine | ⚠️ Plugin pronto (non testato) |
| Mount & Blade II: Bannerlord | TaleWorlds Engine | ⚠️ Plugin pronto (non testato) |
| Stardew Valley | Custom (SMAPI) | ⚠️ Plugin pronto (non testato) |

## Funzionalità

- Applicazione Linux nativa (Python + PySide6/Qt)
- Supporto multi-gioco tramite sistema di plugin
- Sistema di profili con mod attivi per profilo (meglio di MO2!)
- Distribuzione basata su link simbolici (nessun filesystem virtuale)
- Integrazione API Nexus Mods (SSO-Login, chiave API, download diretti, link nxm://)
- Scheda info Nexus — recupera dettagli del mod con un clic, visualizza nel dialogo dettagli
- Rilevamento conflitti con indicatori visivi
- Categorie mod con assegnazione primaria/secondaria
- Rilevamento automatico dei framework e installazione diretta (CET, RED4ext, F4SE, SFSE, ecc.)
- Framework Reverse-Sync — rileva versioni più recenti dei framework e le preserva
- Separatori pieghevoli con colori personalizzati
- Drag & drop con selezione multipla: sposta più mod contemporaneamente
- Pannello filtri con chip di proprietà e categorie
- Backup e ripristino (ZIP con preservazione meta.ini)
- Controllo automatico degli aggiornamenti (GitHub Releases)
- Browser salvataggi (visualizzazione saves, apertura nel file manager)
- Evidenziazione conflitti mod (clic su mod → vincitori verde, perdenti rosso)
- Dialogo dettagli mod con navigazione avanti/indietro e scheda immagini
- Gestore link NXM (download con un clic da Nexus Mods)
- Blocco gioco attivo — l'interfaccia è bloccata mentre un gioco è in esecuzione
- F4SE Proton Shim (abilita F4SE su Linux/Proton — prima mondiale!)
- SFSE Proton Shim (abilita SFSE su Linux/Proton)
- BG3 lista mod unificata con auto-deploy su modsettings.lsx
- BG3 supporto framework (NativeModLoader, BG3WASD)
- Multilingue (7 lingue: EN, DE, ES, FR, IT, PT, RU)
- Pannello log per il debug

## Pagine

- [Installazione](Installation-‐-italiano)
