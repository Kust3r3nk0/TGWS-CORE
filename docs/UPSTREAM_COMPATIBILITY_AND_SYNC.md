# Политика соответствия upstream Flowseal TG-WS Proxy

**Документ:** UPSTREAM_COMPATIBILITY_AND_SYNC.md  
**Версия:** 1.0-draft  
**Дата проверки upstream:** 2026-11-29  
**Проект:** TGWS-CORE / TGWS-CLODEX  
**Канонический upstream:** https://github.com/Flowseal/tg-ws-proxy  
**Владелец реализации и совместимости:** TGWS-CORE  
**Потребитель и gate выпуска:** TGWS-CLODEX

## 1. Обязательная цель

TGWS должен быть не просто приложением, вдохновлённым TG-WS Proxy, а **поддерживаемым мобильным портом его актуального поведения**.

Цель проекта — сохранять функциональную и протокольную совместимость с актуальной стабильной версией Flowseal TG-WS Proxy на Android и iOS. Разница платформ и ограничения мобильных ОС документируются отдельно, но не используются как повод молча исключить или заменить функции upstream.

Слово «всегда» трактуется как процесс непрерывного контроля и управляемого сокращения отставания, а не физически невозможная гарантия нулевой задержки между коммитом Flowseal и релизом мобильного порта. Нельзя обещать синхронное соответствие каждому коммиту main до анализа и тестирования.

## 2. Зафиксированная исходная точка

На дату 2026-11-29 GitHub API upstream показывает:

