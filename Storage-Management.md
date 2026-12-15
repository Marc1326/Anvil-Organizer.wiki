# Storage Management

Available in Anvil Organizer **v1.6.1 and newer**.

Anvil can move mod-manager data to another directory or drive without switching paths before the copied data has been verified.

## Open the wizard

Use one of these entries:

- **Backup → Move storage locations…**
- **Tools → Move storage locations…**
- **Settings → Paths → Manage storage…**

## Migration scopes

- Current game
- Multiple selected games
- All games
- Complete Anvil data directory

For game migrations you can select mods, downloads, profiles, overwrite, backups, cache, or the complete instance.

## Safety model

Anvil performs migrations in this order:

1. Inventory the source without following symlinks.
2. Check the target and available space.
3. Copy in a background worker.
4. Verify files and symlinks. Full SHA-256 and fast verification modes are available.
5. Switch configured paths atomically.
6. Reindex the instance and deploy from the new location.
7. Keep the source data.

Interrupted copies use a journal and temporary `.anvil-part` files so they can be resumed. If path switching, reload, or deployment fails, Anvil restores the previous configuration. Source data is never deleted automatically.

## Moving the complete Anvil directory

The complete data-directory migration is scheduled and performed during a controlled restart. Runtime files such as the single-instance socket are excluded. Anvil switches the global base path only after copy and verification succeed.

The base directory can also be selected during first run.

## External drives and recovery

Configured external locations fail closed when a drive is unavailable: Anvil does not recreate a missing mount path and does not silently fall back to another directory.

A window tells you which folder is missing and that your mods are **not** deleted:

- **Only the downloads folder is missing:** the game loads normally, only new downloads are off. You can create the folder again (only if the folder above it exists and is not empty – an empty folder is often the mount point of a drive that is not connected), choose another folder, or decide later.
- **Another folder is missing** (mods, profiles, overwrite, …): the mod list stays empty until the folder is back, so nothing can overwrite your real lists. Connect the drive and press **Try again**, or choose the folder where the data is now – Anvil only accepts it if it finds the matching data there.

Moved components and complete Anvil directories contain identity markers. Use **Settings → Paths → Find moved storage location…** and select the candidate folder. Anvil validates the marker; it never scans complete disks automatically.

## Recommendations

- Close the game before migrating data.
- Use an empty target directory with enough free space.
- Keep the old source until you have restarted Anvil and checked the instance.
- Remove the old source manually only after you are satisfied with the result.
- Test unfamiliar storage setups with a disposable instance first.

## Current limitation

Baldur's Gate 3 is excluded from the generic per-game storage wizard because it has a separate deployment and state model. The complete Anvil data-directory migration remains independent of game-specific mod deployment.
