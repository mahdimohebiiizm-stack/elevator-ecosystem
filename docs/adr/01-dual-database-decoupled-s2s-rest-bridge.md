# ADR-01: Dual-Database Logical Isolation & Decoupled Zero-Trust S2S REST Bridge

## Context
The Asanro Elevator Enterprise Ecosystem serves two distinct operational planes with divergent scalability, security, and failure-isolation profiles:
1. **Customer & Commerce Plane (`bot-service` -> `shopbot_db`):** High-throughput storefront orders, Telegram/Bale webhooks, ticketing CRM, CMS settings, and flat customer-submitted maintenance contract requests (`ServiceContract`).
2. **Operational Field ERP Plane (`core-api` -> `elevator_db`):** Normalized relational engineering master data (`Building -> Elevator -> Contract`), field technician dispatches (`TaskAssignment`), inspection reports (`ServiceReport`), and contract debt accounting (`Payment`).

An early synchronization design connected `bot-service` directly to `elevator_db` over raw SQL (`asyncpg`), creating tight cross-database schema coupling, violating microservice ownership boundaries, and bypassing `core-api` Pydantic validation and authorization policies.

## Decision
1. **Strict Logical Database Isolation:** Provision two separate logical databases (`elevator_db` and `shopbot_db`) on `PostgreSQL 16-alpine` via a deterministic bootstrap script, each governed by its own independent Alembic migration timeline (`3` migrations for `core-api`, `11` migrations for `bot-service`). Cross-database SQL reads and writes are forbidden.
2. **Decoupled HTTP REST Bridge (`CoreSyncService`):** Replace all direct `asyncpg` access to `elevator_db` with an asynchronous HTTP client (`httpx.AsyncClient` with explicit connect/read timeouts) executing a deterministic 3-step relational provisioning flow upon admin contract approval (`ACTIVE`) or manual re-sync:
   - `POST /api/v1/buildings/` -> returns `core_building_id`
   - `POST /api/v1/buildings/{building_id}/elevators` -> returns `core_elevator_id` + unique cabin `qr_code_hash`
   - `POST /api/v1/contracts/` -> returns `core_contract_id`
3. **Contract Boundary Normalization:** Normalize schema impedance mismatches strictly at the bridge boundary before HTTP egress — regex extraction of numeric float `speed_ms` from formatted strings (e.g., `"1.0 m/s"` -> `1.0`), field remapping (`stops_count -> stops`, `annual_price -> total_amount`), status mapping (`REJECTED -> CANCELED`), and ISO `YYYY-MM-DD` date conversion.
4. **Zero-Trust Dual Authentication (`S2S` + `RBAC`):** Introduce a dual FastAPI security dependency (`get_manager_user_or_internal_service`) alongside `verify_internal_service` on the three `core-api` creation endpoints. Requests are authorized if they present either a valid `ADMIN`/`MANAGER` JWT or an environment-injected `INTERNAL_SERVICE_KEY` Bearer secret — preserving existing human RBAC (technicians receive `403`, unauthenticated requests receive `401`) while permitting authenticated service-to-service provisioning.
5. **Fault-Tolerant State Persistence:** Persist linkage metadata (`core_building_id`, `core_elevator_id`, `core_contract_id`, `synced_at`, `sync_status`, `sync_error`) back onto `shopbot_db.service_contracts`. Any HTTP 4xx/5xx or network timeout transitions the record to `sync_status = "FAILED"` with diagnostic capture and returns gracefully without crashing the admin approval workflow.

## Enforced Invariants & Trade-Offs
- **Verified Invariants:** Zero raw cross-database SQL coupling; `core-api` remains the sole write authority over `elevator_db`; `TECHNICIAN` and `CUSTOMER` tokens remain strictly blocked from internal provisioning routes; transient `core-api` outages degrade cleanly to retryable `FAILED` states visible in the admin dashboard.
- **Trade-Offs:** Multi-step HTTP provisioning is eventually consistent rather than single-transaction ACID across both databases; retry orchestration relies on persisting linkage IDs and explicit admin re-sync triggers, and Compose service hostnames (`CORE_API_BASE_URL`) must be pinned consistently across environments.
