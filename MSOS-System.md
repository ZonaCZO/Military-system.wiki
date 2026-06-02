# MSOS System

MSOS (Military Support Operating System) - набор программ для ComputerCraft/CC:Tweaked, предназначенный для военной/тактической координации внутри Minecraft-сервера. Система строится вокруг центрального сервера, который хранит пользователей, проверяет роли, принимает сообщения и рассылает данные клиентам.

## Требования

- ComputerCraft или CC:Tweaked.
- Компьютер или Advanced Computer для сервера.
- Wireless Modem на сервере и клиентах.
- HTTP API должен быть включен, чтобы `wget` мог скачать файлы.
- Для PDA/карманных компьютеров нужен Pocket Computer.
- Для звуковых уведомлений можно подключить Speaker.
- Для ракетных узлов нужен совместимый периферийный контроллер, который определяется как `siloController`.

## Быстрая установка

Открой терминал ComputerCraft и выполни:

```lua
wget run https://raw.githubusercontent.com/ZonaCZO/Military-system/main/install/install.lua
```

Установщик покажет меню:

```text
1 - Command PC (HQ / MSOS)
2 - Central Server (Core)
```

После установки создается `startup.lua`, который автоматически запускает нужную часть системы после перезагрузки.

## Схема системы

```text
Central Server
  |
  | rednet protocol: Network ID
  | optional RC4 key: Encryption Key
  |
  +-- General Terminal
  +-- Commander Tablet
  +-- PDA / Soldier OS
  +-- Front Browser
  +-- Plan Browser
  +-- Radar
  +-- Rocket Command Center
  +-- Tactical Nodes
```

## Центральный сервер

Сервер устанавливается пунктом `2 - Central Server (Core)`.

Основной файл после установки:

```text
server.lua
```

Модули сервера:

```text
server/modules/auth.lua
server/modules/storage.lua
server/modules/fronts.lua
server/modules/map.lua
server/modules/archive.lua
```

При первом запуске сервер спрашивает:

- **Network ID** - имя rednet-протокола. Оно должно совпадать на всех клиентах.
- **Encryption Key** - ключ RC4. Если оставить пустым или поставить `none`, шифрование фактически отключается.

Сервер регистрируется в rednet как:

```text
central_core
```

Клиенты ищут сервер через:

```lua
rednet.lookup(PROTOCOL, "central_core")
```

## Админ-консоль сервера

На сервере есть локальная админ-консоль:

| Команда | Аргументы | Назначение |
| --- | --- | --- |
| `mksq` | `<name>` | Создать отряд, например `ALPHA`. |
| `rmsq` | `<name>` | Удалить отряд. |
| `add` | нет | Запустить мастер создания пользователя. |
| `del` | `<ID>` | Удалить пользователя. |
| `list` | нет | Показать список пользователей. |

При создании пользователя указываются:

- ID.
- Пароль.
- Отряд.
- Звание.
- Имя.
- Нация.
- Роль.

## Роли

| Роль | Уровень | Возможности |
| --- | ---: | --- |
| `soldier` | 1 | Базовый доступ, доклады в свой отряд через PDA. |
| `commander` | 2 | Командирский чат, команды отряду, маркеры карты, планы. |
| `general` | 3 | Доступ верхнего командования, CMD-канал, архивы и глобальные команды. |

Проверка ролей выполняется модулем:

```text
server/modules/auth.lua
```

## Данные сервера

Сервер хранит данные в папке `data`:

```text
data/users/
data/squads.lua
data/archive/plans/
data/archive/logs/
data/map/fronts/
data/map/sectors/
```

Файлы сохраняются как Lua-таблицы через `textutils.serialize`.

## MSOS Launcher

Клиентская система устанавливается пунктом `1 - Command PC (HQ / MSOS)`.

Главный файл:

```text
system.lua
```

После установки создаются папки:

```text
pr/
sys/
sys/icon/
startup/
```

`system.lua` сканирует программы в `pr/` и показывает их в графическом лаунчере. Иконки берутся из:

```text
sys/icon/
```

Основные вкладки:

- **HOME** - список установленных программ.
- **STORE** - загрузка дополнительных программ.

## Командные программы

| Файл после установки | Исходник | Назначение |
| --- | --- | --- |
| `pr/general.lua` | `server/general.lua` | Терминал генерала / верхнего командования. |
| `pr/commander.lua` | `server/leader.lua` | Планшет командира отряда. |
| `pr/front_browser.lua` | `system/front_browser.lua` | Просмотр фронтов. |
| `pr/plan_browser.lua` | `system/plan_browser.lua` | Работа с планами операций. |
| `pr/radar.lua` | `system/radar.lua` | Карта/радар по фронту. |
| `pr/rocket.lua` | `ballistix/nuke_center.lua` | Центр управления ракетными узлами. |
| `pr/burn.lua` | `data/burn.lua` | Запись данных на носители. |
| `pr/deaddrop.lua` | `data/deaddrop.lua` | Обмен зашифрованными сообщениями через физические носители. |
| `pr/pda.lua` | `install/pda_patcher.lua` | Установка PDA-системы для солдат. |

