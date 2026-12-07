## Script de instalación (recomendado)

Un comando para instalar Anvil con entrada de escritorio y handler NXM:

```bash
curl -sSL https://raw.githubusercontent.com/Marc1326/Anvil-Organizer/main/Anvil-Organizer-installer.sh | bash
```

Esto descarga la última AppImage a `~/Applications/`, crea una entrada de escritorio y registra el handler de enlaces NXM. No requiere `sudo`.

---

## AppImage (manual)

Descargar desde [GitHub Releases](https://github.com/Marc1326/Anvil-Organizer/releases/latest), hacer ejecutable, iniciar:

```bash
chmod +x Anvil_Organizer-*-x86_64.AppImage
./Anvil_Organizer-*-x86_64.AppImage
```

---

## Paquete .deb (Debian / Ubuntu)

Descargar desde [GitHub Releases](https://github.com/Marc1326/Anvil-Organizer/releases/latest), luego:

```bash
sudo apt install ./anvil-organizer_*_amd64.deb
```

---

## AUR (Arch Linux, CachyOS, EndeavourOS, Manjaro)

```bash
paru -S anvil-organizer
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

> ⚠️ La instalación manual no crea una entrada de escritorio. La aplicación deberá iniciarse desde la terminal cada vez. Usa el script de instalación o el AppImage para una mejor experiencia.

```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```
