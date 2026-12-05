## Script de instalación (recomendado)

Un comando para instalar Anvil con entrada de escritorio y handler NXM:

```bash
curl -sSL https://gitlab.com/Marc13261/anvil-organizer/-/raw/main/Anvil-Organizer-installer.sh | bash
```

Esto descarga la última AppImage a `~/Applications/`, crea una entrada de escritorio y registra el handler de enlaces NXM. No requiere `sudo`.

---

## AppImage (manual)

Descargar desde [GitLab Releases](https://gitlab.com/Marc13261/anvil-organizer/-/releases), hacer ejecutable, iniciar:

```bash
chmod +x Anvil_Organizer-*-x86_64.AppImage
./Anvil_Organizer-*-x86_64.AppImage
```

---

## Paquete .deb (Debian / Ubuntu)

Descargar desde [GitLab Releases](https://gitlab.com/Marc13261/anvil-organizer/-/releases), luego:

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
git clone https://gitlab.com/Marc13261/anvil-organizer.git
cd anvil-organizer
chmod +x install.sh
./install.sh
```

Esto crea un entorno virtual, instala las dependencias y añade una entrada en el menú de aplicaciones.

### Instalación manual

> ⚠️ La instalación manual no crea una entrada de escritorio. La aplicación deberá iniciarse desde la terminal cada vez. Usa el script de instalación o el AppImage para una mejor experiencia.

```bash
git clone https://gitlab.com/Marc13261/anvil-organizer.git
cd anvil-organizer
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```
