# ADR-04: Offline-First Field Mobile Architecture — QR Verification, GPS, PM Checklists & Persian PDF

## Context
Field elevator technicians perform periodic preventive maintenance (PM) and emergency breakdown (BM) rescues inside concrete elevator shafts, subterranean pits, and mechanical machine rooms where cellular connectivity frequently drops to zero. Standard online-only mobile clients fail silently or lose inspection evidence during upload, while building managers require verifiable physical presence, Jalali-dated records, and printable Persian engineering reports.

## Decision
1. **Clean BLoC State Architecture (`Flutter` / `Dart ^3.12.2`):** Organize the mobile client (`apps/mobile-app`) around 5 dedicated BLoCs (`AuthBloc`, `WorkbenchBloc`, `FinanceBloc`, `ServiceReportBloc`, `BreakdownReportBloc`) backed by repository abstractions and `Dio` HTTP interceptors talking directly to `core-api`.
2. **Fail-Safe Offline-First Queue & Encrypted Local Cache:**
   - Store JWT tokens, user role metadata, and offline read caches (`cached_today_tasks`, `cached_buildings`) inside OS-backed encrypted storage (`FlutterSecureStorage`) with automatic `401` session flush via `authStateNotifier`.
   - On network errors (`connectionTimeout`, `connectionError`, `SocketException`), `SyncManager` persists full `ServiceReportRequest` JSON payloads together with local compressed media file paths into `SharedPreferences` (`offline_reports_queue`) and checks connectivity via `connectivity_plus`.
   - During background/manual sync (`syncOfflineReports`), each queued item posts its report (`POST /api/v1/reports/`) followed by multipart media (`POST /api/v1/reports/{id}/media`). Failed items are explicitly retained in `remainingQueue` rather than dropped, guaranteeing zero inspection data loss.
3. **Physical Cabin Verification & Field Telemetry:**
   - **QR Code Cabin Tagging:** Scan unique `ELV-XXXXXXXX` cabin labels via `mobile_scanner` with animated overlay and haptic confirmation before opening inspection workflows.
   - **Geolocation & Map Verification:** Capture technician coordinates (`geolocator`) on PM/BM submission and render interactive inspection pins with `flutter_map` + `latlong2`.
   - **25-Item Structured PM Checklist & Media Compression:** Enforce structured preventive maintenance checklists (`CheckStatus`: `OK`, `NEEDS_REPAIR`, `DEFECTIVE`, `NOT_CHECKED`) stored as PostgreSQL `JSONB`, alongside consumed/replaced/requested spare parts (`ServicePart`) and client-side image compression (`flutter_image_compress`) before upload.
4. **Native Persian RTL, Jalali Calendar & Offline PDF Generation:** Lock the app to `fa_IR` RTL with bundled `Vazirmatn` Regular/Bold TTF fonts, Jalali date scheduling (`persian_datetime_picker` aligned with `core-api` `task_date_shamsi`), client-side A4 RTL PDF contract and report generation (`pdf` + `printing` + `share_plus`), and FCM + local notification alerts (`firebase_messaging`, `flutter_local_notifications`).

## Enforced Invariants & Trade-Offs
- **Verified Invariants:** Technicians can view cached daily dispatches and complete full PM/BM inspections with photo attachments in zero-signal shafts; failed sync attempts never purge unsent reports; non-emergency PM reports are server-validated against active, non-expired building contracts while emergency breakdown rescues bypass contract expiry blocks for passenger safety.
- **Trade-Offs:** Using `SharedPreferences` JSON queues plus `FlutterSecureStorage` avoids native SQLite/Hive schema migration overhead and keeps the mobile bundle lightweight, though scaling to multi-hundred queued inspections per device with complex local queries would justify migrating the queue store to an encrypted relational SQLite store in a future milestone.
