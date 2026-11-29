# Upstream differential and regression testing strategy

## Purpose

Prove that TGWS behavior matches the tracked Flowseal baseline, not merely that the app compiles or its own unit tests pass.

## Required test layers

1. **Inventory tests:** map upstream behavior/configuration options to stable Feature IDs.
2. **Golden vectors:** valid and invalid protocol inputs/outputs captured from a reviewed upstream revision.
3. **Differential tests:** feed equivalent inputs and controlled network fixtures to upstream and TGWS implementations; compare externally observable results.
4. **Transport integration:** WebSocket/TLS, HTTP/2, CF Worker/Proxy, fallback and timeouts against deterministic test endpoints.
5. **Fault injection:** DNS failure, TLS rejection, timeouts, resets, partial reads/writes, slow consumers, reconnects and cancellation.
6. **Mobile E2E:** real Telegram client on supported Android and iOS devices, including app switching and network changes.
7. **Regression:** every previously passing fixture runs against every candidate CORE release.

## Rules

- Record exact upstream tag, commit SHA, test harness revision, device/OS and environment.
- Do not use production user traffic or collect Telegram message contents.
- Never store real user secrets in fixtures; use generated test secrets.
- A test is not a pass if it is skipped, flaky without disposition, or run against an unknown baseline.
- Expected platform-specific differences require an ADR and a linked entry in DEVIATIONS.md.
- Release candidate reports include pass/fail/skip counts and links to artifacts.

## Minimum release gate

- All P0 protocol and transport fixtures pass.
- No known critical security or connectivity regression remains.
- Differential tests cover all changed upstream Feature IDs.
- Android and iOS device smoke tests pass for each supported release configuration.
- Regression suite passes against the exact CORE artifact embedded in the mobile app.
