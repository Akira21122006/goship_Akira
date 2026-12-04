# Project Rules: DeliA01 (Personal v2.0 Evolution of GoShip)
@[Delivery Audit Rubric](.agents/rules/delivery-audit-rubric.md)
## 1. Project Context & Boundary
- **Project:** DeliA01 — personal v2.0 refactor and upgrade of the group project GoShip (LogiRoute).
- **Portfolio Boundary:** Git tag `v1.0.0-goship-baseline` marks the final state of the group project. All commits after this tag represent personal engineering work.
- **Business Model:** On-demand Delivery / Logistics app (like Lalamove/Ahamove), NOT an e-commerce marketplace.
- **Roles (3):** `Customer` (Sender/Shop), `Admin` (Dispatcher / Điều phối viên), `Shipper`.
- **Current Tech Stack (Baseline):** Flutter (Dart), Firebase (Auth, Firestore / Realtime Database, Storage), OpenStreetMap (`flutter_map`), `geolocator`, Camera.
- **Planned V2 Upgrades:** Mapbox migration and AI features (Smart Order Creation, Smart POD validation, AI Dispatch Recommendation).

## 2. Strict Agent Workflow Guardrails
- **Audit-First Lock:** During any audit, comparison, or analysis task, ONLY read project files and write reports to `docs/`. NEVER modify application code (`lib/`, `android/`, `ios/`, `web/`, `pubspec.yaml`, `firebase.json`, security rules) until the user explicitly starts the Fix/Implementation phase.
- **Plan Before Multi-File Edits:** Before editing 3 or more files, present a concise plan (files affected, logic changes, risks, test steps) and wait for explicit approval.
- **Strict Scope Control:** Only touch files directly related to the requested module. NEVER opportunistically refactor unrelated screens or rename existing Firebase collections/fields without an approved ADR.
- **ADR & Git Hygiene:**
  - NEVER commit or push directly to `main`. Always work on feature/fix/chore branches.
  - NEVER hardcode API keys, tokens, or credentials in Dart files.
  - Whenever rejecting an unrealistic legacy SRS requirement or changing core architecture/schema, create an Architecture Decision Record in `docs/adr/NNN-short-title.md`.

## 3. Flutter & Firebase Engineering Standards
- **Separation of Concerns:** Keep Firebase queries, writes, and business logic out of UI widgets (`screens/`, `widgets/`). Route them through dedicated Service / Repository classes.
- **Async & Lifecycle Safety:** Always dispose `TextEditingController`, `StreamSubscription`, `Timer`, and `MapController`. Always check `if (!mounted) return;` before calling `setState` or using `BuildContext` after `await`.
- **Concurrency & Integrity:** Use Firestore Transactions or Batched Writes for critical state transitions (assigning orders, shipper accepting/rejecting, confirming delivery) to prevent race conditions.
- **Resilient UI:** Handle loading, empty, error, and offline states gracefully with clear feedback to users.

## 4. Output & Communication
- Respond in Vietnamese; keep technical terms, code identifiers, and file paths in English.
- Always cite exact file paths and class/function names when reporting findings or proposing changes.
