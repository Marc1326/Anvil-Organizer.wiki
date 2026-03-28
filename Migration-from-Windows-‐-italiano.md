# Migrazione da Windows a Linux

Vuoi spostare le tue mod da Windows (MO2) a Linux (Anvil Organizer)? Questa guida copre tutti i metodi disponibili.

## Prerequisiti

- Anvil Organizer installato su Linux
- Accesso ai tuoi dati MO2 (tramite uno dei metodi seguenti)

## Metodo 1: GoodbyeWindows Toolkit (Consigliato)

[GoodbyeWindows](https://github.com/Marc1326/GoodbyeWindows) è uno strumento gratuito che automatizza il processo di migrazione.

### Flusso di lavoro

1. **Windows:** Avviare GoodbyeWindows Exporter
2. **Windows:** Selezionare l'istanza MO2 → esportare
3. **Trasferimento:** Spostare il file .gbw tramite USB, cloud o rete
4. **Linux:** Avviare GoodbyeWindows Importer → importare in Anvil

### Modalità di esportazione

| Modalità | Dimensione | Cosa viene trasferito? |
|----------|-----------|----------------------|
| Solo metadati (.gbw) | ~KB | Ordine di caricamento, ID Nexus, categorie — le mod devono essere riscaricate su Linux |
| Esportazione completa | Diversi GB | Tutti i file mod + metadati su USB/disco esterno |
| Rete | Diversi GB | Trasferimento diretto via LAN (nessun USB necessario) |

## Metodo 2: Leggere la partizione NTFS direttamente (Dual-Boot)

Se hai Windows e Linux sulla stessa macchina, puoi leggere i dati MO2 direttamente dalla partizione Windows.

### Montare una partizione NTFS

**1. Trovare la tua partizione:**

```bash
lsblk -f
```

Cerca le partizioni con `ntfs` o `ntfs3` come filesystem. Tipicamente: `/dev/sda1`, `/dev/nvme0n1p3`, ecc.

**2. Creare un punto di montaggio:**

```bash
sudo mkdir -p /mnt/windows
```

**3. Montare la partizione:**

```bash
sudo mount -t ntfs3 /dev/sda2 /mnt/windows
```

Sostituisci `/dev/sda2` con la tua partizione reale.

**4. Impostare i permessi (se l'accesso è negato):**

```bash
sudo mount -t ntfs3 -o uid=$(id -u),gid=$(id -g),fmask=0022,dmask=0022 /dev/sda2 /mnt/windows
```

**5. Montaggio automatico all'avvio (opzionale):**

Aggiungi questa riga in `/etc/fstab`:

```
/dev/sda2  /mnt/windows  ntfs3  defaults,uid=1000,gid=1000,fmask=0022,dmask=0022  0  0
```

> **Consiglio:** Usa l'UUID invece di `/dev/sdX` per un montaggio più affidabile:
> ```bash
> blkid /dev/sda2
> ```
> In fstab: `UUID=XXXX-XXXX /mnt/windows ntfs3 defaults,uid=1000,gid=1000 0 0`

### Trovare i dati MO2

Dopo il montaggio, MO2 si trova tipicamente in:

```
/mnt/windows/Users/<Nome>/AppData/Local/ModOrganizer/
/mnt/windows/Modding/MO2/
/mnt/windows/Program Files/Mod Organizer 2/
```

## Metodo 3: Chiavetta USB / Disco esterno

1. **Windows:** Copiare la cartella MO2 sulla USB:
   - `mods/` — tutte le cartelle mod
   - `profiles/` — ordine di caricamento e impostazioni
   - `ModOrganizer.ini` — configurazione dell'istanza
2. **Linux:** Collegare la USB (di solito si monta automaticamente)
3. **Linux:** Copiare le mod nell'istanza Anvil o usare GoodbyeWindows Importer

## Metodo 4: Trasferimento di rete (LAN)

Con il GoodbyeWindows Toolkit:

1. **Windows:** Avviare l'Exporter → scegliere "Trasferimento di rete"
2. **Windows:** Vengono mostrati indirizzo IP e PIN
3. **Linux:** Avviare l'Importer → scegliere "Rete" → inserire IP + PIN
4. I dati vengono trasferiti direttamente tramite la rete locale

> **Requisito:** Entrambi i PC devono essere sulla stessa rete.

## Cosa viene trasferito?

| Dati | Automatico? | Note |
|------|-----------|------|
| Ordine di caricamento (modlist.txt) | Sì | Convertito nel formato Anvil v2 |
| File mod | Dipende dal metodo | L'esportazione di soli metadati richiede il riscaricamento |
| ID Nexus | Sì | Permette il riscaricamento da Nexus Mods |
| Categorie | Sì | Mappate alle categorie Anvil |
| Profili | Sì | Tutti i profili vengono importati |
| Ordine dei plugin | Sì | Per giochi con sistema di plugin (Skyrim, Fallout) |
| Modifiche INI | No | Devono essere trasferite manualmente |
| Dati FNIS/Nemesis | No | Devono essere rigenerati su Linux |
| Salvataggi | No | Devono essere copiati manualmente |

## Lista di controllo per la migrazione

- [ ] Tutte le mod desiderate annotate/esportate su Windows
- [ ] Chiave API Nexus Mod Manager pronta (per i download)
- [ ] Distribuzione Linux installata con Anvil Organizer
- [ ] Gioco installato su Linux (Steam/GOG con Proton)
- [ ] Spazio su disco sufficiente per le mod
- [ ] Per NTFS: Windows completamente spento (niente Ibernazione/Avvio rapido!)

> **Importante:** Disattiva l'Avvio rapido di Windows, altrimenti la partizione NTFS non può essere montata in sicurezza! Impostazione: Pannello di controllo → Opzioni risparmio energia → Specifica comportamento pulsanti di alimentazione → Disattiva avvio rapido.

## Risoluzione dei problemi

### "Permesso negato" su NTFS

```bash
sudo ntfsfix /dev/sda2
sudo mount -t ntfs3 -o uid=$(id -u),gid=$(id -g) /dev/sda2 /mnt/windows
```

### La partizione NTFS è in sola lettura

L'Avvio rapido di Windows era attivo. Soluzione:
1. Avviare Windows → disattivare l'Avvio rapido → spegnere
2. Oppure: `sudo ntfsfix -d /dev/sda2`

### I file mod hanno maiuscole/minuscole errate

Linux distingue maiuscole e minuscole, Windows no. Anvil Organizer gestisce questo automaticamente durante il deployment.
