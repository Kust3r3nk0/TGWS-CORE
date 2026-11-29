# Upstream compatibility matrix

**Baseline candidate:** Flowseal TG-WS Proxy v1.12.0 / `3fc8b9ee984fc36f52d59b2323735dc8d681864d`  
**Дата инвентаризации:** 2026-11-29  
**Статус всей матрицы:** INVENTORY-IN-PROGRESS. Наличие строки не означает, что функция уже реализована в TGWS.

| Feature ID | Подсистема upstream | Фактический ориентир upstream | Платформенный scope | TGWS status | Требуемое доказательство |
| --- | --- | --- | --- | --- | --- |
| UP-PROTO-01 | MTProto obfuscated handshake | `proxy/tg_ws_proxy.py` | CORE | Missing | Differential vectors |
| UP-PROTO-02 | Abridged / Intermediate / Secure framing | `proxy/tg_ws_proxy.py`, `proxy/bridge.py` | CORE | Missing | Golden tests incl. fragmented TCP reads |
| UP-PROTO-03 | DC extraction and media DC routing | `proxy/tg_ws_proxy.py`, `proxy/utils.py` | CORE | Missing | DC/media test vectors |
| UP-PROTO-04 | MTProto crypto context and stream bridge | `proxy/bridge.py`, `proxy/_aes.py` | CORE | Missing | End-to-end encrypted relay test |
| UP-TRAN-01 | WebSocket transport | `proxy/raw_websocket.py` | CORE | Missing | Handshake/frame interoperability |
| UP-TRAN-02 | TLS and hostname validation policy | `proxy/utils.py`, transport modules | CORE | Missing | Certificate/hostname failure tests |
| UP-TRAN-03 | Cloudflare Worker WebSocket | `proxy/cf_websocket.py`, `proxy/config.py` | CORE | Missing | Worker integration and timeout tests |
| UP-TRAN-04 | Cloudflare Proxy transport | `proxy/pool.py`, `proxy/cf_websocket.py` | CORE | Missing | Domain failover tests |
| UP-TRAN-05 | HTTP/2 / CF H2 media path | `proxy/cf_h2.py`, `proxy/h2_transport.py` | CORE | Missing | H2 flow-control, replay and media tests |
| UP-TRAN-06 | Direct TCP fallback | `proxy/bridge.py` | CORE + UI disclosure | Missing | Fallback policy + differential tests |
| UP-TRAN-07 | Fake TLS | `proxy/fake_tls.py` | CORE | Missing | Handshake vectors, replay and masking profile tests |
| UP-ROUTE-01 | DC routing / IP overrides | `proxy/config.py`, `proxy/utils.py` | CORE | Missing | DC mapping and config tests |
| UP-ROUTE-02 | Domain balancing | `proxy/balancer.py` | CORE | Missing | Deterministic routing tests with seeded RNG |
| UP-POOL-01 | WebSocket connection pool | `proxy/pool.py` | CORE | Missing | Pool lifecycle, stale socket, refill tests |
| UP-POOL-02 | CF Worker pool | `proxy/pool.py` and related transport | CORE | Missing | Shutdown/refill/backoff tests |
| UP-POOL-03 | Timeout cooldown and retry/backoff | `proxy/cf_websocket.py`, `proxy/bridge.py`, pool modules | CORE | Missing | Fake-clock retry tests |
| UP-POOL-04 | Connection lifecycle / shutdown | `proxy/event_loop.py`, `proxy/tg_ws_proxy.py` | CORE + Android/iOS lifecycle | Missing | Cancellation and repeated start/stop |
| UP-CONF-01 | Defaults, validation and config flags | `proxy/config.py` | CORE + UI | Missing | Config compatibility suite |
| UP-CONF-02 | Test DC / custom DC overrides | `proxy/config.py`, `proxy/utils.py` | CORE + UI | Missing | Test DC integration suite |
| UP-OBS-01 | Traffic/connection counters | `proxy/stats.py` | CORE + UI | Missing | Metric semantic parity |
| UP-OBS-02 | Network diagnostics | `proxy/network_debug.py`, `proxy/cf_h2.py` | CORE + UI | Missing | Redacted diagnostic fixtures |
| UP-OBS-03 | Error classification and logging | All runtime modules | CORE + UI | Missing | Error mapping + secret scrub |
| UP-MEDIA-01 | Large media streaming / bounded buffering | `proxy/cf_h2.py`, `proxy/bridge.py` | CORE | Missing | Large stream/backpressure tests |
| UP-APP-01 | Telegram deeplink / launch UX | Upstream desktop platform adapters/docs | Android/iOS-specific implementation | Not started | Device tests per platform |
| UP-APP-02 | Background runtime / tray lifecycle | Desktop-specific, not directly portable | Android/iOS-specific implementation | Platform deviation required | Real-device feasibility report |
| UP-APP-03 | Settings and user-visible toggles | Upstream configuration + desktop UI | Android/iOS | Not started | Feature-to-screen mapping |
| UP-APP-04 | Upstream updater / release UX | Desktop updater is not directly portable | Android/iOS store/update model | Platform deviation required | Store-policy ADR |

## Status vocabulary

- `Missing`: not implemented.
- `Planned`: scoped, no implementation proof.
- `Implemented`: code exists, tests not yet sufficient.
- `Tested`: tests pass on the declared baseline.
- `Blocked`: implementation blocked; reason and owner required.
- `Not-applicable`: formally justified platform/product exclusion with ADR.

## Update rule

Every upstream release and relevant commit must be compared against this table. Never change status to Tested without links to reproducible tests and the exact upstream baseline SHA. Add rows when new modules, configuration options, transports or behaviors appear upstream.
