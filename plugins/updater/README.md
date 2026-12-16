# updater — обновление ядра и прежней панели

> Прежняя панель splify2 скоро закроется. Проект переходит на [SteerUI](https://github.com/splify2/releases/tree/steerui-dist). Подробности перехода для текущих пользователей появятся в [README](https://github.com/splify2/splify2).

Плагин получает версии из [каталога релизов](https://github.com/splify2/releases/blob/main/version.json) и устанавливает выбранные пакеты `steer-core` и `splify2`.

[Чат в Telegram](https://t.me/ssplify) · [GitHub Issues](https://github.com/splify2/splify2/issues) · [Поддержать проект](https://pay.cloudtips.ru/p/fb925110)

## Быстрый старт

Плагин входит в пакет `splify2` 26.11. Проверьте его на вкладке **Плагины** или по SSH командой `steer plugin status updater`. Сделайте [резервную копию](../backup/README.md). В разделе **Настройки → Интерфейс** выберите версию. После обновления панели перезагрузите страницу.

## Поддержка

[Чат в Telegram](https://t.me/ssplify) · [Сообщить об ошибке](https://github.com/splify2/splify2/issues) · [Поддержать проект](https://pay.cloudtips.ru/p/fb925110)

Укажите версию `updater`, версию панели и шаги до ошибки. Скройте ключи и ссылки подписок. Не прикладывайте архив настроек.

## Проверка версий

```sh
ubus call splify2 steer_versions '{}'
ubus call splify2 splify2_versions '{}'
ubus call splify2 update_status '{}'
```

Включите `check` для проверки каждые шесть часов. По умолчанию она выключена. Метод `update_check` запускает проверку вручную. Канал `stable` учитывает стабильные выпуски, `prerelease` учитывает также более новую предварительную версию. Проверка не устанавливает пакеты.

## Установка

- `steer_install` принимает `version` и необязательный список `modules`. Минимальная версия ядра для панели 26.11 — 2.1.0. Если ядро занято коннектором, установка прерывается.
- Хост выбирает файл по архитектуре и менеджеру пакетов. После установки он проверяет плагины протоколов и запускает службу при наличии конфигурации. Поле `ensure_error` сообщает об ошибке установки плагинов после обновления ядра.
- `splify2_install` устанавливает пакет панели и запрашивает перезапуск rpcd. Для старых версий встречается имя пакета `luci-app-splify2`.

Если подходящего ядра ещё нет и `updater` недоступен, каркас обслуживает `steer_versions` и запускает фоновое обновление через `steer_install`. Состояние смотрите в поле `core_update` ответа `engine`.

Настройки хранятся в `/etc/steer/plugins/conf/updater/settings.json`. Сообщения о новых версиях можно найти командой `logread -e splify2-updater`.

## Для разработчиков

[Манифест](plugin.json) · [Схема настроек](settings.schema.json) · [API rpcd](../../docs/rpcd-api.md) · [SDK](https://github.com/splify2/plugin-sdk/blob/main/docs/splify2-api.md)

Запускайте тесты из корня репозитория.

```sh
sh tests/updatermatch.sh
sh tests/rpcdmatch.sh
sh tests/hostmatch.sh
sh tests/pluginhygiene.sh
```

## Лицензия

Лицензия плагина в манифесте не указана.
