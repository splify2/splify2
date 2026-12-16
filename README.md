# Прежняя панель LuCI для OpenWrt

> Прежняя панель splify2 скоро закроется. Проект переходит на [SteerUI](https://github.com/splify2/releases/tree/steerui-dist). Подробности перехода для текущих пользователей появятся здесь.

Пакет `splify2` добавляет в LuCI страницу для настройки правил, выходов и DNS. Правила применяет [Steer](https://github.com/splify2/steer).

[Чат в Telegram](https://t.me/ssplify) · [GitHub Issues](https://github.com/splify2/splify2/issues) · [CloudTips](https://pay.cloudtips.ru/p/fb925110) · [Криптовалюта](#поддержать-проект)

## Если панель уже установлена

Откройте **Сервисы → splify2** в LuCI. Перед обновлением сохраните настройки через **Настройки → Дополнительно → Архив настроек → Скачать архив**. Если Andromeda не открывается, добавьте `?basic=1` к адресу страницы.

[Установка и обновление прежней панели](docs/guide.md#установка-и-обновление) · [Релизы](https://github.com/splify2/splify2/releases)

## Поддержка

Задайте вопрос в [Telegram](https://t.me/ssplify). В [GitHub Issues](https://github.com/splify2/splify2/issues) укажите версию пакета, вывод `steer --version` и шаги до ошибки. Скройте ключи и ссылки подписок. Не прикладывайте архив настроек.

## Поддержать проект

[Поддержать через CloudTips](https://pay.cloudtips.ru/p/fb925110)

<details>
<summary>Донаты в криптовалюте</summary>

**Bitcoin (BTC)**

`bc1q0d2j8zgrfnr33j83y9hza3mk0py8xtpzg5wxxv`

<img src="docs/img/donate-btc.png" width="160" alt="QR для Bitcoin">

**TON и USDT в сети TON**

`UQA_zsyjS1uVC4r0aGfCiY6skZvMsqeeUb7K425eq42KYVai`

<img src="docs/img/donate-ton.png" width="160" alt="QR для TON и USDT в сети TON">

В кошельке выберите Toncoin (TON) или USDT. Отправляйте USDT только в сети TON. Сети Ethereum и Tron для этого адреса не подходят.

**ETH только в сети Ethereum**

`0xD6dc71Eba770A4527a94FBa9D369cf6f2B2CFB15`

<img src="docs/img/donate-eth.png" width="160" alt="QR для ETH в сети Ethereum">

</details>

## Первое правило в Andromeda

1. В разделе **VPN** добавьте подписку или туннель.
2. В **Правилах** выберите сервис, устройства и выход. Поставьте исключения выше общих правил. Steer использует первое совпадение.
3. Дождитесь применения. На главной в поле **Куда пойдёт запрос** введите домен и проверьте выход.

![Главная страница Andromeda](docs/img/framed/home-light.webp)

## Документация

- [Руководство](docs/guide.md) и [удаление панели](docs/guide.md#полное-удаление)
- [Andromeda](https://github.com/splify2/andromeda), [плагины](plugins) и [списки сервисов](https://github.com/splify2/splify2-lists)
- [API rpcd](docs/rpcd-api.md) и [история версий](CHANGELOG.md)

## Лицензия

Общая лицензия в репозитории не указана. Для [lang-ru](plugins/lang-ru/plugin.json) и [lang-en](plugins/lang-en/plugin.json) указана MIT.
