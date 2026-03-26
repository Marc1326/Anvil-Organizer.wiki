## AppImage (recomendado)

No necesita instalación — descargar, hacer ejecutable, iniciar.

### Descarga
- [GitHub Releases](https://github.com/Marc1326/Anvil-Organizer/releases/latest)
- [Nexus Mods](https://www.nexusmods.com/cyberpunk2077/mods/TODO)

### Iniciar
```bash
chmod +x Anvil_Organizer-1.1.0-x86_64.AppImage
./Anvil_Organizer-1.1.0-x86_64.AppImage
```

---

## Desde el código fuente

### Requisitos
- Python 3.11+
- Git

### Instalación rápida
```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
chmod +x install.sh
./install.sh
```

Esto crea un entorno virtual, instala las dependencias y añade una entrada en el menú de aplicaciones.

### Instalación manual

> ⚠️ La instalación manual no crea una entrada de escritorio. La aplicación deberá iniciarse desde la terminal cada vez. Usa `install.sh` o el AppImage para una mejor experiencia.

```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

## Paquetes (próximamente)
- 📦 AUR (Arch/CachyOS/Manjaro)
- 📦 .deb (Debian/Ubuntu/Mint)
- 📦 .rpm (Fedora/openSUSE)
