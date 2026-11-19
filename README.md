# mywl

Автоматически обновляемый набор публичных конфигураций для проверки связи.
Сервер в России каждые ~30 минут проверяет конфигурации из открытых источников
и публикует те, что отвечают.

Репозиторий не содержит инструкций по настройке, не обещает доступ и не призывает
нарушать закон. Это не VPN-сервис и не гарантия работы у конкретного оператора.

## Ссылки

Добавлять в клиент как подписку.

| Ссылка | Название | Что внутри |
|---|---|---|
| https://raw.githubusercontent.com/maffloppe/mywl/main/sub/test/base64.txt | mywl — полная подписка | все узлы, прошедшие проверку |
| https://raw.githubusercontent.com/maffloppe/mywl/main/sub/bs/base64.txt | mywl — для мобильного интернета | узлы, у которых IP входит в публичные списки операторов |
| https://raw.githubusercontent.com/maffloppe/mywl/main/sub/auto-all/happ.json#mywl?profile-title=base64:bXl3bCDigJQg0LDQstGC0L4g0LLRgdC1INGB0LXRgNCy0LXRgNGL | mywl — авто все серверы | Happ: «Авто сервер 1..N» по надёжности и «Авто — страна» |
| https://raw.githubusercontent.com/maffloppe/mywl/main/sub/auto-bs/happ.json#mywl?profile-title=base64:bXl3bCDigJQg0LDQstGC0L4g0LTQu9GPINC80L7QsdC40LvRjNC90L7Qs9C+INC40L3RgtC10YDQvdC10YLQsA== | mywl — авто для мобильного интернета | Happ: «Авто сервер 1..N» и «Авто — страна» |
| https://raw.githubusercontent.com/maffloppe/mywl/main/sub/auto-all/all.yaml | mywl — авто все серверы | Clash/Mihomo: все узлы в одной группе `url-test` |
| https://raw.githubusercontent.com/maffloppe/mywl/main/sub/auto-bs/all.yaml | mywl — авто для мобильного интернета | Clash/Mihomo: узлы для мобильного интернета в одной группе `url-test` |
| https://raw.githubusercontent.com/maffloppe/mywl/main/sub/auto-all-tg/happ.json#mywl?profile-title=base64:bXl3bCDigJQg0LDQstGC0L4g0LLRgdC1INGB0LXRgNCy0LXRgNGLINC4INCi0LXQu9C10LPRgNCw0Lw= | mywl — авто все серверы и Телеграм | Happ: «Авто сервер 1..N» и «Авто — страна», только узлы с рабочим Telegram |
| https://raw.githubusercontent.com/maffloppe/mywl/main/sub/auto-bs-tg/happ.json#mywl?profile-title=base64:bXl3bCDigJQg0LDQstGC0L4g0LTQu9GPINC80L7QsdC40LvRjNC90L7Qs9C+INC40L3RgtC10YDQvdC10YLQsCDQuCDQotC10LvQtdCz0YDQsNC8 | mywl — авто для мобильного интернета и Телеграм | Happ: то же, только узлы с рабочим Telegram |
| https://raw.githubusercontent.com/maffloppe/mywl/main/sub/auto-all-tg/all.yaml | mywl — авто все серверы и Телеграм | Clash/Mihomo: узлы с рабочим Telegram в одной группе `url-test` |
| https://raw.githubusercontent.com/maffloppe/mywl/main/sub/auto-bs-tg/all.yaml | mywl — авто для мобильного интернета и Телеграм | Clash/Mihomo: узлы для мобильного интернета с рабочим Telegram в одной группе `url-test` |
| https://raw.githubusercontent.com/maffloppe/mywl/main/sub/mts/base64.txt | mywl — МТС | то же плюс наблюдения по МТС |
| https://raw.githubusercontent.com/maffloppe/mywl/main/sub/megafon/base64.txt | mywl — МегаФон | то же плюс наблюдения по МегаФону |
| https://raw.githubusercontent.com/maffloppe/mywl/main/sub/beeline/base64.txt | mywl — Билайн | то же плюс наблюдения по Билайну |
| https://raw.githubusercontent.com/maffloppe/mywl/main/sub/t2/base64.txt | mywl — T2 | то же плюс наблюдения по T2 |
| https://raw.githubusercontent.com/maffloppe/mywl/main/sub/motiv/base64.txt | mywl — Мотив | то же плюс наблюдения по Мотиву |

## Авто-подписки

Для Happ: `sub/auto-all/happ.json`, `sub/auto-bs/happ.json`, `sub/auto-all-tg/happ.json`
и `sub/auto-bs-tg/happ.json`. Внутри JSON-массив с полными Xray-конфигурациями:

- сверху серверы «Авто сервер 1», «Авто сервер 2», … — порции по 150 лучших узлов
  по истории проверок и задержке; каждый сервер — отдельный балансировщик `leastPing`
  с `burstObservatory` (проверка `http://www.gstatic.com/generate_204`, интервал 30 с);
- ниже серверы «Авто — 🇺🇸 США», «Авто — 🇩🇪 Германия», «Авто — 🇷🇺 Россия» и другие —
  то же, но только узлы одной страны (если в стране не меньше 2 узлов).

В ссылках для Happ к адресу добавлен фрагмент `#mywl?profile-title=base64:…`: Happ
читает его при добавлении подписки и подставляет имя «mywl — …», сам фрагмент на сервер
не отправляется. Если добавить ссылку без фрагмента, имя не подставится — удали
подписку и добавь заново ссылкой из таблицы.

Варианты «и Телеграм» собираются только из узлов, прошедших проверку `api.telegram.org`.
В каждом конфиге только vless, vmess, trojan и shadowsocks: hysteria2, tuic, anytls,
vless без TLS/REALITY и старый HTTP/2-транспорт Xray не принимает.

Для Clash/Mihomo (FlClash, Clash Verge): `sub/auto-all/all.yaml`,
`sub/auto-bs/all.yaml`, `sub/auto-all-tg/all.yaml`, `sub/auto-bs-tg/all.yaml` — YAML
с одной группой `url-test`. Интервал 300 с, порог переключения 50 мс. Happ такие YAML
не импортирует и пишет «Неизвестный тип контента»; для Happ нужны ссылки с `happ.json`.

## Имена узлов

- `5G/LTE 🇸🇪 Швеция 1` — IP сервера входит в публичный список оператора;
- `5G/LTE* 🇩🇪 Германия 4` — узел взят из подборки, которую её автор помечает как подходящую для мобильного интернета, либо его IP относится к хостингу из публичного списка ASN. В подсетях оператора его может не быть;
- `Wi-Fi 🇳🇱 Нидерланды 2` — IP вне публичных списков;
- `и Телеграм` — через узел открывается `api.telegram.org`.

Узлы отсортированы по истории проверок и задержке. Порядок меняется каждый цикл.
Номер в имени — просто порядковый номер среди узлов одного префикса и страны, не рейтинг.

## Как обновляется

1. Сбор ссылок из публичных GitHub-репозиториев и Telegram-каналов.
2. TCP-проверка порта.
3. Рукопожатие через узел и запрос `generate_204`.
4. Классификация IP по публичным CIDR, ASN-хостингам и пометкам источников.
5. Публикация одним коммитом.

## Ограничения

Проверка идёт с одного сервера в России. У другого оператора, города или устройства
результат может отличаться. Списки по операторам — наблюдения, а не официальные
перечни. Гарантий нет.
