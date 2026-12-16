# lists-catalog — каталог и свои списки

> Прежняя панель splify2 скоро закроется. Проект переходит на [SteerUI](https://github.com/splify2/releases/tree/steerui-dist). Подробности перехода для текущих пользователей появятся в [README](https://github.com/splify2/splify2).

Плагин загружает списки доменов и подсетей для правил Steer.

[Чат в Telegram](https://t.me/ssplify) · [GitHub Issues](https://github.com/splify2/splify2/issues) · [Поддержать проект](https://pay.cloudtips.ru/p/fb925110)

## Быстрый старт

Плагин входит в пакет `splify2` 26.11. Проверьте его на вкладке **Плагины** или по SSH командой `steer plugin status lists-catalog`. В разделе **Настройки → Общее → Источник списков** проверьте адрес [каталога](https://github.com/splify2/splify2-lists/releases/latest/download/lists.json). Откройте **Настройки → Каталог** и выберите сервис.

## Поддержка

[Чат в Telegram](https://t.me/ssplify) · [Сообщить об ошибке](https://github.com/splify2/splify2/issues) · [Поддержать проект](https://pay.cloudtips.ru/p/fb925110)

Укажите версию `lists-catalog`, версию панели и шаги до ошибки. Скройте ключи и ссылки подписок. Не прикладывайте архив настроек.

## Свои списки

Откройте **Настройки → Дополнительно**. Добавьте текст, ссылку или файл, в том числе набор sing-box `.srs`. Максимальный размер списка — 1 МБ. Свои списки хранятся в `/etc/steer/lists/custom/` и входят в архив настроек.

## Обновление

[Задача](bin/update-lists) запускается при наличии конфигурации в случайную минуту между 05:00 и 05:59 по часам роутера. Она обновляет используемые списки и проверяет остаток трафика подписок через `sub_quota`. Если ядро отклонит изменения, задача попробует вернуть прежние копии. При выключенном автозапуске ядра обновляются только файлы.

| Ключ | Назначение |
|---|---|
| `manifest_url` | Адрес `lists.json`. Пустое значение возвращает [каталог по умолчанию](https://github.com/splify2/splify2-lists) |
| `list_shrink_factor` | Для списков от 100 записей по умолчанию отклоняется сокращение более чем в 4 раза. Ноль отключает порог. Пустая загрузка никогда не заменяет список |
| `allow_domains_tag` | Тег [allow-domains](https://github.com/itdoginfo/allow-domains). При пустом поле используется версия из [кода плагина](lib/allow-domains.sh) |

Кэш `manifest.json` и настройки находятся в `/etc/steer/plugins/conf/lists-catalog/`. Проверьте журнал командой `logread -e lists-catalog`.

## Методы rpcd

| Задача | Методы |
|---|---|
| Каталог и файлы | `lists`, `allow_domains`, `local_lists`, `list_fetch`, `list_remove`, `list_peek` |
| Свои списки | `list_put`, `list_srs_put`, `list_custom`, `list_get` |
| Обновление и источник | `lists_update`, `lists_source`, `lists_source_set` |
| Общий режим загрузки через туннель | `fetch_mode`, `fetch_mode_set` |

Хуки `pre_spec_set` и `pre_apply` запрашивают отсутствующие файлы до сохранения и применения. [Обработчики методов](lib/methods.sh) используют службы хоста.

## Для разработчиков

[Манифест](plugin.json) · [Схема настроек](settings.schema.json) · [API rpcd](../../docs/rpcd-api.md) · [SDK](https://github.com/splify2/plugin-sdk/blob/main/docs/splify2-api.md)

Запускайте тесты из корня репозитория.

```sh
sh tests/listsmatch.sh
sh tests/srsmatch.sh
sh tests/pluginhygiene.sh
```

## Лицензия

Лицензия плагина в манифесте не указана.
