## Скрипт установки (рекомендуется)

Одна команда для установки Anvil с ярлыком и обработчиком NXM-ссылок:

```bash
curl -sSL https://gitlab.com/Marc13261/anvil-organizer/-/raw/main/Anvil-Organizer-installer.sh | bash
```

Скрипт загружает последнюю AppImage в `~/Applications/`, создаёт ярлык на рабочем столе и регистрирует обработчик NXM-ссылок. `sudo` не требуется.

---

## AppImage (вручную)

Скачать с [GitLab Releases](https://gitlab.com/Marc13261/anvil-organizer/-/releases), сделать исполняемым, запустить:

```bash
chmod +x Anvil_Organizer-*-x86_64.AppImage
./Anvil_Organizer-*-x86_64.AppImage
```

---

## Пакет .deb (Debian / Ubuntu)

Скачать с [GitLab Releases](https://gitlab.com/Marc13261/anvil-organizer/-/releases), затем:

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
git clone https://gitlab.com/Marc13261/anvil-organizer.git
cd anvil-organizer
chmod +x install.sh
./install.sh
```

Скрипт создаёт виртуальное окружение, устанавливает зависимости и добавляет ярлык в меню приложений.

### Ручная установка

> ⚠️ Ручная установка не создаёт ярлык на рабочем столе. Приложение придётся запускать из терминала каждый раз. Используйте скрипт установки или AppImage для лучшего опыта.

```bash
git clone https://gitlab.com/Marc13261/anvil-organizer.git
cd anvil-organizer
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```
