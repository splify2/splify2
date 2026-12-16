# group-check — проверка групп выходов

> Прежняя панель splify2 скоро закроется. Проект переходит на [SteerUI](https://github.com/splify2/releases/tree/steerui-dist). Подробности перехода для текущих пользователей появятся в [README](https://github.com/splify2/splify2).

Плагин проверяет доступность выходов и хранит историю отказов и переключений. Выход для трафика выбирает Steer.

[Чат в Telegram](https://t.me/ssplify) · [GitHub Issues](https://github.com/splify2/splify2/issues) · [Поддержать проект](https://pay.cloudtips.ru/p/fb925110)

## Быстрый старт

Плагин входит в пакет `splify2` 26.11. Проверьте его на вкладке **Плагины** или по SSH командой `steer plugin status group-check`. Для просмотра результатов всех групп выполните `ubus call splify2 group_status '{}'`.

## Поддержка

[Чат в Telegram](https://t.me/ssplify) · [Сообщить об ошибке](https://github.com/splify2/splify2/issues) · [Поддержать проект](https://pay.cloudtips.ru/p/fb925110)

Укажите версию `group-check`, версию панели и шаги до ошибки. Скройте ключи и ссылки подписок. Не прикладывайте архив настроек.

## Как читать результаты

Плагин вызывает `outbound_probe` для каждого выхода. Ответивший выход получает состояние `alive`. После отказа состояние меняется на `unstable`, после нескольких отказов подряд — на `dead`. Если проверить выход невозможно, например для вложенной группы, состояние будет `unknown`.

[Методы](bin/groupcheck) принимают JSON. Команды ниже запускают проверку группы `vpn` и показывают последние десять записей.

```sh
ubus call splify2 group_check '{"group":"vpn"}'
ubus call splify2 group_history '{"group":"vpn","limit":10}'
```

Метод `group_status` возвращает для недоступных выходов подсказки с кодом `member_dead`. В историю попадают смены состояния и события `switched` и `failed`. История хранится в памяти до перезагрузки.

## Настройки

| Ключ | По умолчанию | Значение |
|---|---|---|
| `enabled` | `true` | Разрешить проверки по расписанию |
| `interval` | 5 | Интервал в минутах от 5 до 1440 |
| `dead_after` | 3 | Порог от 1 до 20 отказов подряд |
| `history` | 200 | От 10 до 5000 записей на группу |

[Задача](bin/check-groups) запускается раз в пять минут при включённом автозапуске ядра. Она проверяет только группы, для которых прошёл заданный интервал.

## Для разработчиков

[Манифест](plugin.json) · [Схема настроек](settings.schema.json) · [API rpcd](../../docs/rpcd-api.md) · [SDK](https://github.com/splify2/plugin-sdk/blob/main/docs/splify2-api.md)

Запускайте тесты из корня репозитория.

```sh
sh tests/groupcheckmatch.sh
sh tests/pluginhygiene.sh
```

## Лицензия

Лицензия плагина в манифесте не указана.
