## Скрипт установки (рекомендуется)

Одна команда для установки Anvil с ярлыком и обработчиком NXM-ссылок:

```bash
curl -sSL https://raw.githubusercontent.com/Marc1326/Anvil-Organizer/main/Anvil-Organizer-installer.sh | bash
```

Скрипт загружает последнюю AppImage в `~/Applications/`, создаёт ярлык на рабочем столе и регистрирует обработчик NXM-ссылок. `sudo` не требуется.

---

## AppImage (вручную)

Скачать с [GitHub Releases](https://github.com/Marc1326/Anvil-Organizer/releases/latest), сделать исполняемым, запустить:

```bash
chmod +x Anvil_Organizer-*-x86_64.AppImage
./Anvil_Organizer-*-x86_64.AppImage
```

---

## Пакет .deb (Debian / Ubuntu)

Скачать с [GitHub Releases](https://github.com/Marc1326/Anvil-Organizer/releases/latest), затем:

```bash
sudo apt install ./anvil-organizer_*_amd64.deb
```

---

## AUR (Arch Linux, CachyOS, EndeavourOS, Manjaro)

```bash
paru -S anvil-organizer
```

---

## Из исходного кода

### Требования
- Python 3.11+
- Git

### Быстрая установка
```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
chmod +x install.sh
./install.sh
```

Скрипт создаёт виртуальное окружение, устанавливает зависимости и добавляет ярлык в меню приложений.

### Ручная установка

> ⚠️ Ручная установка не создаёт ярлык на рабочем столе. Приложение придётся запускать из терминала каждый раз. Используйте скрипт установки или AppImage для лучшего опыта.

```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```
