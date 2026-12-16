# autoapply — применение настроек на роутере

> Прежняя панель splify2 скоро закроется. Проект переходит на [SteerUI](https://github.com/splify2/releases/tree/steerui-dist). Подробности перехода для текущих пользователей появятся в [README](https://github.com/splify2/splify2).

Роутер применяет сохранённые изменения после паузы, даже если вы уже закрыли Andromeda.

[Чат в Telegram](https://t.me/ssplify) · [GitHub Issues](https://github.com/splify2/splify2/issues) · [Поддержать проект](https://pay.cloudtips.ru/p/fb925110)

## Быстрый старт

Плагин входит в пакет `splify2` 26.11. Проверьте его на вкладке **Плагины** или по SSH командой `steer plugin status autoapply`. В карточке плагина задайте паузу после последней правки.

## Поддержка

[Чат в Telegram](https://t.me/ssplify) · [Сообщить об ошибке](https://github.com/splify2/splify2/issues) · [Поддержать проект](https://pay.cloudtips.ru/p/fb925110)

Укажите версию `autoapply`, версию панели и шаги до ошибки. Скройте ключи и ссылки подписок. Не прикладывайте архив настроек.

## Настройки

| Ключ | По умолчанию | Действие |
|---|---|---|
| `enabled` | `true` | Хук `post_spec_set` запускает [отложенное применение](bin/apply-later) |
| `pause_s` | 1 | Пауза от 1 до 3600 секунд. За это время правки объединяются |
| `sweep` | `true` | [Задача](bin/sweep) раз в пять минут проверяет неприменённые изменения при наличии конфигурации |

Если отключить автоматическое применение на роутере, изменения применяет открытая страница Andromeda. В базовом виде нажмите **Применить**.

## Состояние и управление

```sh
ubus call splify2 autoapply_status '{}'
```

Поле `state` принимает значения `pending` (пауза), `applying` (идёт применение), `idle` (применено), `unapplied` (остались изменения) и `rejected` (отказ ядра). После отказа исправьте конфигурацию. Автоматическая проверка пропускает уже отклонённую версию.

[Методы](bin/autoapply) `autoapply_kick` и `autoapply_now` запускают применение сразу. Первый возвращает ответ без ожидания и учитывает `enabled`. Второй ждёт результата и работает при `enabled: false`. Метод `autoapply_cancel` отменяет ожидающий запуск.

Настройки хранятся в `/etc/steer/plugins/conf/autoapply/settings.json`. Состояние в памяти сбрасывается при перезагрузке. Журнал доступен через `logread -e splify2-autoapply`.

## Для разработчиков

[Манифест](plugin.json) · [Схема настроек](settings.schema.json) · [API rpcd](../../docs/rpcd-api.md) · [SDK](https://github.com/splify2/plugin-sdk/blob/main/docs/splify2-api.md)

Запускайте тесты из корня репозитория.

```sh
sh tests/autoapplymatch.sh
sh tests/hostmatch.sh
sh tests/pluginhygiene.sh
```

## Лицензия

Лицензия плагина в манифесте не указана.
