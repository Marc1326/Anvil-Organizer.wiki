# Migración de Windows a Linux

¿Quieres mover tus mods de Windows (MO2) a Linux (Anvil Organizer)? Esta guía cubre todos los métodos disponibles.

## Requisitos previos

- Anvil Organizer instalado en Linux
- Acceso a tus datos de MO2 (mediante uno de los métodos siguientes)

## Método 1: GoodbyeWindows Toolkit (Recomendado)

[GoodbyeWindows](https://github.com/Marc1326/GoodbyeWindows) es una herramienta gratuita que automatiza el proceso de migración.

### Flujo de trabajo

1. **Windows:** Ejecutar GoodbyeWindows Exporter
2. **Windows:** Seleccionar instancia MO2 → exportar
3. **Transferir:** Mover archivo .gbw por USB, nube o red
4. **Linux:** Ejecutar GoodbyeWindows Importer → importar en Anvil

### Modos de exportación

| Modo | Tamaño | ¿Qué se transfiere? |
|------|--------|---------------------|
| Solo metadatos (.gbw) | ~KB | Orden de carga, IDs de Nexus, categorías — los mods deben descargarse de nuevo en Linux |
| Exportación completa | Varios GB | Todos los archivos de mods + metadatos a USB/disco externo |
| Red | Varios GB | Transferencia directa por LAN (sin USB) |

## Método 2: Leer partición NTFS directamente (Dual-Boot)

Si tienes Windows y Linux en la misma máquina, puedes leer los datos de MO2 directamente desde la partición de Windows.

### Montar una partición NTFS

**1. Encontrar tu partición:**

```bash
lsblk -f
```

Busca particiones con `ntfs` o `ntfs3` como sistema de archivos. Típicamente: `/dev/sda1`, `/dev/nvme0n1p3`, etc.

**2. Crear punto de montaje:**

```bash
sudo mkdir -p /mnt/windows
```

**3. Montar la partición:**

```bash
sudo mount -t ntfs3 /dev/sda2 /mnt/windows
```

Reemplaza `/dev/sda2` con tu partición real.

**4. Establecer permisos (si el acceso es denegado):**

```bash
sudo mount -t ntfs3 -o uid=$(id -u),gid=$(id -g),fmask=0022,dmask=0022 /dev/sda2 /mnt/windows
```

**5. Montaje automático al iniciar (opcional):**

Añade esta línea en `/etc/fstab`:

```
/dev/sda2  /mnt/windows  ntfs3  defaults,uid=1000,gid=1000,fmask=0022,dmask=0022  0  0
```

> **Consejo:** Usa el UUID en vez de `/dev/sdX` para un montaje más fiable:
> ```bash
> blkid /dev/sda2
> ```
> En fstab: `UUID=XXXX-XXXX /mnt/windows ntfs3 defaults,uid=1000,gid=1000 0 0`

### Encontrar datos de MO2

Después de montar, MO2 normalmente se encuentra en:

```
/mnt/windows/Users/<Nombre>/AppData/Local/ModOrganizer/
/mnt/windows/Modding/MO2/
/mnt/windows/Program Files/Mod Organizer 2/
```

## Método 3: USB / Disco externo

1. **Windows:** Copiar carpeta MO2 al USB:
   - `mods/` — todas las carpetas de mods
   - `profiles/` — orden de carga y configuración
   - `ModOrganizer.ini` — configuración de instancia
2. **Linux:** Conectar USB (normalmente se monta automáticamente)
3. **Linux:** Copiar mods a instancia Anvil o usar GoodbyeWindows Importer

## Método 4: Transferencia por red (LAN)

Con el GoodbyeWindows Toolkit:

1. **Windows:** Iniciar Exporter → elegir "Transferencia por red"
2. **Windows:** Se muestra la dirección IP y el PIN
3. **Linux:** Iniciar Importer → elegir "Red" → introducir IP + PIN
4. Los datos se transfieren directamente por tu red local

> **Requisito:** Ambos PCs deben estar en la misma red.

## ¿Qué se transfiere?

| Datos | ¿Automático? | Notas |
|-------|-------------|-------|
| Orden de carga (modlist.txt) | Sí | Convertido al formato Anvil v2 |
| Archivos de mods | Depende del método | La exportación de solo metadatos requiere descargar de nuevo |
| IDs de Nexus | Sí | Permite la descarga desde Nexus Mods |
| Categorías | Sí | Mapeadas a categorías de Anvil |
| Perfiles | Sí | Todos los perfiles se importan |
| Orden de plugins | Sí | Para juegos con sistema de plugins (Skyrim, Fallout) |
| Ajustes INI | No | Deben transferirse manualmente |
| Datos FNIS/Nemesis | No | Deben regenerarse en Linux |
| Partidas guardadas | No | Deben copiarse manualmente |

## Lista de verificación para la migración

- [ ] Todos los mods deseados anotados/exportados en Windows
- [ ] Clave API de Nexus Mod Manager lista (para descargas)
- [ ] Distribución Linux instalada con Anvil Organizer
- [ ] Juego instalado en Linux (Steam/GOG con Proton)
- [ ] Suficiente espacio en disco para mods
- [ ] Para NTFS: Windows completamente apagado (¡sin Hibernación/Inicio rápido!)

> **Importante:** Desactiva el Inicio rápido de Windows, de lo contrario la partición NTFS no puede montarse de forma segura. Configuración: Panel de control → Opciones de energía → Elegir el comportamiento de los botones de encendido → Desactivar inicio rápido.

## Solución de problemas

### "Permiso denegado" en NTFS

```bash
sudo ntfsfix /dev/sda2
sudo mount -t ntfs3 -o uid=$(id -u),gid=$(id -g) /dev/sda2 /mnt/windows
```

### La partición NTFS es de solo lectura

El Inicio rápido de Windows estaba activo. Solución:
1. Iniciar Windows → desactivar Inicio rápido → apagar
2. O: `sudo ntfsfix -d /dev/sda2`

### Los archivos de mods tienen mayúsculas/minúsculas incorrectas

Linux distingue mayúsculas de minúsculas, Windows no. Anvil Organizer maneja esto automáticamente durante el despliegue.
