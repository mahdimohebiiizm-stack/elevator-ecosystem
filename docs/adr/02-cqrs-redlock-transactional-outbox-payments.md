# ADR-02: CQRS Order Pipeline, Redis Redlock, Transactional Outbox & Payment Reconciliation

## Context
Parts storefront orders and online payments operate under bursty concurrent demand and unreliable third-party banking callbacks. Without explicit concurrency and recovery guarantees, three production defects emerge:
1. **Inventory Overselling & Deadlocks:** Concurrent checkouts racing on shared product SKUs can decrement stock below zero or deadlock when locking multiple SKUs in inconsistent order.
2. **Dual-Write Inconsistency:** Emitting bot/webhook notifications outside the PostgreSQL transaction loses events on process crashes or emits phantom notifications on transaction rollback.
3. **Orphaned Pending Payments:** Customers who complete payment on ZarinPal but drop their browser connection before returning to the callback URL leave paid orders stuck in `PENDING`, while abandoned sessions lock inventory indefinitely.

## Decision
1. **CQRS Separation with Unit of Work:** Split mutating commerce flows (`create_order_command`) from read models (`order_query`, `product_query`) under an async `SqlAlchemyUnitOfWork` (`IUnitOfWork`) boundary.
2. **Deterministic Two-Layer Concurrency Control (Redis Redlock + Row Locking):**
   - Deduplicate and lexicographically sort target product UUIDs prior to acquiring locks to eliminate circular wait deadlocks.
   - Acquire per-SKU distributed locks in `Redis 7` (`SET NX EX`) via `DistributedLockManager` (`distributed_lock` context manager) with an atomic Lua check-and-delete release script so a slow worker can never release another worker's renewed lock (with an async in-memory fallback for isolated unit testing).
   - Inside the PostgreSQL ACID transaction, re-lock target rows with `SELECT ... FOR UPDATE`, verify stock sufficiency, decrement inventory, and persist integer Iranian Rial (`IRR`) amounts with zero floating-point conversion.
3. **Transactional Outbox with `SKIP LOCKED` Relay:** Persist `OutboxEvent` rows (`OrderPaid`, `OrderCanceled`, order creation events) inside the exact same database transaction as state mutations. The standalone `OutboxProcessorWorker` polls unprocessed rows using PostgreSQL `SELECT ... FOR UPDATE SKIP LOCKED` in bounded batches (`batch_size=50`), enabling safe horizontal worker scaling without duplicate event dispatch.
4. **ZarinPal v4 Gateway & Autonomous Reconciliation (`PaymentSyncWorker`):** Enforce strict integer `IRR` payloads against ZarinPal v4 (`request.json` / `verify.json`) with mapped banking error codes. `PaymentSyncWorker` periodically scans stale `PENDING` orders older than a configurable expiration window (default `15 minutes`) using `with_for_update(skip_locked=True)`:
   - Queries ZarinPal for authoritative settlement status;
   - Transitions confirmed payments to `PAID` and appends an `OrderPaid` outbox event;
   - Cancels confirmed unpaid/expired orders, atomically restores SKU `stock_count` under `FOR UPDATE`, and appends an `OrderCanceled` outbox event;
   - Preserves `PENDING` state on transient gateway network errors so paid orders are never prematurely canceled.

## Enforced Invariants & Trade-Offs
- **Verified Invariants:** Covered by automated `pytest-asyncio` suites (`test_locks.py`, `test_order_command.py`, `test_order_service.py`, `test_zarinpal.py`, `test_payment.py`, `test_outbox_processor.py`, `test_payment_sync.py`); deterministic lock ordering prevents cross-SKU deadlocks; atomic Lua release guarantees lock ownership safety; stale abandoned checkouts cannot leak inventory permanently.
- **Trade-Offs:** Adding distributed locks and row-level locking introduces slight write-path latency on hot SKUs in exchange for strict inventory correctness, and outbox delivery guarantees at-least-once relay semantics requiring idempotent downstream consumers.
