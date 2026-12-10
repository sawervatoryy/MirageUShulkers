---
description: Система промокодов с наградами, лимитами и защитой от перебора.
keywords:
  - промокоды
  - Paper 1.21.4
  - награды
  - MirageCodes
---

# MirageCodes

## MirageCodes

MirageCodes добавляет промокоды для Paper. Игрок активирует код командой `/code` и получает предметы, команды, сообщения, титры, звуки или серверные объявления.

Плагин поддерживает сроки, лимиты, отдельные права, шанс и задержку наград, одноразовые коды, журнал активаций и Discord webhook. Требуются **Paper 1.21.4+** и **Java 21**. В `plugin.yml` зависимости не указаны.

### Установка

1. Поместите `MirageCodes-*.jar` в папку `plugins` сервера Paper 1.21.4+.
2. Перезапустите сервер. Не используйте `/reload`.
3. Настройте `config.yml` и `codes.yml`, затем выполните `/mcodes reload`.

### Команды и права

| Команда                                                   | Описание                                                        | Право (Permission)            |
| --------------------------------------------------------- | --------------------------------------------------------------- | ----------------------------- |
| `/code <промокод>`                                        | Активирует промокод. Алиасы: `/promocode`, `/код`, `/промокод`. | `miragecodes.use`             |
| `/mcodes help`                                            | Показывает справку администратора.                              | `miragecodes.admin`           |
| `/mcodes create\|delete\|list\|info\|toggle <код>`        | Создаёт, удаляет, выводит или включает промокоды.               | `miragecodes.admin`           |
| `/mcodes setuses\|setperplayer <код> <значение>`          | Настраивает общий и персональный лимит.                         | `miragecodes.admin`           |
| `/mcodes setexpire\|setstart <код> <дата>`                | Настраивает срок действия кода.                                 | `miragecodes.admin`           |
| `/mcodes setperm\|setcase\|setmessage <код> <значение>`   | Настраивает право, регистр и сообщение кода.                    | `miragecodes.admin`           |
| `/mcodes addcmd\|additem\|addmsg\|addbroadcast <код> ...` | Добавляет награду.                                              | `miragecodes.admin`           |
| `/mcodes rmreward <код> <номер>`                          | Удаляет награду.                                                | `miragecodes.admin`           |
| `/mcodes reset <код> [игрок]`                             | Сбрасывает использования.                                       | `miragecodes.admin`           |
| `/mcodes generate <шаблон> <кол-во> [длина] [префикс]`    | Создаёт одноразовые коды.                                       | `miragecodes.admin`           |
| `/mcodes reload`                                          | Перезагружает конфигурацию и коды.                              | `miragecodes.admin`           |
| —                                                         | Обходит задержку между попытками.                               | `miragecodes.bypass.cooldown` |
| —                                                         | Обходит блокировку после неверных кодов.                        | `miragecodes.bypass.lockout`  |

Каждый код может требовать отдельное право через поле `permission`, например `miragecodes.vip`.

### Настройка конфигурации

#### `config.yml`

* `case-sensitive-default` определяет учёт регистра у новых кодов.
* `cooldown-seconds`, `max-failed-attempts` и `lockout-seconds` защищают от перебора кодов. Значение `0` отключает соответствующее ограничение.
* `inventory-full` выбирает поведение при заполненном инвентаре: `drop` выбрасывает остаток, а `deny` не активирует код и не списывает использование.
* `timezone` задаёт часовой пояс сроков действия. `date-format` определяет формат дат в сообщениях.
* `autosave-seconds` задаёт интервал сохранения счётчиков. `console-log` и `log-redeems` включают журнал активаций.
* `sounds` настраивает звук успешной и неудачной попытки.
* `discord-webhook` отправляет уведомление об активации в Discord. Не публикуйте URL вебхука.
* `messages` содержит все тексты плагина. Пустая строка отключает сообщение.

#### `codes.yml`

В `codes` каждый ключ является ID промокода. Для него доступны:

* `enabled`, `case-sensitive`, `max-uses` и `max-uses-per-player` управляют состоянием, регистром и лимитами. `-1` снимает лимит.
* `start` и `expires` определяют начало и окончание действия. Даты указывайте в кавычках в формате `yyyy-MM-dd HH:mm:ss`.
* `permission` задаёт право для активации. `message` заменяет стандартное сообщение об успехе.
* `rewards` содержит награды в порядке выдачи. Для каждой доступны `chance` в процентах и `delay` в тиках.

Поддерживаемые типы наград:

* `command` — команда от консоли или игрока. Поле `as`: `console` или `player`.
* `item` — простой предмет через `material`, `amount`, `name`, `lore`, `enchantments` и `unbreakable`; либо сохранённый предмет в `item-data`.
* `message`, `broadcast`, `title` и `sound` — сообщение игроку, объявление, титр и звук.

В наградах работают `%player%`, `%uuid%`, `%code%`, `%uses%`, `%max%` и `%player_uses%`. PlaceholderAPI не поддерживается.

### Ссылки

* GitHub-репозиторий не указан в предоставленных файлах.
* Discord MirageStudio указан как пользователь: `sawervatoryy`.
