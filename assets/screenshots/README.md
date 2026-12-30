# Asanro Elevator Ecosystem — Sanitized UI Gallery Index

All 8 screenshots in this directory are published 1:1 in the root [`README.md`](../../README.md) after passing automated cropping, PII redaction, normalization, and lossless binary PNG metadata stripping (`0` ancillary `tEXt`/`iTXt`/`zTXt`/`EXIF`/`XMP` chunks, every file strictly `< 1.2 MB`).

## Published Gallery Assets

| # | Filename | Dimensions | Surface | Focus Area |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `01-web-admin-orders.png` | `1440×1225` | Web Portal (Desktop RTL) | 4-stage order lifecycle stepper, itemized parts invoice, ZarinPal v4 checkout &amp; ERP navigation |
| 2 | `02-web-storefront.png` | `1440×914` | Web Portal (Desktop RTL) | Hero banner, maintenance contract positioning &amp; core elevator engineering services |
| 3 | `03-mobile-admin-panel.png` | `460×956` | Flutter Mobile App | Env-bootstrapped `System Admin` (`ADMIN` RBAC) hub for staff, buildings &amp; contracts |
| 4 | `04-mobile-technician-workbench.png` | `460×956` | Flutter Mobile App | Daily field workbench, cabin QR scan launch, emergency dispatch &amp; offline pending-sync counter |
| 5 | `05-web-admin-command-center.png` | `1440×1223` | Web Portal (Desktop RTL) | Central ERP &amp; CRM command center KPIs and quick operational shortcuts |
| 6 | `06-mobile-finance-dashboard.png` | `460×956` | Flutter Mobile App | Contract receivables ledger, 30-day revenue metrics &amp; payment registration |
| 7 | `07-mobile-contract-drafting.png` | `460×956` | Flutter Mobile App | Contract status workflow, Jalali start/end date pickers &amp; financial terms |
| 8 | `08-mobile-building-elevator-spec.png` | `460×956` | Flutter Mobile App | Building master record &amp; elevator technical specifications (stops, capacity, speed, usage) |

## Applied Sanitization & Hygiene Controls

1. **Zero Browser Chrome or Emulator Frames:** Browser tabs, bookmarks, local URLs (`127.0.0.1`), Windows taskbar, floating OS docks, Android Studio toolbars, and Pixel device bezels were cropped out completely.
2. **Zero Personal Contact Information:** Every real phone number and personal name on web captures was seamlessly replaced in native `Vazirmatn` typography with synthetic placeholders (`۰۹۰۰۰۰۰۰۰۰۰`, `مدیر سیستم`, `تیم فنی آسانرو`), and faint hero background watermarks were gradient-removed.
3. **Zero Proprietary Code or Companion Exposure:** Internal source views, debug configurations, and private Executive Companion workflows are strictly excluded.
4. **Binary Metadata Stripped:** Every PNG was re-encoded from raw RGB pixels to guarantee zero embedded `tEXt`, `iTXt`, `zTXt`, `EXIF`, or `XMP` chunks.
