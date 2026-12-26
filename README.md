# Пульс: открывается ли Википедия из России

Каждые 20 секунд открываем Википедию с обычного домашнего интернета в центральной России (Ростелеком). Рядом в ту же секунду открываем два обычных сайта: если молчат и они, это обрыв линии, а не Википедии.

**[Посмотреть, что сейчас](https://noir-vpn.github.io/chto-otkryvaetsya/wikipedia/)**

| Файл | Что внутри |
|---|---|
| `wikipedia.json` | сводка: что сейчас, когда пропадала (`episodes`, начало и конец в секундах UTC), когда ждать следующего раза |
| `dni/ГГГГ-ММ-ДД.csv` | каждая попытка: время UTC, адрес, код ответа (000: ответа нет), секунды до TCP, до TLS, всего, код ошибки curl, IP |

Пропажей считаем не меньше трёх попыток подряд без ответа и от русской, и от английской Википедии, пока обычные сайты открываются. Обновляется раз в 10 минут, ряд идёт с 26 декабря 2026 года.

Чего здесь нет: других провайдеров и мобильного интернета. Это одна линия.

Данные в общественном достоянии (CC0). Делает [Noir](https://github.com/noir-vpn).

## In English

Since 11 December 2026 Wikipedia has been dropping out for many users in Russia roughly every two hours, for 10 to 15 minutes at a time. This repository is a continuous record from one ordinary home line in central Russia (Rostelecom): we open `ru`, `en` and `upload` every 20 seconds, next to two control sites.

- `wikipedia.json`: current state and the list of outages (`episodes`, start and end, UTC seconds).
- `dni/YYYY-MM-DD.csv`: every single attempt: UTC time, host, HTTP code (`000` means no answer), seconds to TCP connect, to TLS, total, curl exit code, IP.

An outage is at least three attempts in a row with no answer from both the Russian and the English Wikipedia while the control sites still open. One ISP, one place. Data: CC0. Run by Noir, a VPN service for people in Russia.
