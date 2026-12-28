<div align="center">

<h1 align="center">Asanro Elevator Enterprise Ecosystem | Polyglot ERP, Omnichannel Commerce &amp; Field Ops</h1>

<h3 align="center"><i>Public Architecture Showcase — Decoupled S2S REST Bridge, Redis Redlock, Transactional Outbox &amp; Offline-First Field Engineering</i></h3>

<p align="center">
  <a href="https://web-portal-ivory-nine.vercel.app/"><strong>Live Web Portal</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://mahdi-portfolio-cyan.vercel.app/"><strong>Portfolio &amp; Engineering Profile</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Stack-FastAPI%20%C2%B7%20Next.js%2014%20%C2%B7%20Flutter-0f766e?style=for-the-badge" alt="Stack: FastAPI · Next.js 14 · Flutter" />
  <img src="https://img.shields.io/badge/PostgreSQL%2016-Dual--DB-336791?style=for-the-badge" alt="PostgreSQL 16 Dual-DB" />
  <img src="https://img.shields.io/badge/Redis%207-Redlock-b91c1c?style=for-the-badge" alt="Redis 7 Redlock" />
  <img src="https://img.shields.io/badge/APIs-83%20REST%20%2B%202%20gRPC-1d4ed8?style=for-the-badge" alt="83 REST + 2 gRPC APIs" />
  <img src="https://img.shields.io/badge/Tests-136%20Automated-15803d?style=for-the-badge" alt="136 Automated Tests" />
  <img src="https://img.shields.io/badge/Source-Private%20%7C%20Showcase%20Public-475569?style=for-the-badge" alt="Source Private / Showcase Public" />
</p>

</div>

> **Executive Summary:** **Asanro Elevator Enterprise Ecosystem** is a polyglot commercial monorepo unifying elevator engineering ERP operations, omnichannel parts commerce (Web, Telegram, Bale), and offline-first field maintenance across `FastAPI`, `Next.js 14`, `Flutter`, `PostgreSQL 16` (Dual-DB), and `Redis 7`. This public repository publishes verified system architecture, sanitized Architecture Decision Records (ADRs), and audit metrics while keeping all proprietary application source code private inside `elevator-ecosystem-src`.

<div align="center">
  <br />
  <a href="#live-showcase"><strong>🖼️ UI Showcase Blueprint</strong></a>
  &nbsp; | &nbsp;
  <a href="#english-version"><strong>🇺🇸 Read Documentation in English</strong></a>
  &nbsp; | &nbsp;
  <a href="#persian-version"><strong>🇮🇷 مطالعه مستندات معماری به زبان فارسی</strong></a>
  <br /><br />
</div>

<a name="live-showcase"></a>

## Live Web Portal & UI Showcase Blueprint

