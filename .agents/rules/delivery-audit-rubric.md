# Delivery App Audit Rubric (3-Way Evaluation Standard)

## 1. Core Audit Principle
NEVER treat `docs/legacy/goship-srs.md` as the absolute source of truth. Evaluate every module across 3 dimensions:
1. **As-Is (Codebase):** What `lib/` and Firebase configs actually implement and run today.
2. **Legacy SRS (`docs/legacy/goship-srs.md`):** What the student group originally documented (19 UCs, 7 SQL-style tables, 19 screens).
3. **To-Be (Real-World Logistics Benchmark):** Production standards of delivery apps (Lalamove, Ahamove, GHTK) adapted for Flutter + Firebase.

## 2. Known Legacy SRS Contradictions (Do NOT Misclassify as Code Bugs)
- **60s shipper timeout:** `QD36`/`UC03` state auto-reject, while `TS1` states auto-accept. Recommend a clear real-world rule (auto-reject & return to dispatch queue) via ADR.
- **Invoice vs Payment order:** `QD16`/`QD21` issue invoice after delivery, while `UC013` issues invoice after payment.
- **Inconsistent status names:** Legacy doc mixes `Chờ giao`, `Chờ phân công`, `Chờ nhận`, `Chờ xác nhận`, and typo `Đã hùy`. Audit must map actual status strings used in code and propose a single canonical enum.
- **Tech stack drift:** Lab 2.8/Lab 3 mention SQL Server and Google Maps, whereas the real baseline uses Firebase and OpenStreetMap (`flutter_map`). Evaluate against Firebase + OSM, not SQL Server.
- **Copy-paste errors in Lab 1.2 / Lab 4.2 / UC016:** Ignore obvious document copy-paste typos when auditing code.

## 3. Mandatory 5-Pillar Evaluation Criteria
Audit each module against these 5 pillars:
1. **Order Lifecycle & State Machine:**
   - Valid transitions only (e.g., `pending -> assigned -> accepted -> in_transit -> delivered | failed | cancelled`).
   - Block illegal jumps and check real non-happy paths: customer cancel, admin cancel, shipper reject (limit/timeout), delivery failed (reason + proof).
2. **Concurrency & Data Integrity:**
   - Prevent double-assignment or stale overwrites when Admin, Shipper, and Customer act simultaneously.
   - Verify COD/shipping fee calculations, required timestamps (`createdAt`, `assignedAt`, `completedAt`), and immutable completed orders.
3. **Role-Based Access & Firebase Security:**
   - Verify separation between `Customer`, `Admin`, and `Shipper` in both navigation/UI and Firebase Security Rules (if rules files exist in repo; flag missing rules as critical).
   - Ensure customers/shippers cannot read or mutate orders they do not own/handle.
4. **Real-Time Tracking, Maps & Cost Control:**
   - Detect unbounded Firestore listeners/streams (missing `.limit()`, streams recreated inside `build()`, memory leaks).
   - Check GPS permission handling, distance/time throttling (e.g., 20m threshold), and offline/GPS-loss fallback.
5. **UX, Validation & POD Readiness:**
   - Validate inputs (Vietnamese phone format, addresses, positive weight/COD).
   - Check Proof of Delivery (camera upload, image size/compression, error retry) and blocking/crash risks.

## 4. Mandatory Triage Tags
Every issue logged in `docs/AUDIT_REPORT.md` MUST use exactly one tag:
- `[MUST-FIX]`: Real bug, crash, broken core flow, race condition, data corruption, or security gap. Must fix before V2.
- `[REJECT-LEGACY-SRS]`: Discrepancy caused by unrealistic/contradictory legacy SRS requirements. Propose redesign + ADR instead of coding to old SRS.
- `[TECH-DEBT]`: Works today, but needs cleanup/refactor (Firebase calls inside Widgets, duplicated logic, high Firestore read cost, hardcoded strings).
- `[V2-BACKLOG]`: New capability deferred to DeliA01 V2 (Mapbox migration, AI Smart Order, AI Smart POD, AI Dispatch, Push Notifications, Multi-gateway payment).
