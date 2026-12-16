# lang-en — английский язык

> Прежняя панель splify2 скоро закроется. Проект переходит на [SteerUI](https://github.com/splify2/releases/tree/steerui-dist). Подробности перехода для текущих пользователей появятся в [README](https://github.com/splify2/splify2).

Плагин содержит английские словари Andromeda, базового вида LuCI и сообщений роутера.

[Чат в Telegram](https://t.me/ssplify) · [GitHub Issues](https://github.com/splify2/splify2/issues) · [Поддержать проект](https://pay.cloudtips.ru/p/fb925110)

## Быстрый старт

Плагин входит в пакет `splify2` 26.11. Проверьте его на вкладке **Плагины** или по SSH командой `steer plugin status lang-en`. Для проверки выполните `ubus call splify2 i18n_get '{"lang":"en"}'`.

## Поддержка

[Чат в Telegram](https://t.me/ssplify) · [Сообщить об ошибке](https://github.com/splify2/splify2/issues) · [Поддержать проект](https://pay.cloudtips.ru/p/fb925110)

Укажите версию `lang-en`, версию панели и шаги до ошибки. Для ошибки перевода укажите язык и текст сообщения.

## Словари

| Файл | Содержимое |
|---|---|
| [i18n/core/en.json](i18n/core/en.json) | Строки базового вида, ключом служит английский текст. Подстановки имеют вид `{имя}` |
| [i18n/host/en.json](i18n/host/en.json) | Ключи Andromeda вида `ns.key` с подстановками `{0}`, `{1}` |
| [i18n/backend/en.json](i18n/backend/en.json) | Сообщения rpcd и служб хоста по кодам из `fail_code`, `s2_fail_code` и `s2_t` |
| [i18n/ru.json](i18n/ru.json), [i18n/en.json](i18n/en.json) | Название и описание плагина |

В базовом виде ключи уже содержат английский текст. Словарь сообщений повторяет английские строки из кода и служит образцом для перевода. Andromeda может использовать встроенные английские строки.

Схемы настроек других плагинов используют собственные словари. Для сообщений Desktop API с кодами `gateway.*` см. [словарь шлюза](https://github.com/splify2/splify2-extended-plugins/tree/main/plugins/desktop-api/i18n/backend). Строки системного журнала не переводятся.

## Проверка перевода

Сохраняйте ключи и набор подстановок исходной строки. Сверяйте словари с [lang-ru](../lang-ru/README.md). Строки интерфейса дополнительно проверяет [тест Andromeda](https://github.com/splify2/andromeda/blob/main/tests/frame-sync.sh).

## Для разработчиков

[Манифест](plugin.json) · [API rpcd](../../docs/rpcd-api.md) · [SDK](https://github.com/splify2/plugin-sdk/blob/main/docs/splify2-api.md)

Запускайте тесты из корня репозитория.

```sh
sh tests/langmatch.sh
sh tests/i18nmatch.sh
```

## Лицензия

В [манифесте](plugin.json) указана MIT.
