# Asanro Elevator Ecosystem — UI Showcase Screenshot Blueprint

This specification defines the 6 synthetic-data captures planned for the public `elevator-ecosystem` showcase. No production screenshots are committed until every view is generated from a **100% synthetic fixture dataset** passing the redaction gate below.

## Planned Synthetic Captures

| # | Target Filename | Surface & Viewport | Key Verified Capabilities to Highlight |
| :-: | :--- | :--- | :--- |
| 1 | `01-web-storefront-desktop.png` | Web Storefront — Desktop (`1440x900`) | Next.js 14.2.3 App Router hero, core elevator engineering services, parts catalog & RTL typography (`Vazirmatn`) |
| 2 | `02-web-mobile-rtl.png` | Web Portal — Mobile RTL (`360x800`) | Mobile-first responsive header, zero horizontal overflow (`overflow-x-hidden`), stacked CTAs & touch-friendly cards |
| 3 | `03-admin-contracts-s2s-sync.png` | Admin Contracts & S2S Sync Panel (`1440x900`) | Contract status workflow (`PENDING` / `QUOTED` / `ACTIVE`), `SYNCED` / `FAILED` badges & manual Core S2S sync trigger |
| 4 | `04-mobile-technician-workbench-qr.png` | Flutter Mobile App — Workbench & QR (`390x844`) | Jalali-dated technician task queue, offline pending-sync counter (`SyncManager`) & `ELV-XXXXXXXX` QR scanner overlay |
| 5 | `05-mobile-pm-checklist-pdf.png` | Flutter Mobile App — PM Checklist & PDF (`390x844`) | 25-item JSONB preventive maintenance checklist, GPS pin preview (`flutter_map`) & offline Persian RTL A4 PDF export |
| 6 | `06-executive-companion-sanitized.png` | Executive Companion — Sanitized Preview (`390x844`) | Private Offline-First Flutter Executive Companion layout populated strictly with synthetic placeholder project records |

## Mandatory PII-Masking & Visual Hygiene Gate

Every screenshot MUST satisfy all criteria below before being committed to this public repository:

1. **Synthetic Data Only (Zero Seeder Reuse):** Never capture directly from local development databases seeded with realistic customer records. Seed an isolated demo database using clearly fictitious entities (e.g., *"Alpha Sample Tower"*, *"Sample Manager A"*).
2. **Zero Real Contact Details:** Mask or replace all mobile phone numbers (use synthetic patterns such as `0900-000-0000`), email addresses (`demo@example.invalid`), and physical street addresses.
3. **Zero Government or Financial Identifiers:** Use synthetic placeholders for national IDs (`0000000000`), postal codes (`0000000000`), contract serials (`CRT-DEMO-0001`), and banking authority/reference codes.
4. **Zero Real Receipts or Client Documents:** Never expose uploaded bank receipts, client DOCX templates, or production media storage files.
5. **Clean Visual Assets Only:** Exclude any legacy or unrelated third-party promotional banners from development fixtures; display only elevator-domain engineering visuals.
6. **Zero Infrastructure Leakage:** Crop browser dev tools, internal hostnames, private LAN IPs, cookies, JWT payloads, and local filesystem paths out of every capture.
