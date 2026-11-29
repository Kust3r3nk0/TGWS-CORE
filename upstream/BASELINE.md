# Upstream baseline

**Проверено:** 2026-11-29  
**Repository:** https://github.com/Flowseal/tg-ws-proxy  
**Latest stable release:** [v1.12.0](https://github.com/Flowseal/tg-ws-proxy/releases/tag/v1.12.0)  
**Release/HEAD commit на момент проверки:** [3fc8b9ee984fc36f52d59b2323735dc8d681864d](https://github.com/Flowseal/tg-ws-proxy/commit/3fc8b9ee984fc36f52d59b2323735dc8d681864d)  
**Последнее изменение в наблюдаемой истории:** 2026-11-23 09:17:31 UTC  
**Язык upstream:** Python  
**Лицензия GitHub metadata:** MIT

## Правило обновления

Этот файл является снимком состояния на дату проверки. Он не означает, что TGWS уже совместим с v1.12.0. Перед каждым milestone и релизом повторно сверять latest stable release/tag, upstream main HEAD SHA, commit range относительно tracked baseline, release notes и затронутые исходные файлы.

Стабильная версия и HEAD могут расходиться. В релизе TGWS указывать обе величины и явно маркировать, какой baseline прошёл тесты.

## Недавние upstream изменения, требующие анализа

| Commit | Наблюдаемое изменение | Обязательное действие TGWS |
| --- | --- | --- |
| 4a338a0f5f58b1d11360df0b023d2f13eaf1d742 | Fallback CF-worker to HTTP after TimeoutError | Проверить семантику timeout/fallback и поведение при отказе Worker |
| f42468b77a36e5f75b23d6432dd61bdd056ed7b1 | CF-proxy WebSocket connection moved to separate file | Проверить разделение transport и влияние на lifecycle |
| 3fc8b9ee984fc36f52d59b2323735dc8d681864d | Version bump / release v1.12.0 | Зафиксировать stable baseline и сравнить с предыдущей версией |

## Важное замечание

Commit SHA и release metadata получены из GitHub API 2026-11-29. Подпись commit может отсутствовать; при синхронизации фиксировать SHA, не полагаться только на имя тега или номер версии.
