## Script de instalação (recomendado)

Um comando para instalar o Anvil com entrada no desktop e handler NXM:

```bash
curl -sSL https://raw.githubusercontent.com/Marc1326/Anvil-Organizer/main/Anvil-Organizer-installer.sh | bash
```

Isso baixa a última AppImage para `~/Applications/`, cria uma entrada no desktop e registra o handler de links NXM. Não requer `sudo`.

---

## AppImage (manual)

Baixar de [GitHub Releases](https://github.com/Marc1326/Anvil-Organizer/releases/latest), tornar executável, iniciar:

```bash
chmod +x Anvil_Organizer-*-x86_64.AppImage
./Anvil_Organizer-*-x86_64.AppImage
```

---

## Pacote .deb (Debian / Ubuntu)

Baixar de [GitHub Releases](https://github.com/Marc1326/Anvil-Organizer/releases/latest), depois:

```bash
sudo apt install ./anvil-organizer_*_amd64.deb
```

---

## AUR (Arch Linux, CachyOS, EndeavourOS, Manjaro)

```bash
paru -S anvil-organizer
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

> ⚠️ A instalação manual não cria uma entrada no desktop. O aplicativo precisará ser iniciado pelo terminal a cada vez. Use o script de instalação ou o AppImage para uma melhor experiência.

```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```
