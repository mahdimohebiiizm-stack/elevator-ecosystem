# ADR-03: Omnichannel Webhook Security, Strategy Registry, Idempotency & RFC 7807 Observability

## Context
Customer interactions span both the Next.js Web Portal and dual messaging platforms (**Telegram** and **Bale**). Messenger webhooks present unique security and reliability challenges:
1. **Heterogeneous Authentication Mechanisms:** Different messaging gateways authenticate webhook deliveries differently (custom secret headers such as `X-Telegram-Bot-Api-Secret-Token`, query/path tokens, or HMAC-SHA256 payload signatures).
2. **At-Least-Once Webhook Retries:** Messenger platforms aggressively retry updates when response latency spikes, risking duplicate ticket creation, duplicate contract submissions, or corrupted conversational state.
3. **Cross-Channel Traceability & Error Hygiene:** Unhandled exceptions leaking raw stack traces to clients violate zero-trust boundaries, while diagnosing failures across web, bot, and REST bridge hops requires unified request correlation.

## Decision
1. **Strategy-Based `WebhookSecurityRegistry`:** Implement a pluggable authenticator hierarchy (`WebhookAuthenticator`) supporting:
   - `HeaderTokenAuthenticator` (`X-Telegram-Bot-Api-Secret-Token`, `X-Webhook-Secret`, `X-Bot-Token`, `Authorization: Bearer`);
   - `PathTokenAuthenticator` (query parameter validation);
   - `HmacSignatureAuthenticator` (`HMAC-SHA256` over raw request bytes via `X-Signature-SHA256`);
   - `CompositeWebhookAuthenticator` (logical OR composition per platform).
   Every secret comparison strictly uses constant-time `hmac.compare_digest` to neutralize timing side-channel attacks.
2. **Exactly-Once Webhook Idempotency (`RedisIdempotencyStorage`):** Gate unified webhook ingestion (`POST /api/v1/webhooks/{platform}`) behind `check_webhook_idempotency`. Incoming `update_id` keys acquire an atomic `Redis 7` lock (`SET idempotency:<key> "LOCKED" NX EX 300`); on successful processing the key transitions to `"PROCESSED"` (24-hour TTL), causing duplicate deliveries to return an immediate `200 OK` no-op acknowledgment. On processing exceptions, only `"LOCKED"` keys are released so legitimate retries succeed.
3. **Dual-Channel Conversational FSM & Role-Aware Menus:** Serve Telegram and Bale endpoints (`POST /api/v1/bot/{telegram|bale}/webhook`) with role-segregated customer and admin keyboards and a multi-step Finite State Machine (`BotState`) for contract requests, support tickets, order tracking, and admin-to-customer direct messaging via `BotNotificationService`.
4. **Centralized RFC 7807 Error Handling & Correlation IDs:** Register `CorrelationIdMiddleware` for end-to-end distributed request tracing and a centralized exception mapper (`register_error_handlers`) translating domain, authentication, validation, and lock errors into structured `RFC 7807` Problem Details payloads — eliminating ad-hoc `try/except` boilerplate in routers and preventing internal trace leakage.
5. **Web Session Hardening:** Authenticate web portal users through same-origin Next.js API rewrites (`/api/* -> bot-service`) with `HttpOnly` cookies, silent token refresh queueing in Axios, and Pydantic v2 strict schema validation at every boundary.

## Enforced Invariants & Trade-Offs
- **Verified Invariants:** Verified across automated test modules (`test_webhook_auth.py`, `test_idempotency.py`, `test_webhooks.py`, `test_bot_webhooks.py`, `test_error_handlers.py`, `test_auth_cookies.py`, `test_zero_trust_validations.py`); constant-time secret validation on every webhook; replay storms do not duplicate domain entities; every error response conforms to sanitized RFC 7807 structure.
- **Trade-Offs:** The interactive Telegram/Bale conversational FSM in `bot.py` currently uses an in-memory state dictionary for single-replica low-latency responsiveness; horizontal multi-replica scaling of `bot-service` requires externalizing FSM draft state into `Redis 7` alongside the existing idempotency and Redlock stores.