- **Live Production Web Portal:** [https://web-portal-ivory-nine.vercel.app/](https://web-portal-ivory-nine.vercel.app/)
- **Sanitized Screenshot Specification:** [`assets/screenshots/README.md`](assets/screenshots/README.md)

To guarantee zero PII or real client data leakage, static UI screenshots are withheld from this public repository until captured from an isolated synthetic fixture profile. Planned captures cover six core views:

| # | Planned Capture | Surface & Viewport | Focus Area |
| :-: | :--- | :--- | :--- |
| 1 | `01-web-storefront-desktop.png` | Web Portal (`1440x900`) | Desktop storefront, elevator packages & RTL `Vazirmatn` design system |
| 2 | `02-web-mobile-rtl.png` | Web Portal (`360x800`) | Mobile-first responsive RTL layout (`overflow-x-hidden`, stacked CTAs) |
| 3 | `03-admin-contracts-s2s-sync.png` | Admin Console (`1440x900`) | Contract quotation/approval workflow & `CoreSyncService` S2S status badges |
| 4 | `04-mobile-technician-workbench-qr.png` | Flutter App (`390x844`) | Jalali daily task workbench, `SyncManager` offline counter & QR cabin scanner |
| 5 | `05-mobile-pm-checklist-pdf.png` | Flutter App (`390x844`) | 25-item JSONB PM checklist, `flutter_map` GPS pin & offline Persian A4 PDF |
| 6 | `06-executive-companion-sanitized.png` | Executive Companion (`390x844`) | Private Offline-First Flutter companion rendered strictly with synthetic placeholders |

<a name="english-version"></a>

---

## 1. Verified Engineering Scorecard

All figures below were verified directly against the private monorepo codebase audit (zero estimated or inflated metrics):

| Engineering Pillar | Verified Metric | Scope & Enforcement Mechanism |
| :--- | :--- | :--- |
| **API & Service Surface** | **`83` REST Endpoints** (`35` `core-api` + `48` `bot-service`) + **`2` gRPC RPCs** | `18` active mounted FastAPI routers (`7` core + `11` bot) + `AIProcessor` gRPC service (`:50051`) |
| **Automated Test Transparency** | **`38` Test Files / `136` Automated Test Cases** | `37` `pytest`/`pytest-asyncio` files (`134` tests) in `bot-service` (APIs, FSM, Redlock, Webhook Auth/Idempotency, Outbox `SKIP LOCKED`, ZarinPal v4, S3, gRPC AI Worker) + `1` Flutter test file (`2` tests); `core-api` & `web-portal` automated suites are next on the roadmap (`web-portal` enforces `tsc --noEmit` & `next lint`) |
| **Database & Schema Hygiene** | **`14` Alembic Migrations** across **`2` Isolated Logical Databases** | `3` migrations on `elevator_db` (`core-api`) + `11` migrations on `shopbot_db` (`bot-service`) on `PostgreSQL 16-alpine` |
| **Cross-Service Decoupling** | **`0` Cross-DB SQL Queries** (`CoreSyncService` REST Bridge) | `httpx.AsyncClient` 3-step provisioning (`/buildings/` -> `/elevators` -> `/contracts/`) gated by Zero-Trust S2S `INTERNAL_SERVICE_KEY` + RBAC dual auth |
| **Concurrency & Resilience** | **Redis Redlock (Atomic Lua)** + **Transactional Outbox (`SKIP LOCKED`)** | Deadlock-free sorted SKU locking, PostgreSQL `FOR UPDATE`, ZarinPal v4 `PaymentSyncWorker` reconciliation, and `Exactly-Once` Redis webhook idempotency |
| **Client UI Footprint** | **`23` Next.js App Router Pages** + **`47` Flutter Dart Files** | `21` reusable React/TSX components (Mobile-First RTL); `17` Flutter screens/tabs across `5` BLoC state machines with fail-safe offline queue |
| **Container Hardening** | **`6` Multi-Stage Non-Root Dockerfiles** (`5` core + extended stack) | Unprivileged `nonroot:appgroup` (UID `10001`) for Python services and `nextjs:nodejs` (UID `1001`) for Next.js `standalone`, `HEALTHCHECK` probes, isolated `elevator_network` |

---

## 2. Technology Stack & Specifications

### Web & Mobile Clients
| Layer | Technologies & Verified Versions | Architectural Responsibility |
| :--- | :--- | :--- |
| **Web Portal (`apps/web-portal`)** | `Next.js ^14.2.3` (App Router, `standalone`), `React ^18.3.1`, `TypeScript ^5.4.5`, `Tailwind CSS ^3.4.3` | Mobile-First Responsive RTL Web Portal (`Vazirmatn`), `Zustand ^5.0.16`, `@tanstack/react-query ^5.104.5`, `Axios ^1.20.0`, `sonner ^2.0.8`; same-origin `/api/*` proxy, contract wizard, storefront cart, ticketing & admin S2S sync console *(no offline Service Worker PWA claimed)* |
| **Field Mobile App (`apps/mobile-app`)** | `Flutter` (`Dart SDK ^3.12.2`), `flutter_bloc ^8.1.3`, `equatable ^3.0.0`, `dio ^5.11.1` | Technician & Manager field operations: `SyncManager` offline queue (`shared_preferences ^2.5.5` + `connectivity_plus ^7.3.1`), encrypted cache (`flutter_secure_storage ^11.2.0`), QR scanner (`mobile_scanner ^7.4.2`), GPS & maps (`geolocator ^14.0.1`, `flutter_map ^6.1.0`), Jalali picker (`persian_datetime_picker ^3.2.0`), image compression (`2.5.1`), offline Persian RTL PDF (`pdf ^3.11.1` / `printing ^5.13.2`), FCM push (`firebase_messaging ^15.2.0`) |

### Backend Microservices & Workers
| Service | Technologies & Verified Versions | Architectural Responsibility |
| :--- | :--- | :--- |
| **Operational ERP (`services/core-api`)** | `Python 3.12-slim`, `FastAPI ==0.109.2`, `Uvicorn ==0.27.1`, `SQLAlchemy ==2.0.25`, `psycopg2-binary ==2.9.9`, `Pydantic ==2.6.1`, `Alembic ==1.13.1` | `35` HTTP endpoints (`7` routers + `/health`): RBAC (`ADMIN`, `MANAGER`, `TECHNICIAN`, `CUSTOMER`), Zero-Trust S2S dual auth, `Building -> Elevator -> Contract` ERP, 25-item `JSONB` PM/BM reports, Jalali `TaskAssignment` (`jdatetime`), atomic debt accounting, UTF-8 BOM CSV export, background SMS dispatch |
| **Bot, Commerce & Sync (`services/bot-service`)** | `Python 3.12-slim`, `FastAPI >=0.110.0`, `Uvicorn >=0.28.0`, Async `SQLAlchemy >=2.0.28`, `asyncpg >=0.29.0`, `Pydantic >=2.7.0`, `httpx >=0.27.0` | `48` HTTP endpoints (`11` mounted routers + `/health`): CQRS orders under `SqlAlchemyUnitOfWork`, Telegram & Bale dual-channel FSM, CMS, ticketing CRM, ZarinPal v4 (`IRR`), and decoupled `CoreSyncService` REST bridge |
| **Background Workers & gRPC AI** | `OutboxProcessorWorker`, `PaymentSyncWorker`, `grpcio >=1.62.0`, `protobuf >=4.25.0` | `outbox_worker` relays `OutboxEvent` batches via `SKIP LOCKED`; `PaymentSyncWorker` reconciles stale `PENDING` ZarinPal orders and restores stock; `ai_worker` (`:50051`) exposes `ProcessVoiceCommand` and `ExtractCartFromText` RPCs under a 30s hard deadline |

### Data, Caching & Security
| Domain | Technology / Mechanism | Enforced Invariants |
| :--- | :--- | :--- |
| **Logical Dual-DB Persistence** | `PostgreSQL 16-alpine` (`elevator_db` & `shopbot_db`) | Strict service-to-database ownership; independent Alembic chains (`3` + `11`); zero cross-database SQL |
| **Distributed Locking & Idempotency** | `Redis 7-alpine` (`redis >=5.0.0`) | Per-SKU Redlock (`SET NX EX`) with atomic Lua release script; webhook `update_id` Exactly-Once store (24h processed TTL) |
| **Object & Media Storage** | Persistent Docker volumes + `MinIO` (`aioboto3 >=12.3.0`, `minio >=7.2.0`) in extended stack | Isolated media storage for service inspection attachments and storefront assets |
| **Zero-Trust Auth & Error Hygiene** | `PyJWT` / `bcrypt`, `HttpOnly` cookies, `WebhookSecurityRegistry`, `RFC 7807`, `CorrelationIdMiddleware` | Constant-time `hmac.compare_digest` webhook verification (Header / Path / `HMAC-SHA256`), dual S2S + RBAC guard on core creation routes, sanitized RFC 7807 errors |

### Containerization & Hardening
| Pillar | Specification | Topology Details |
| :--- | :--- | :--- |
| **Core Compose Topology** | `5` orchestrated services (`postgres`, `redis`, `core-api`, `bot-service`, `web-portal`) | Private bridge network `elevator_network`, named persistent volumes, automated startup migrations (`alembic upgrade head`) |
| **Extended Standalone Topology** | `services/bot-service` extended stack | Adds `minio` (`9000`/`9001`), `minio_setup`, `ai_worker` (gRPC `:50051`), and `outbox_worker` |
| **Multi-Stage Non-Root Builds** | `6` hardened Dockerfiles | Python builder/runner stages (`nonroot:appgroup`, UID `10001`); Next.js 3-stage `standalone` build (`nextjs:nodejs`, UID `1001`); HTTP/CLI `HEALTHCHECK` probes |

---

## 3. System Architecture & Sequence Diagrams

### Diagram 1: System Topology & Omnichannel Request Routing

```mermaid
flowchart TB
  subgraph Clients["Omnichannel Client Plane"]
    WebUser["Customer & Admin Browser<br/>Mobile-First RTL Web"]
    TechMobile["Field Technician & Manager App<br/>Flutter · BLoC · SyncManager Offline Queue"]
    Messengers["Telegram & Bale Messengers<br/>Webhooks & Push Notifications"]
  end

  subgraph Edge["Presentation & Proxy Tier (elevator_network)"]
    WebPortal["web-portal (:3000)<br/>Next.js 14.2.3 Standalone · /api/* Rewrite"]
  end

  subgraph Services["Decoupled Application & Worker Tier"]
    BotAPI["bot-service (:8000)<br/>FastAPI Async · 48 REST Endpoints<br/>CQRS · FSM · CoreSyncService"]
    CoreAPI["core-api (:8000 internal / :8001 host)<br/>FastAPI · 35 REST Endpoints<br/>ERP · PM/BM Reports · Finance · S2S Auth"]
    Workers["Async Workers (Extended Stack)<br/>OutboxProcessorWorker (SKIP LOCKED)<br/>PaymentSyncWorker (ZarinPal v4)"]
    AIWorker["ai_worker (gRPC :50051)<br/>ProcessVoiceCommand · ExtractCartFromText"]
  end

  subgraph Persistence["Data, Cache & External Gateways"]
    ShopDB[("PostgreSQL 16<br/>shopbot_db (11 Migrations)")]
    ElevDB[("PostgreSQL 16<br/>elevator_db (3 Migrations)")]
    Redis[("Redis 7 (:6379)<br/>Redlock Lua · Webhook Idempotency")]
    ObjStore[("Media Volumes / MinIO S3<br/>Uploads & Attachments")]
    ExtGate["External Providers<br/>ZarinPal v4 · SMS · FCM"]
  end

  WebUser --> WebPortal
  WebPortal -- "Same-Origin /api/* + HttpOnly Cookies" --> BotAPI
  Messengers -- "Webhook + HMAC/Header Auth" --> BotAPI
  BotAPI -- "S2S REST Bridge (httpx + INTERNAL_SERVICE_KEY)" --> CoreAPI
  TechMobile -- "Direct REST (Dio + SecureStorage JWT)" --> CoreAPI

  BotAPI --> ShopDB
  BotAPI --> Redis
  BotAPI --> ObjStore
  BotAPI -.->|"gRPC (30s Hard Timeout)"| AIWorker
  BotAPI --> ExtGate
  Workers --> ShopDB
  Workers --> Redis
  Workers --> ExtGate

  CoreAPI --> ElevDB
  CoreAPI --> ObjStore
  CoreAPI --> ExtGate
```

### Diagram 2: Contract Approval -> Zero-Trust S2S REST Bridge -> Offline-First Field Ops

```mermaid
sequenceDiagram
  autonumber
  participant Cust as Customer (Web / Bot)
  participant Admin as Admin (Web Portal)
  participant Bot as bot-service (CoreSyncService)
  participant ShopDB as PostgreSQL (shopbot_db)
  participant Core as core-api (Dual S2S+RBAC)
  participant ElevDB as PostgreSQL (elevator_db)
  participant Mobile as Flutter Field App (SyncManager)

  Cust->>Bot: Submit Contract Request (Web Wizard or Telegram/Bale FSM)
  Bot->>ShopDB: Persist ServiceContract (status=PENDING, sync_status=NOT_SYNCED)
  Admin->>Bot: PATCH /api/v1/contracts/admin/{id} (status=ACTIVE)
  Note over Bot: Normalize speed_ms (Regex float), stops_count → stops,<br/>annual_price → total_amount, ISO YYYY-MM-DD dates

  Bot->>Core: POST /api/v1/buildings/ (Bearer INTERNAL_SERVICE_KEY)
  Core->>ElevDB: Verify S2S Key & Insert Building
  Core-->>Bot: 201 Created (core_building_id)

  Bot->>Core: POST /api/v1/buildings/{id}/elevators
  Core->>ElevDB: Insert Elevator + unique qr_code_hash (ELV-XXXXXXXX)
  Core-->>Bot: 201 Created (core_elevator_id)

  Bot->>Core: POST /api/v1/contracts/
  Core->>ElevDB: Insert Normalized Contract
  Core-->>Bot: 201 Created (core_contract_id)

  Bot->>ShopDB: Save 3 Core UUIDs, sync_status=SYNCED (or FAILED w/o crash)
  Bot-->>Cust: Push Status Notification (Web + Telegram/Bale)

  Mobile->>Core: Fetch Jalali Tasks & Scan Cabin QR (ELV-XXXXXXXX)
  Note over Mobile: Zero-signal shaft? Queue 25-item PM Checklist + GPS<br/>+ compressed photos in SharedPreferences (SyncManager)
  Mobile->>Core: POST /api/v1/reports/ + /reports/{id}/media (on reconnect)
  Core->>ElevDB: Persist JSONB Report, Parts & Media + Queue SMS Alert
```

---

## 4. Architecture Decision Records (Sanitized Public Summaries)

| # | ADR | Core Enforced Invariants |
| :-: | :--- | :--- |
| 01 | [Dual-Database Logical Isolation & Decoupled S2S REST Bridge](docs/adr/01-dual-database-decoupled-s2s-rest-bridge.md) | Independent `elevator_db` / `shopbot_db` ownership, 3-step `httpx` bridge, boundary regex/ISO normalization, dual S2S + RBAC auth |
| 02 | [CQRS Order Pipeline, Redis Redlock, Transactional Outbox & Payment Reconciliation](docs/adr/02-cqrs-redlock-transactional-outbox-payments.md) | Sorted SKU locking, atomic Lua Redlock + `FOR UPDATE`, `SKIP LOCKED` outbox relay, ZarinPal v4 `IRR` reconciliation & stock recovery |
| 03 | [Omnichannel Webhook Security, Strategy Registry, Idempotency & RFC 7807](docs/adr/03-omnichannel-webhook-security-and-idempotency.md) | `WebhookSecurityRegistry` (`compare_digest`), Redis `Exactly-Once` webhook locks, Telegram/Bale FSM, `RFC 7807` & correlation tracing |
| 04 | [Offline-First Field Mobile Architecture — QR, GPS, PM Checklists & Persian PDF](docs/adr/04-offline-first-field-mobile-qr-gps-pdf.md) | `SyncManager` fail-safe report queue, `FlutterSecureStorage`, `ELV-XXXXXXXX` QR scan, GPS/`flutter_map`, 25-item JSONB PM, offline `Vazirmatn` PDF |

---

## 5. Executive Companion Module (Private Offline-First Companion)

Alongside the multi-service core ecosystem, the platform includes a dedicated **private Offline-First Flutter Executive Companion module** engineered for internal management oversight and standardized contract document automation.

- **Scope & Isolation:** Designed strictly for internal executive workflows without requiring continuous cloud connectivity.
- **Privacy & IP Boundary:** Both the implementation source code and compiled binaries remain strictly private; **zero client data, operational records, or proprietary DOCX templates** are stored or exposed in this public showcase repository.

---

## 6. Repository Structure

```text
elevator-ecosystem/
├── LICENSE                                                      # Proprietary All Rights Reserved notice
├── README.md                                                    # Unified bilingual architecture showcase (EN + FA)
├── assets/
│   └── screenshots/
│       └── README.md                                            # 6-screen synthetic capture blueprint & PII redaction gate
└── docs/
    └── adr/
        ├── 01-dual-database-decoupled-s2s-rest-bridge.md        # ADR-01: Dual-DB isolation & Zero-Trust S2S REST bridge
        ├── 02-cqrs-redlock-transactional-outbox-payments.md     # ADR-02: CQRS, Redis Redlock, Outbox & ZarinPal reconciliation
        ├── 03-omnichannel-webhook-security-and-idempotency.md   # ADR-03: Webhook security strategies, idempotency & RFC 7807
        └── 04-offline-first-field-mobile-qr-gps-pdf.md          # ADR-04: Offline-first Flutter field ops, QR, GPS & Persian PDF
```

---

## 7. License

All Rights Reserved — Copyright (c) 2026 Mahdi Mohebi Nia. See [./LICENSE](./LICENSE) for full terms covering this public architecture showcase and documentation.

---
<a name="persian-version"></a>

<div dir="rtl">

## 🇮🇷 راهنمای فارسی (مستندات معماری اکوسیستم سازمانی آسانسور)

**اکوسیستم سازمانی آسانسور آسانرو (Asanro Elevator Enterprise Ecosystem)** یک مونو‌ریپوی چندزبانه (Polyglot) و تجاری است که عملیات مهندسی و ERP آسانسور، فروش آنلاین قطعات و خدمات در کانال‌های وب، تلگرام و بله، و سرویس میدانی آفلاین‌فرست تکنسین‌ها را روی `FastAPI`، `Next.js 14`، `Flutter`، `PostgreSQL 16` (دیتابیس دوگانه) و `Redis 7` یکپارچه می‌کند. تمامی سورس‌کدهای اختصاصی در مخزن خصوصی `elevator-ecosystem-src` نگهداری می‌شوند و این مخزن عمومی صرفاً معماری راستی‌آزمایی‌شده، تصمیمات معماری پاک‌سازی‌شده (ADR)، شاخص‌های ممیزی‌شده و [نقشه ویترین رابط کاربری](#live-showcase) را منتشر می‌کند.

---

### ۱. کارنامه مهندسی راستی‌آزمایی‌شده

تمامی ارقام زیر حاصل ممیزی مستقیم کدبیس مخزن خصوصی هستند (صفر عدد تخمینی یا اغراق‌شده):

| ستون مهندسی | شاخص تاییدشده | دامنه و سازوکار تضمین |
| :--- | :--- | :--- |
| **سطح API و میکروسرویس‌ها** | **`83` اندپوینت REST** (`35` در `core-api` + `48` در `bot-service`) + **`2` متد gRPC** | `18` ماژول روتر فعال FastAPI (`7` هسته + `11` بات) به‌همراه سرویس gRPC `AIProcessor` روی پورت `50051` |
| **شفافیت کامل آزمون‌های خودکار** | **`38` فایل تست / `136` کیس تست خودکار** | `37` فایل `pytest`/`pytest-asyncio` (`134` تست) در `bot-service` (APIها، FSM، Redlock، امنیت و Idempotency وب‌هوک، Outbox با `SKIP LOCKED`، زرین‌پال v4، S3 و gRPC AI) + `1` فایل تست Flutter (`2` تست)؛ تست‌های خودکار `core-api` و `web-portal` در فاز بعدی قرار دارند (`web-portal` از گیت‌های `tsc --noEmit` و `next lint` بهره می‌برد) |
| **بهداشت دیتابیس و مهاجرت‌ها** | **`14` مهاجرت Alembic** در **`2` دیتابیس منطقی ایزوله** | `3` مهاجرت روی `elevator_db` (`core-api`) + `11` مهاجرت روی `shopbot_db` (`bot-service`) در `PostgreSQL 16-alpine` |
| **جداسازی بین‌سرویسی** | **`0` کوئری SQL میان‌دیتابیسی** (پل REST `CoreSyncService`) | همگام‌سازی سه‌مرحله‌ای با `httpx.AsyncClient` (`/buildings/` -> `/elevators` -> `/contracts/`) تحت گارد دوگانه Zero-Trust S2S (`INTERNAL_SERVICE_KEY`) و RBAC |
| **هم‌زمانی و تاب‌آوری مالی** | **Redis Redlock (اسکریپت اتمیک Lua)** + **Transactional Outbox (`SKIP LOCKED`)** | مرتب‌سازی قطعی SKU برای حذف Deadlock، قفل سطری `FOR UPDATE`، مغایرت‌گیری خودکار `PaymentSyncWorker` برای زرین‌پال v4 و Idempotency `Exactly-Once` وب‌هوک‌ها |
| **وسعت رابط کاربری کلاینت‌ها** | **`23` صفحه Next.js App Router** + **`47` فایل Dart در Flutter** | `21` کامپوننت واکنش‌گرا در وب (Mobile-First RTL) و `17` صفحه/تب در اپلیکیشن موبایل با `5` ماشین حالت `BLoC` و صف ارسال آفلاین |
| **سخت‌سازی کانتینرها** | **`6` فایل Dockerfile چندمرحله‌ای غیرریشه‌ای** (`5` سرویس اصلی + استک تکمیلی) | اجرای غیرروت با `nonroot:appgroup` (UID `10001`) برای پایتون و `nextjs:nodejs` (UID `1001`) برای Next.js `standalone`، پروب‌های `HEALTHCHECK` و شبکه ایزوله `elevator_network` |

---

### ۲. پشته فناوری و مشخصات لایه‌ها

#### کلاینت‌های وب و موبایل
| لایه | فناوری‌ها و نسخه‌های تاییدشده | مسئولیت معماری |
| :--- | :--- | :--- |
| **پورتال وب (`apps/web-portal`)** | `Next.js ^14.2.3` (App Router، خروجی `standalone`)، `React ^18.3.1`، `TypeScript ^5.4.5`، `Tailwind CSS ^3.4.3` | پورتال وب واکنش‌گرای Mobile-First و RTL بومی (`Vazirmatn`) با `Zustand ^5.0.16`، `@tanstack/react-query ^5.104.5`، `Axios ^1.20.0` و `sonner ^2.0.8`؛ پروکسی هم‌دامنه `/api/*`، ویزارد قرارداد، فروشگاه قطعات، تیکتینگ و کنسول همگام‌سازی S2S ادمین *(بدون ادعای غیرواقعی Service Worker آفلاین)* |
| **اپلیکیشن میدانی (`apps/mobile-app`)** | `Flutter` (`Dart SDK ^3.12.2`)، `flutter_bloc ^8.1.3`، `equatable ^3.0.0`، `dio ^5.11.1` | عملیات تکنسین و مدیران: صف آفلاین `SyncManager` (`shared_preferences ^2.5.5` + `connectivity_plus ^7.3.1`)، کش رمزنگاری‌شده (`flutter_secure_storage ^11.2.0`)، اسکنر QR (`mobile_scanner ^7.4.2`)، موقعیت‌یاب و نقشه (`geolocator ^14.0.1`، `flutter_map ^6.1.0`)، تاریخ جلالی (`persian_datetime_picker ^3.2.0`)، فشرده‌سازی عکس (`2.5.1`)، تولید PDF فارسی RTL آفلاین (`pdf ^3.11.1` / `printing ^5.13.2`) و اعلان FCM (`firebase_messaging ^15.2.0`) |

#### میکروسرویس‌های بک‌اند و پردازشگرها
| سرویس | فناوری‌ها و نسخه‌های تاییدشده | مسئولیت معماری |
| :--- | :--- | :--- |
| **هسته ERP عملیاتی (`services/core-api`)** | `Python 3.12-slim`، `FastAPI ==0.109.2`، `Uvicorn ==0.27.1`، `SQLAlchemy ==2.0.25`، `psycopg2-binary ==2.9.9`، `Pydantic ==2.6.1`، `Alembic ==1.13.1` | `35` اندپوینت REST (`7` روتر + `/health`): تفکیک نقش RBAC (`ADMIN`، `MANAGER`، `TECHNICIAN`، `CUSTOMER`)، احراز هویت دوگانه S2S، موجودیت‌های `Building -> Elevator -> Contract`، گزارش‌های PM/BM با چک‌لیست ۲۵گانه `JSONB`، ارجاع کار جلالی (`jdatetime`)، حسابداری اتمیک بدهی، خروجی اکسل `CSV` فارسی (UTF-8 BOM) و پیامک پس‌زمینه |
| **سرویس بات و فروشگاه (`services/bot-service`)** | `Python 3.12-slim`، `FastAPI >=0.110.0`، `Uvicorn >=0.28.0`، `SQLAlchemy >=2.0.28` ناهمزمان، `asyncpg >=0.29.0`، `Pydantic >=2.7.0`، `httpx >=0.27.0` | `48` اندپوینت REST (`11` روتر فعال + `/health`): الگوی CQRS سفارش‌ها تحت `SqlAlchemyUnitOfWork`، ربات دوکاناله تلگرام و بله با ماشین حالت FSM، سیستم تیکتینگ CRM، CMS، درگاه زرین‌پال v4 (`IRR`) و پل REST `CoreSyncService` |
| **پردازشگرها و سرویس AI** | `OutboxProcessorWorker`، `PaymentSyncWorker`، `grpcio >=1.62.0`، `protobuf >=4.25.0` | `outbox_worker` برای انتشار دسته‌ای رویدادها با `SKIP LOCKED`؛ `PaymentSyncWorker` برای مغایرت‌گیری سفارش‌های معلق زرین‌پال و آزادسازی موجودی؛ `ai_worker` (gRPC `:50051`) با دو متد `ProcessVoiceCommand` و `ExtractCartFromText` و ضرب‌الاجل سخت ۳۰ ثانیه‌ای |

#### داده، کش و امنیت
| حوزه | فناوری / سازوکار | قواعد تضمین‌شده |
| :--- | :--- | :--- |
| **دیتابیس دوگانه منطقی** | `PostgreSQL 16-alpine` (`elevator_db` و `shopbot_db`) | مالکیت انحصاری هر سرویس بر دیتابیس خود؛ دو زنجیره مجزای Alembic (`3` + `11`)؛ صفر دسترسی SQL میان‌دیتابیسی |
| **قفل توزیع‌شده و ضدتکرار** | `Redis 7-alpine` (`redis >=5.0.0`) | قفل Redlock به‌ازای هر SKU (`SET NX EX`) با اسکریپت اتمیک Lua برای آزادسازی؛ نگهداری `update_id` وب‌هوک با TTL ۲۴ ساعته (`Exactly-Once`) |
| **ذخیره‌سازی فایل و مدیا** | والیوم‌های ایزوله داکر + `MinIO` (`aioboto3 >=12.3.0`، `minio >=7.2.0`) در استک تکمیلی | جداسازی پیوست‌های گزارش فنی و دارایی‌های رسانه‌ای فروشگاه |
| **امنیت Zero-Trust و خطایابی** | `PyJWT` / `bcrypt`، کوکی `HttpOnly`، `WebhookSecurityRegistry`، `RFC 7807`، `CorrelationIdMiddleware` | مقایسه زمان‌ثابت کلیدها با `hmac.compare_digest` (Header / Path / `HMAC-SHA256`)، گارد دوگانه S2S + RBAC، خطاهای ساخت‌یافته بدون نشت Stack Trace |

#### کانتینرسازی و سخت‌سازی
| محور | مشخصات | جزئیات توپولوژی |
| :--- | :--- | :--- |
| **توپولوژی اصلی Compose** | `5` سرویس هماهنگ‌شده (`postgres`، `redis`، `core-api`، `bot-service`، `web-portal`) | شبکه خصوصی `elevator_network`، والیوم‌های ماندگار و اجرای خودکار `alembic upgrade head` هنگام راه‌اندازی |
| **توپولوژی تکمیلی مستقل** | استک توسعه‌یافته `services/bot-service` | شامل `minio` (`9000`/`9001`)، `minio_setup`، `ai_worker` (gRPC `:50051`) و `outbox_worker` |
| **ساخت چندمرحله‌ای غیرریشه‌ای** | `6` فایل Dockerfile سخت‌سازی‌شده | مراحل مجزای builder/runner با کاربر غیرروت `nonroot:appgroup` (UID `10001`) در پایتون و `nextjs:nodejs` (UID `1001`) در Next.js به‌همراه پروب‌های `HEALTHCHECK` |

---

### ۳. تشریح جریان‌های معماری سیستم

دو نمودار Mermaid بخش انگلیسی (در بالای همین صفحه) معماری واقعی و جریان درخواست‌ها را در دو سطح نشان می‌دهند:
1. **توپولوژی کلان سیستم و مسیریابی چندکاناله (Diagram 1):** مرورگر کاربران صرفاً با `web-portal` (`:3000`) تعامل دارد و درخواست‌های `/api/*` از طریق پروکسی هم‌دامنه با کوکی `HttpOnly` به `bot-service` (`:8000`) هدایت می‌شوند؛ پیام‌رسان‌های تلگرام و بله پس از احراز هویت وب‌هوک و بررسی Idempotency روی `Redis 7` وارد `bot-service` می‌شوند؛ انتقال قرارداد به هسته ERP صرفاً از طریق پل REST `CoreSyncService` (`httpx` + `INTERNAL_SERVICE_KEY`) انجام می‌شود و اپلیکیشن Flutter تکنسین‌ها مستقیماً (و در نبود آنتن از طریق صف آفلاین `SyncManager`) به `core-api` متصل می‌گردد.
2. **دنباله تایید قرارداد تا عملیات میدانی آفلاین‌فرست (Diagram 2):** پس از ثبت درخواست مشتری در `shopbot_db` و تغییر وضعیت قرارداد توسط ادمین به `ACTIVE`، سرویس `CoreSyncService` فیلدهایی مانند سرعت متنی `speed_ms` (استخراج عدد اعشاری با Regex)، `stops_count -> stops`، `annual_price -> total_amount` و تاریخ‌های ایزو را نرمال‌سازی کرده و در سه درخواست پیاپی `POST` ساختمان، آسانسور (با کد `ELV-XXXXXXXX`) و قرارداد را در `elevator_db` ایجاد می‌کند؛ سپس تکنسین با اسکن QR، تکمیل چک‌لیست ۲۵گانه و ثبت GPS (آنلاین یا آفلاین در `SyncManager`) گزارش سرویس را ثبت و پیامک تایید برای کارفرما ارسال می‌شود.

---

### ۴. تصمیمات معماری کلیدی (ADRهای پاک‌سازی‌شده)

| # | سند تصمیم معماری (ADR) | قواعد کلیدی اجرایی |
| :-: | :--- | :--- |
| 01 | [ایزولاسیون دیتابیس دوگانه و پل REST بین‌سرویسی Zero-Trust S2S](docs/adr/01-dual-database-decoupled-s2s-rest-bridge.md) | جداسازی کامل `elevator_db` و `shopbot_db`، پل ۳مرحله‌ای `httpx`، نرمال‌سازی مرزی داده‌ها و احراز هویت دوگانه S2S + RBAC |
| 02 | [پایپ‌لاین CQRS سفارش‌ها، Redis Redlock، الگوی Outbox و مغایرت‌گیری پرداخت](docs/adr/02-cqrs-redlock-transactional-outbox-payments.md) | قفل‌گذاری مرتب SKU بدون Deadlock، اسکریپت اتمیک Lua + `FOR UPDATE`، انتشار با `SKIP LOCKED` و بازیابی خودکار موجودی در زرین‌پال v4 |
| 03 | [امنیت وب‌هوک چندکاناله، رجیستری استراتژی، Idempotency و RFC 7807](docs/adr/03-omnichannel-webhook-security-and-idempotency.md) | احراز هویت زمان‌ثابت (`compare_digest`)، قفل `Exactly-Once` روی Redis، ماشین حالت تلگرام/بله و ردیابی خطای RFC 7807 |
| 04 | [معماری موبایل میدانی آفلاین‌فرست — QR، GPS، چک‌لیست ۲۵گانه و PDF فارسی](docs/adr/04-offline-first-field-mobile-qr-gps-pdf.md) | صف ضدخطای `SyncManager`، ذخیره‌ساز امن `FlutterSecureStorage`، اسکنر QR کابین، نقشه `flutter_map` و خروجی PDF آفلاین با فونت `Vazirmatn` |

---

### ۵. ماژول همراه مدیریتی آفلاین‌فرست (Executive Companion Module)

در کنار اکوسیستم چندسرویسی اصلی، یک **ماژول اختصاصی و خصوصی Flutter با معماری Offline-First (Executive Companion)** برای پایش مدیریتی و خودکارسازی اسناد قراردادها توسعه یافته است.

- **دامنه و استقلال عملیاتی:** طراحی‌شده برای اجرای مستقل فرآیندهای مدیریتی داخلی بدون وابستگی دائمی به اتصال شبکه.
- **مرز محرمانگی و مالکیت معنوی:** سورس‌کد و فایل‌های اجرایی این ماژول به‌طور کامل خصوصی باقی می‌مانند و **هیچ‌گونه داده مشتری، رکورد عملیاتی یا قالب قراردادی (DOCX)** در این مخزن عمومی قرار ندارد.

---

### ۶. ساختار مخزن ویترین عمومی

</div>

```text
elevator-ecosystem/
├── LICENSE                                                      # اعلامیه حقوقی مالکیت معنوی (All Rights Reserved)
├── README.md                                                    # مستندات دوزبانه معماری (انگلیسی + فارسی)
├── assets/
│   └── screenshots/
│       └── README.md                                            # نقشه ثبت ۶ اسکرین‌شات مصنوعی و گیت سانسور PII
└── docs/
    └── adr/
        ├── 01-dual-database-decoupled-s2s-rest-bridge.md        # ADR-01: دیتابیس دوگانه و پل REST بین‌سرویسی S2S
        ├── 02-cqrs-redlock-transactional-outbox-payments.md     # ADR-02: CQRS، Redis Redlock، Outbox و زرین‌پال v4
        ├── 03-omnichannel-webhook-security-and-idempotency.md   # ADR-03: امنیت وب‌هوک، Idempotency و RFC 7807
        └── 04-offline-first-field-mobile-qr-gps-pdf.md          # ADR-04: موبایل میدانی آفلاین‌فرست، QR، GPS و PDF فارسی
```

<div dir="rtl">

---

### ۷. مجوز و مالکیت معنوی

تمامی حقوق محفوظ است (All Rights Reserved — Copyright © 2026 Mahdi Mohebi Nia). برای مشاهده متن کامل شرایط مطالعه و محدودیت‌های استفاده، فایل [./LICENSE](./LICENSE) را بررسی کنید. برای مشاهده مجدد لینک پورتال زنده و مشخصات ویترین تصاویر، به [بخش بالای صفحه](#live-showcase) بازگردید.

</div>
