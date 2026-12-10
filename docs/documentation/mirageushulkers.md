---
description: Шалкеры сокровищ с пятью уровнями отмычек и событием ×2.
keywords:
  - шалкеры
  - MirageDungeons
  - Paper 1.21.4
  - сокровища
---

# MirageUShulkers

## MirageUShulkers

MirageUShulkers превращает шалкеры в Шалкеры сокровищ. Для открытия нужна отмычка уровня 1–5 из MirageDungeons. Уровень определяет лут, число наград и шанс Красного шалкера, который удваивает добычу.

Требуются **Paper 1.21.4** и **Java 21**. MirageDungeons указан как мягкая зависимость и рекомендуется для отмычек.

### Установка

1. Поместите JAR MirageUShulkers в папку `plugins` и перезапустите сервер.
2. Для каждого уровня привяжите отмычку из MirageDungeons командой `/mushulker bindkey <1-5>`.
3. Заполните лут через `/mushulker editloot <1-5>`, затем привяжите шалкер командой `/mushulker set`.

### Команды и права

| Команда                     | Описание                                              | Право (Permission)      |
| --------------------------- | ----------------------------------------------------- | ----------------------- |
| `/mushulker set`            | Привязывает шалкер, на который смотрит администратор. | `mirageushulkers.admin` |
| `/mushulker remove`         | Отвязывает шалкер и завершает активную сессию.        | `mirageushulkers.admin` |
| `/mushulker bindkey <1-5>`  | Привязывает отмычку из основной руки к уровню.        | `mirageushulkers.admin` |
| `/mushulker editloot <1-5>` | Открывает редактор лута уровня.                       | `mirageushulkers.admin` |
| `/mushulker list`           | Показывает привязанные шалкеры.                       | `mirageushulkers.admin` |
| `/mushulker reload`         | Перезагружает `config.yml` и `loot.yml`.              | `mirageushulkers.admin` |
| —                           | Открывает и просматривает Шалкеры сокровищ.           | `mirageushulkers.use`   |

Алиасы: `/mushulkers`, `/ushulker`.

### Настройка конфигурации

#### `config.yml`

* `shulkers` хранит координаты привязанных шалкеров. Список заполняется командами.
* `settings` задаёт длительность сессии, размер инвентаря, завершение при закрытии и обработку оставшегося лута: `DROP` или `CLEAR`.
* `normal-material` и `red-material` определяют обычный и Красный шалкер.
* `lockpicks` содержит отмычки уровней, шанс Красного шалкера, количество наград и сохранённый предмет. `match-mode` поддерживает `LOOSE`, `KEYS` и `STRICT`.
* `red-shulker` задаёт множитель лута и исключения для брони, оружия, инструментов и материалов.
* `gui` настраивает заголовки обычного и Красного шалкера.
* `effects` содержит звуки и частицы открытия. `messages` задаёт текстовые уведомления.

#### `loot.yml`

Лут хранится отдельно для каждого уровня. У записи настраиваются `chance`, `min-amount`, `max-amount`, `material` и сохранённый `item`. Поле `item` имеет приоритет и сохраняет все Data Components предмета.

### Ссылки

* [GitHub sawervatoryy](https://github.com/sawervatoryy)
* Discord MirageStudio не указан в предоставленных файлах.
