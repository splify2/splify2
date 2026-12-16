# node-check — проверка узлов подписки

> Прежняя панель splify2 скоро закроется. Проект переходит на [SteerUI](https://github.com/splify2/releases/tree/steerui-dist). Подробности перехода для текущих пользователей появятся в [README](https://github.com/splify2/splify2).

Плагин измеряет отклик узлов с роутера, определяет лучший из ответивших узлов и проверяет внешний IP и страну выхода.

[Чат в Telegram](https://t.me/ssplify) · [GitHub Issues](https://github.com/splify2/splify2/issues) · [Поддержать проект](https://pay.cloudtips.ru/p/fb925110)

## Быстрый старт

Плагин входит в пакет `splify2` 26.11. Проверьте его на вкладке **Плагины** или по SSH командой `steer plugin status node-check`. Сначала обновите подписку в разделе **VPN**, чтобы на роутере появился файл узлов.

## Поддержка

[Чат в Telegram](https://t.me/ssplify) · [Сообщить об ошибке](https://github.com/splify2/splify2/issues) · [Поддержать проект](https://pay.cloudtips.ru/p/fb925110)

Укажите версию `node-check`, версию панели и шаги до ошибки. Скройте ключи и ссылки подписок. Не прикладывайте архив настроек.

## Проверка подписки

Вместо `office` подставьте имя своей подписки. [Проверка](bin/check-job) идёт в фоне, одновременно допускается одна проверка каждой подписки.

```sh
ubus call splify2 nodes_check '{"sub":"office"}'
ubus call splify2 nodes_result '{"sub":"office"}'
ubus call splify2 nodes_best '{"sub":"office"}'
```

- `nodes_result` возвращает состояние `running`, `done`, `stopped` или `none`, счётчики `total`, `done`, `ok_count` и результат `best`. Первую причину отказа смотрите в `why`.
- `nodes_cancel` с тем же `sub` останавливает проверку. Для VLESS измеряется `ttfb_ms`, для Hysteria2 и прокси — `handshake_ms`.
- `outbound_geo` принимает имя выхода `output`, возвращает сохранённые данные и обновляет устаревшие в фоне. Для немедленного замера передайте `fresh: true`.

## Настройки

| Ключ | По умолчанию | Значение |
|---|---|---|
| `parallel` | 3 | От 1 до 8 одновременных проверок |
| `interval` | 0 | Интервал в минутах до 10080. Ноль отключает расписание |
| `geo_ttl_s` | 900 | Срок действия результата в секундах от 60 до 86400 |
| `geo_retry_s` | 60 | Пауза между попытками в секундах от 10 до 3600 |

[Задача](bin/check-nodes) запускается каждые десять минут при включённом автозапуске ядра. Подписки проверяются по очереди. Результаты хранятся в памяти до перезагрузки.

## Для разработчиков

[Манифест](plugin.json) · [Схема настроек](settings.schema.json) · [API rpcd](../../docs/rpcd-api.md) · [SDK](https://github.com/splify2/plugin-sdk/blob/main/docs/splify2-api.md)

Запускайте тесты из корня репозитория.

```sh
sh tests/nodecheckmatch.sh
sh tests/hostmatch.sh
sh tests/pluginhygiene.sh
```

## Лицензия

Лицензия плагина в манифесте не указана.