- Репозиторий: [Flowseal/tg-ws-proxy](https://github.com/Flowseal/tg-ws-proxy)
- Последний опубликованный стабильный релиз: **v1.12.0**, опубликован 2026-11-23.
- Commit релиза / наблюдаемый HEAD main: **3fc8b9ee984fc36f52d59b2323735dc8d681864d**.
- Предыдущий commit в истории: `4a338a0f5f58b1d11360df0b023d2f13eaf1d742` — fallback CF-worker to HTTP after TimeoutError.
- Upstream — Python-проект; в GitHub указан MIT License.
- Репозиторий активно меняется; commit HEAD и release tag — разные сущности и должны проверяться независимо.

Это **baseline snapshot**, а не вечная версия. При каждом цикле синхронизации значения обновляются в `upstream/BASELINE.md`. Источники: GitHub repository, commits, releases API и Activity. Не использовать зеркала или поисковые сниппеты как первичный источник версии.

## 3. Термины и уровни соответствия

- **Upstream HEAD:** последний наблюдаемый commit основной ветки Flowseal.
- **Latest stable:** последний опубликованный non-draft, non-prerelease релиз Flowseal.
- **Tracked baseline:** конкретный tag + commit SHA, относительно которого прошли тесты TGWS.
- **Feature parity:** все применимые функции и пользовательски наблюдаемое поведение upstream учтены в матрице.
- **Protocol parity:** одинаковое поведение на wire-level для соответствующих сценариев и входов.
- **Platform deviation:** задокументированное и проверенное отличие, вызванное Android/iOS API или ограничениями распространения.
- **Upstream lag:** набор upstream commits/features/fixes после tracked baseline, ещё не проанализированных или не включённых в TGWS.

Нельзя приравнивать совпадение номера версии к совместимости. TGWS может иметь собственную версию, но в каждом релизе обязан раскрывать точный upstream baseline и статус отклонений.

## 4. Обязательная матрица соответствия

В TGWS-CORE ведётся `upstream/COMPATIBILITY_MATRIX.md`. Каждая функция/поведение upstream получает уникальный ID и поля:

| Поле | Содержание |
| --- | --- |
| Feature ID | Стабильный ID функции |
| Upstream location | Файл/символ/документация/commit upstream |
| First seen | Версия/tag/commit появления |
| Current upstream status | Active / changed / deprecated / removed |
| TGWS status | Missing / planned / implemented / tested / blocked / not-applicable |
| Platform | Core / Android / iOS / Android+iOS |
| Tests | Ссылки на unit, integration, differential и device tests |
| Deviation | Причина, риск, временный/permanent статус |
| Owner | Ответственный за реализацию/проверку |
| Target | Целевой milestone |

Матрица должна охватывать не только крупные transports, но и parsing, handshake, routing, DC/media behavior, pools, timeouts, retries, backoff, TLS, WebSocket/H2, Fake TLS, CF Worker/CF Proxy, fallback, configuration defaults, diagnostics, error handling и изменения, которые upstream считает bugfix.

**Ни одна функция не считается совместимой только по наличию класса или флага.** Статус implemented без проверяемого теста не засчитывается в parity.

## 5. Мониторинг upstream

### 5.1 Источники истины

1. GitHub API repository metadata и refs.
2. Commit list ветки main.
3. Releases/tags (stable, prerelease, draft отдельно).
4. Compare API между tracked baseline и upstream main/tag.
5. GitHub Pull Requests/Merged PRs и release notes — для контекста изменений.
6. Исходный код и тесты upstream — для понимания реального поведения.

### 5.2 Частота

- Автоматическая проверка main и releases — **каждые 6 часов**.
- Полный анализ diff и обновление матрицы — ежедневно, а также при обнаружении нового stable release.
- Срочная проверка — при security advisory, критическом регрессе или upstream hotfix.
- Перед каждым TGWS release — обязательная повторная проверка upstream HEAD и latest stable.
- Если автоматический мониторинг недоступен, статус становится UNKNOWN/STALE, а не «актуален».

Проверка должна сохранять upstream SHA, время получения, tag, список новых commits и результат анализа в истории репозитория.

### 5.3 Результат проверки

Каждый новый upstream commit получает карточку/запись с:
- SHA, датой, subject, ссылкой;
- изменёнными файлами/подсистемами;
- классификацией: security / protocol / behavior / performance / platform / docs / build;
- feature IDs из матрицы;
- необходимыми изменениями CORE и APP;
- тестами и риском;
- решением: implement / investigate / not-applicable / defer-with-reason.

Не считать merge upstream автоматически доказательством, что изменение применимо к мобильному порту.

## 6. Процесс синхронизации

### U0 — обнаружение

Мониторинг обнаруживает новый commit, tag или release. Запись в `upstream/CHANGELOG.md` создаётся с SHA и временем.

### U1 — анализ

Сравнить tracked baseline с новым upstream состоянием. Проанализировать commit diff, затронутые исходники, тесты, конфигурации и release notes. Изменения группируются по feature IDs.

### U2 — оценка применимости

Для каждого изменения определить:
- требуется ли изменение protocol/runtime;
- влияет ли оно на Android/iOS adapter или lifecycle;
- можно ли реализовать общий код в TGWS-CORE;
- есть ли платформенная невозможность или entitlement restriction;
- затрагивает ли оно безопасность, секреты, TLS или пользовательские данные;
- какие тесты подтверждают перенос поведения.

### U3 — реализация

Реализация идёт в отдельной ветке/PR. Ссылки на upstream commit обязательны в описании PR. Не копировать большие фрагменты кода upstream автоматически. Если заимствование кода всё же необходимо, провести license review и сохранить требуемые copyright/license notices.

### U4 — проверка

Запускаются:
- unit tests;
- protocol/golden-vector tests;
- differential tests с upstream на одинаковых входах;
- integration tests;
- Android/iOS device tests, когда поведение зависит от ОС;
- regression suite по ранее поддержанным функциям;
- security/performance checks при соответствующем изменении.

### U5 — принятие baseline

Только после прохождения тестов TGWS обновляет tracked baseline. Для release baseline обычно берётся latest stable. Изменения из main до релиза могут быть приняты раньше только если исправляют критическую проблему и прошли все обязательные проверки; такой baseline маркируется как commit-based, а не stable-release-based.

### U6 — выпуск

Релиз TGWS публикует:
- TGWS version;
- upstream tag и commit SHA;
- upstream main SHA на момент release;
- parity status;
- список известных отклонений;
- security fixes;
- результаты тестов и матрицу платформ.

## 7. SLO по отставанию

Это целевые сроки команды, а не гарантия upstream или мобильной ОС.

| Тип изменения upstream | Начало анализа | Целевой срок реализации/решения |
| --- | --- | --- |
| Critical security fix | ≤ 4 часов после обнаружения | Hotfix target ≤ 24 часов после подтверждения применимости и тестов |
| Protocol-breaking / Telegram connectivity regression | ≤ 4 часов | Приоритетный patch; release blocker до решения |
| Bugfix, влияющий на работающий transport | ≤ 1 рабочего дня | ≤ 3 рабочих дней |
| Новая функциональность latest stable | ≤ 2 рабочих дней | План/реализация ≤ 10 рабочих дней или документированное исключение |
| Performance/diagnostics/UI changes | ≤ 5 рабочих дней | По roadmap, отклонение фиксируется |
| Docs/build-only | ≤ 5 рабочих дней | По необходимости, без ложного объявления runtime parity |

Для критического изменения срок не означает автоматическую публикацию непроверенной сборки. Безопасность и подтверждённая работоспособность выше формального SLA.

## 8. Release gates

TGWS release запрещён, если:
- upstream baseline неизвестен или не проверялся перед релизом;
- есть необработанные critical security/protocol commits после baseline;
- обязательные P0 функции upstream отсутствуют или не имеют обоснованного platform deviation;
- differential/regression tests не прошли;
- версия CORE и версия мобильного приложения не соответствуют integration contract;
- известные отклонения скрыты от пользователя или release notes.

Разрешается релиз при наличии некритичных отклонений только если они отражены в матрице, имеют owner, риск, workaround (если есть) и target milestone.

## 9. Разделение ответственности между репозиториями

### TGWS-CORE
- Владеет upstream мониторингом, baseline, feature matrix, protocol parity и sync log.
- Реализует общий сетевой runtime и совместимость.
- Выпускает версионированный API/ABI.
- Обновляет integration contract при изменении семантики.

### TGWS-CLODEX
- Отслеживает API/capability changes CORE.
- Обеспечивает parity пользовательских сценариев на Android/iOS.
- Тестирует платформенные отклонения и системные lifecycle constraints.
- Не реализует независимо протокольные функции, которые принадлежат CORE.
- Не выпускается с несовместимой или устаревшей версией CORE.

### Общие требования
Каждый feature ID из upstream матрицы должен иметь путь до пользовательского сценария или документированное объяснение, почему он не относится к мобильному порту.

## 10. Независимость реализации и лицензия

TGWS разрабатывается с нуля и использует upstream как эталон поведения, архитектурных идей, спецификаций и тестовых сценариев. По умолчанию не переносить исходные файлы или большие фрагменты исходного кода Flowseal.

Upstream repository указывает MIT License. Если команда решит заимствовать код, тесты, assets или иные защищённые материалы, это должно пройти отдельный license/provenance review; сохраняются copyright и license notices, когда этого требует лицензия. Логотип TGWS и бренд Flowseal не считаются автоматически взаимозаменяемыми.

## 11. Обязательные файлы в TGWS-CORE

- `upstream/BASELINE.md` — tag, SHA, даты и источник.
- `upstream/COMPATIBILITY_MATRIX.md` — полный feature parity.
- `upstream/CHANGELOG.md` — обнаруженные commits/releases и решения.
- `upstream/DEVIATIONS.md` — все отличия от upstream.
- `upstream/TESTING_STRATEGY.md` — differential и regression methodology.
- `docs/adr/` — решения по архитектурным и platform deviations.
- CI workflow для проверки upstream releases/main, создания отчёта и уведомления о новых изменениях.

## 12. Критерий готовности проекта к началу реализации

До реализации основного runtime команда должна:
1. Зафиксировать baseline Flowseal v1.12.0 и SHA.
2. Заполнить feature inventory по фактическому исходному коду и документации upstream.
3. Создать первую compatibility matrix со всеми обнаруженными подсистемами.
4. Определить минимальный набор differential test vectors.
5. Создать процесс мониторинга и sync log.
6. Выделить Android/iOS feasibility deviations.
7. Утвердить критерии release gate и SLA.
8. Проверить license/provenance и attribution approach.

**Definition of Done:** разработчик может взять любой новый upstream commit, понять затронутые функции, определить влияние на TGWS-CORE/TGWS-CLODEX, увидеть необходимые тесты, принять решение о переносе и доказать текущий parity status без догадок.

## 13. Ссылки

- [Flowseal/tg-ws-proxy](https://github.com/Flowseal/tg-ws-proxy)
- [Upstream releases](https://github.com/Flowseal/tg-ws-proxy/releases)
- [Upstream commit history](https://github.com/Flowseal/tg-ws-proxy/commits/main/)
- [TGWS-CORE technical specification](./TECHNICAL_SPECIFICATION.md)
- [TGWS-CORE ↔ TGWS-CLODEX integration contract](./INTEGRATION_CONTRACT.md)
- [TGWS-CLODEX technical specification](https://github.com/Kust3r3nk0/TGWS-CLODEX/blob/main/docs/TECHNICAL_SPECIFICATION.md)
