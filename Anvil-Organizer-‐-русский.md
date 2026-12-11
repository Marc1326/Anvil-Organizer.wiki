# Anvil Organizer (Русский)

Нативный менеджер модов для Linux — альтернатива Mod Organizer 2 с открытым исходным кодом.

> ✅ **Функционально завершён** — Общий набор функций готов. Разработка продолжается в виде исправлений ошибок, игровых плагинов и вспомогательных приложений, необходимых отдельным играм.

## Поддерживаемые игры (7 полных + 28 Бета)

### Полная поддержка

| Игра | Движок | Примечания |
|------|--------|------------|
| Cyberpunk 2077 | REDengine 4 | CET, RED4ext, REDmod |
| Red Dead Redemption 2 | RAGE | ASI Loader |
| The Witcher 3: Wild Hunt | REDengine 3 | Script Merger |
| Baldur's Gate 3 | Divinity Engine | modsettings.lsx, NativeModLoader, BG3WASD |
| Skyrim Special Edition | Creation Engine | SKSE64 Proton Shim, упаковка BA2, plugins.txt |
| Fallout 4 | Creation Engine | F4SE Proton Shim, упаковка BA2, plugins.txt |
| Starfield | Creation Engine 2 | SFSE Proton Shim, Address Library |

### Бета (28 игр — плагин готов, отзывы приветствуются)

| Игра | Движок |
|------|--------|
| Mount & Blade II: Bannerlord | TaleWorlds Engine |
| Blade & Sorcery | Unity |
| Control | Northlight Engine |
| Dark Souls: Remastered | FromSoftware Engine |
| Darkest Dungeon | Custom Engine |
| Divinity: Original Sin Enhanced Edition | Divinity Engine |
| Dragon Age 2 | Eclipse Engine |
| Dragon Age: Origins | Eclipse Engine |
| Dragon's Dogma: Dark Arisen | MT Framework |
| Elden Ring | FromSoftware Engine |
| Fallout 3 | Gamebryo |
| Final Fantasy VII Remake | Unreal Engine 4 |
| Hogwarts Legacy | Unreal Engine 5 |
| Kingdom Come: Deliverance | CryEngine |
| Monster Hunter: World | MT Framework |
| Morrowind | Gamebryo |
| NieR: Automata | Custom Engine |
| No Man's Sky | Custom Engine |
| Oblivion Remastered | Unreal Engine 5 |
| Sekiro: Shadows Die Twice | FromSoftware Engine |
| Stardew Valley | Custom (SMAPI) |
| Stellar Blade | Unreal Engine 4 |
| Subnautica | Unity |
| The Witcher | Aurora Engine |
| The Witcher 2 | REDengine |
| Valheim | Unity |
| Fallout: New Vegas | Gamebryo |
| Ghost Recon Breakpoint | AnvilNext / Forge |

## Возможности

- Нативное приложение для Linux (Python + PySide6/Qt)
- Поддержка нескольких игр через систему плагинов
- Управление хранилищем для компонентов, игровых экземпляров и всего каталога данных Anvil
- Открытая система плагинов — добавление новых игр через интерфейс (Файл → Создать плагин игры)
- Редактор плагинов для изменения существующих плагинов игр
- Определения фреймворков на основе JSON
- Система профилей с отдельными активными модами для каждого профиля (лучше MO2!)
- Развёртывание через символические ссылки по умолчанию с дополнительным OverlayFS
- Интеграция с Nexus Mods API (SSO-Login, API Key, прямые загрузки, nxm://-ссылки)
- Вкладка информации Nexus — получение данных о моде одним кликом, просмотр в диалоге деталей
- Обнаружение конфликтов с визуальными индикаторами
- Категории модов с первичной/вторичной поддержкой
- Автоматическое обнаружение и установка фреймворков (CET, RED4ext, F4SE, SFSE, SKSE64 и др.)
- Framework Reverse-Sync — обнаруживает более новые версии фреймворков и сохраняет их
- Crash-Helper для Cyberpunk 2077 (☰ / Инструменты → Crash-Helper): сохраняет логи после каждой игры, показывает подозреваемого с уликами, сеансы, состояние и требования, звонит в колокольчик при новом вылете, а «Деление пополам» находит мод, который ничего не пишет в лог; раннее предупреждение показывает новые ошибки мода («трещина») ещё до вылета и предлагает, что сделать (отключить мод, включить требование, страница Nexus); с Advanced Crash Reporter он также проверяет, доходит ли каждый включённый мод до игры
- Отдельная проверка обновлений фреймворков: раз в день на Nexus, отображение в разделе фреймворков, а перед обновлением — окно с установленной и новой версией, версией игры и изменениями
- Сворачиваемые разделители с пользовательскими цветами
- Множественный выбор при перетаскивании: перемещение нескольких модов одновременно
- Панель фильтров с фишками свойств и категорий
- Резервное копирование и восстановление (один ZIP на инстанцию: порядок загрузки, включённые моды, список плагинов, группы и игровые настройки всех профилей, фреймворки вкл./выкл., категории, свойства, meta.ini и выбор FOMOD — без файлов модов). При восстановлении в игре перезаписываются INI-файлы того профиля, которому они сейчас принадлежат (обычно активного), — кроме случаев, когда игра запущена, «Локальные INI» выключены или не удалась очистка папки игры
- Проверка обновлений только при установке из исходного кода (git): Справка → Проверить обновления. Версии Flatpak, AUR и AppImage сами обновления не проверяют
- Просмотр сохранений (просмотр файлов, открытие в файловом менеджере)
- Подсветка конфликтов модов (клик по моду → победители зелёные, проигравшие красные)
- Диалог деталей мода с навигацией вперёд/назад и вкладкой изображений
- Обработчик NXM-ссылок (загрузка в один клик с Nexus Mods)
- Блокировка при запущенной игре — интерфейс блокируется пока игра запущена
- SKSE64 Proton Shim (позволяет SKSE64 работать под Linux/Proton для Skyrim SE)
- F4SE Proton Shim (позволяет F4SE работать под Linux/Proton — мировая премьера!)
- SFSE Proton Shim (позволяет SFSE работать под Linux/Proton)
- BG3 единый список модов с автоматическим развёртыванием в modsettings.lsx
- BG3 поддержка фреймворков (NativeModLoader, BG3WASD)
- Нативное развёртывание архивов Forge для Ghost Recon Breakpoint с проверенным резервным копированием и восстановлением
- Многоязычность (7 языков: EN, DE, ES, FR, IT, PT, RU)
- Панель логов для отладки

## Страницы

- [Способы развёртывания и OverlayFS](Deployment-Methods-‐-русский)
- [Установка](Installation-‐-русский)
