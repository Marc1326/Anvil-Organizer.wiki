## AppImage (recomendado)

Nenhuma instalação necessária — baixar, tornar executável, iniciar.

### Download
- [GitHub Releases](https://github.com/Marc1326/Anvil-Organizer/releases/latest)
- [Nexus Mods](https://www.nexusmods.com/cyberpunk2077/mods/TODO)

### Iniciar
```bash
chmod +x Anvil_Organizer-0.1.0-x86_64.AppImage
./Anvil_Organizer-0.1.0-x86_64.AppImage
```

---

## A partir do código-fonte

### Requisitos
- Python 3.11+
- Git

### Instalação rápida
```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
chmod +x install.sh
./install.sh
```

Isso cria um ambiente virtual, instala as dependências e adiciona uma entrada no menu de aplicações.

### Instalação manual

> ⚠️ A instalação manual não cria uma entrada no desktop. O aplicativo precisará ser iniciado pelo terminal a cada vez. Use `install.sh` ou o AppImage para uma melhor experiência.

```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

## Pacotes (em breve)
- 📦 AUR (Arch/CachyOS/Manjaro)
- 📦 .deb (Debian/Ubuntu/Mint)
- 📦 .rpm (Fedora/openSUSE)