## General Terminal

`general.lua` предназначен для пользователя с ролью `general`.

Основные вкладки:

- **WAR ROOM** - командный чат.
- **LIVE FEED** - общий поток сообщений.
- **INTEL** - запрос логов из архива.
- **CONTROL** - панель управления.

Через INTEL можно запросить канал, например:

```text
CMD
SQD_ALPHA
```

## Commander Tablet

`commander.lua` предназначен для роли `commander` и выше.

Основные вкладки:

- **SQUAD** - чат своего отряда.
- **CMD CHAT** - связь с командованием.
- **PROFILE** - данные пользователя.

Командир может:

- Отправлять сообщения своему отряду.
- Писать в командный канал.
- Обновлять objective.
- Добавлять маркеры на фронт.

## PDA / Soldier OS

PDA устанавливается через:

```text
pr/pda.lua
```

`pda_patcher.lua` скачивает:

```text
tracker.lua
Soldier.lua
PDAOS.lua
```

Если рядом есть Disk Drive, утилита может записывать PDA-файлы на диск/карманный компьютер. Если Disk Drive не найден, установка выполняется на текущее устройство.

PDA startup запускает:

```lua
shell.run("bg tracker.lua")
shell.run("PDAOS.lua")
```

## Карта, фронты и планы

Фронты хранятся в:

```text
data/map/fronts/
```

Планы операций хранятся в:

```text
data/archive/plans/
```

Логи чатов хранятся в:

```text
data/archive/logs/
```

Основные сетевые запросы:

| Тип пакета | Назначение |
| --- | --- |
| `FRONT_LIST` | Получить список фронтов. |
| `FRONT_GET` | Получить один фронт. |
| `PLAN_LIST` | Получить список планов. |
| `PLAN_GET` | Получить план. |
| `PLAN_SAVE` | Сохранить план. |
| `MAP_FRONT_GET` | Получить снимок карты фронта. |
| `MAP_ADD_MARKER` | Добавить маркер на фронт. |

## Радар и ракетные узлы

В ветке `main` есть ракетно-радарная подсистема:

```text
ballistix/nuke_center.lua
ballistix/node.lua
system/radar.lua
```

`nuke_center.lua` показывает активные узлы и может отправлять команду запуска.

`node.lua` запускается на отдельном компьютере-узле. При первом запуске выбирается тип:

1. `SILO`
2. `ABM`
3. `RADAR`

Узел отправляет серверу `NODE_SYNC`. Радарный узел при redstone-сигнале отправляет `RADAR_ALERT`.

Важные пакеты:

| Тип пакета | Назначение |
| --- | --- |
| `NODE_SYNC` | Синхронизация состояния узла. |
| `GET_NODES` | Запрос списка активных узлов. |
| `RADAR_ALERT` | Тревога от радарного узла. |
| `SILO_FIRE_CMD` | Команда запуска на конкретный узел. |

## Сетевые настройки

Клиенты и сервер используют файл:

```text
.net_config.txt
```

Обычно первая строка - `Network ID`, вторая строка - `Encryption Key`.

Если клиент не видит сервер:

1. Проверь, что сервер включен и запущен.
2. Проверь, что Wireless Modem есть и открыт.
3. Проверь одинаковый Network ID.
4. Проверь одинаковый Encryption Key.
5. Убедись, что сервер находится в загруженном чанке.

## Безопасность

Система использует RC4-подобное потоковое шифрование в Lua. Это достаточно для игровой сетевой маскировки сообщений, но не является современной криптографической защитой.

Пароли пользователей хранятся на сервере в файлах профилей. Поэтому серверный компьютер нужно держать в защищенном месте.

## Частые проблемы

### Client says "Server Offline" или "Server Unreachable"

Проверь сервер, Wireless Modem, Network ID и Encryption Key.

### Login fails with "insufficient role"

Пользователь пытается открыть программу, для которой у него недостаточно прав. Например, роль `soldier` не может войти как `COMMANDER`.

### Icons are colored squares

Не скачались `.nfp`-иконки в:

```text
sys/icon/
```

Перезапусти установщик или скачай иконки вручную.

### PDA не запускает трекер

Проверь, что рядом с `PDAOS.lua` есть:

```text
tracker.lua
startup.lua
```

В `startup.lua` должна быть строка:

```lua
shell.run("bg tracker.lua")
```

### Rocket Command Center не видит узлы

Проверь, что на отдельном компьютере запущен `ballistix/node.lua`, Network ID и Encryption Key совпадают, а узел отправляет `NODE_SYNC`.

## Рекомендуемый порядок запуска

1. Установить и запустить Central Server.
2. В админ-консоли создать отряды через `mksq`.
3. Создать пользователей через `add`.
4. Установить Command PC / MSOS.
5. Войти через `general.lua` или `commander.lua`.
6. Установить PDA для солдат через `pda.lua`.
7. При необходимости запустить радарные или ракетные узлы.
