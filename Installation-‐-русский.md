## AppImage (рекомендуется)

Установка не требуется — скачайте, сделайте исполняемым, запустите.

### Загрузка
- [GitHub Releases](https://github.com/Marc1326/Anvil-Organizer/releases/latest)
- [Nexus Mods](https://www.nexusmods.com/cyberpunk2077/mods/TODO)

### Запуск
```bash
chmod +x Anvil_Organizer-1.1.0-x86_64.AppImage
./Anvil_Organizer-1.1.0-x86_64.AppImage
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

> ⚠️ Ручная установка не создаёт ярлык на рабочем столе. Приложение придётся запускать из терминала каждый раз. Используйте `install.sh` или AppImage для лучшего опыта.

```bash
git clone https://github.com/Marc1326/Anvil-Organizer.git
cd Anvil-Organizer
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

## Пакеты (скоро)
- 📦 AUR (Arch/CachyOS/Manjaro)
- 📦 .deb (Debian/Ubuntu/Mint)
- 📦 .rpm (Fedora/openSUSE)
