# LMS Platform

Web (Next.js 16), mobile (Expo / React Native) and API (ASP.NET Core 8) sharing one SQL Server database.

## Status

| Phase | Scope | State |
|---|---|---|
| 1 | Requirements, architecture, ER, API contracts | Done (`docs/`) |
| 2 | SQL Server, EF Core, Identity, auth, enrolment endpoint | Code written. Core rules verified; **API/Infrastructure never compiled** |
| 3 | Web + mobile foundations, shared API client | Done and verified against a **mock API** (see below) |
| 4 | Role-based dashboards (Admin / Teacher / Student) on web and mobile, roster access rule | Done and verified against the **mock API**; backend endpoints written, **not compiled** |
| 5 | Course/batch/user management, teacher assignment, lessons (web: full; mobile: read-only lessons) | Done and verified against the **mock API**; backend services tested, **controllers/EF not compiled** |
| 6 | Attendance, assignments + grading, quizzes (auto-scored, timed), gradebook. Web: teacher + student; mobile: student batch/quiz, teacher attendance | Done and verified against the **mock API**; backend rules/services tested, **EF mapping/controllers not compiled** |
| 7 | Fees, online payments (idempotent, signed webhooks), offline payments, receipts, refunds, fee report. Web: student + staff + admin; mobile: fees/receipts view | Done and verified against the **mock API** with a **simulated provider**; payment rules/services tested, **EF mapping, raw-SQL locking and controllers never compiled or run; no real payment provider adapter exists** |
| 8+ | Real gateway adapter, vendors/purchases, notifications/email, uploads, PDF receipts, wider reports | Not started |

## What has actually been verified

| Area | How | Result |
|---|---|---|
| `LMS.Domain`, `LMS.Application` | `dotnet build`, `LMS.SelfCheck` (enrolment capacity incl. parallel last-seat race, refresh rotation/reuse/expiry/logout, batch roster access, course/batch validation, capacity-below-enrolments, teacher assignment rules, soft-delete block, lesson visibility, https-only links, user creation/deactivation, **attendance** (percentage maths, date range, all-or-nothing saves, who may mark/read), **assignments** (due dates, late flag, resubmit until graded, grading bounds, delete/lower-max rules), **quizzes** (validation, answer secrecy in student payloads, server deadline + 30 s grace, resume returns same deadline, attempt limits, abandoned/expired attempts count, scoring), **gradebook** maths, **fees and payments**: fee status maths, fee account snapshot at enrolment, idempotent initiate (incl. 12 parallel requests), balance reservation by open checkouts, webhook HMAC signature (incl. tampered body, wrong/empty secret), event de-duplication (incl. 20 parallel deliveries), amount/currency mismatch quarantine, late failure never undoing a success, rollback when processing crashes mid-way, overpayment flagging, offline payments, refunds incl. provider refusal, receipt numbering and access, fee report). Mutation-checked: breaking the capacity, draft-visibility, quiz time-limit, graded-edit, answer-secrecy attendance-percentage, webhook-signature, event-dedupe, amount-match, no-re-credit, late-failure, balance-reservation, refund-limit, refund-admin-only or account-access rules makes checks fail | 0 errors, 283/283 checks |
| `@lms/api-client` | `tsc`, `npm run test:client` (envelope parsing, GET-only retry, never retry POST, 401 refresh-and-retry, timeout, query strings, role-discriminated dashboard, 403 mapping, per-field 422 errors, management verbs/paths, no auto-retry of writes incl. quiz start/submit, assessment verbs/paths, fee/payment verbs/paths and the Idempotency-Key header; keyed POSTs retry on network errors/503 with the same key, but a 502 business answer is never retried) | 20/20 tests |
| `apps/web` | `tsc`, `next build`, `tools/e2e-web.sh` against `tools/mock-api` (CSRF, HttpOnly cookies, silent/parallel refresh, reuse detection, logout, per-role dashboards, 403/404 rules, course/batch/user/lesson management, attendance, assignments, quizzes (real expiry with the mock's 1 s "minute"), gradebook, and **fees and payments**: idempotent initiate through the web layer, balance reservation, signed webhooks sent straight to the API (no/wrong/tampered signature, duplicate and 10-way parallel delivery, amount-mismatch quarantine, late failure, malformed/unknown events), provider outage, simulated checkout, offline payments, refunds incl. provider refusal, receipts, fee report, page routes) | 270/270 checks |
| `apps/web` screens | `npm test -w lms-web`: Vitest + Testing Library in jsdom (navigation, role gate, overview per role, users paging/filtering/create/deactivate, catalogue create/remove/assign teacher, form validation incl. server field errors, lessons: text-only rendering, https-only anchors, draft/publish/delete, 403). Phase 6 adds attendance marking, grading, quiz builder/validation, student submit, quiz taking (no answer info in the DOM, single auto-submit at the deadline, expiry message). Phase 7 adds the pay form (same attempt reuses one key, new amount gets a new key, provider outage resets the key, amount validation), staff offline recording and refunds, the simulated checkout, receipts and the admin report. Mutation-checked: breaking the role guard, 403 handling, https-only rule, no-self-deactivate, graded-lock, single-auto-submit, key reuse, key reset after outage, over-owed guard, refund-key reset or admin-only refund makes tests fail | 97/97 tests |
| `apps/mobile` | `tsc`, Metro bundle for Android and iOS (`expo export`, ~4.4 MB each) | Compiles and bundles (incl. batch, quiz, attendance, fees and receipt screens); **no screen tests, never run on a device** |

## What has NOT been verified

- **`LMS.Infrastructure` and `LMS.API` have never been compiled or run.** Their NuGet packages could not be restored where this was authored. Expect small compile errors on first build. No EF migration exists yet; nothing has run against real SQL Server.
- **Web and mobile have only been tested against `tools/mock-api`**, a stand-in that mimics the contract. They have not talked to the real .NET API.
- **The mobile app has not been run** on an emulator, simulator or device (only type-checked and bundled), and has no automated screen tests. Role tabs, secure storage, keyboard handling, back navigation, infinite scroll and refresh on a real device are untested. Expo typed routes were enabled but their generated types were not exercised.
- **The web screens have not been viewed in a real browser** (no browser was available); they are covered by jsdom component tests and HTTP-level checks only. Layout, responsiveness and visual accessibility are unchecked.
- **Role access in the .NET backend is untested end to end.** The roster rule is unit-tested in `LMS.SelfCheck`, but the controllers, `[Authorize(Roles=...)]` attributes and EF queries have never run.
- No shadcn/ui yet (its CLI needs a registry that was unreachable); the web UI uses Tailwind directly. Mobile uses React Native Paper.
- No push notifications, uploads, offline downloads or payments yet (later phases). On mobile, Admin/Teacher screens are read-only and lessons are view-only; all management (courses, batches, teachers, users, lessons) is web-only by design.

**Payments specifically (read before trusting any of it with money):**
- There is **no real payment provider adapter**. Only a *simulated* provider exists (`SimulatedGateway`, the dev-only `/api/v1/dev/gateway/...` endpoint and the web checkout page). The API refuses to start in Production with `Payments:Provider=Simulated`. A Razorpay/PayU/Stripe adapter implementing `IPaymentGateway`, with that provider's real signature scheme and event names, still has to be written and tested against the provider's sandbox.
- The EF mapping, the account-row lock (`UPDLOCK`), the insert-if-absent webhook table (`UPDLOCK, HOLDLOCK`), the receipt-number `MERGE`, the unique-index fallback (`IX_PaymentTransactions_CreatedBy_IdempotencyKey`) and the translation of SQL errors have **never run against SQL Server**. The payment logic is tested only with in-memory fakes that emulate locking and rollback.
- Webhook signatures use HMAC-SHA256 over the raw body with header `X-Signature` (generic scheme). Real providers differ (header names, timestamp tolerance, event schemas).

## Layout
```
apps/web          Next.js: UI + BFF (/api/bff/*) that keeps tokens in HTTP-only cookies
apps/mobile       Expo Router app: tokens in SecureStore (refresh) and memory (access)
packages/api-client   Shared typed client (envelope, errors, GET-only retries, 401 refresh hook)
backend/          ASP.NET Core 8 solution (Domain, Application, Infrastructure, API, SelfCheck)
tools/mock-api    In-memory API that follows the contract (dev/test only)
tools/e2e-web.sh  End-to-end check of the web BFF against the mock API
```

## Run: frontend against the mock API (works today)
```bash
npm install
npm run mock-api                                 # terminal 1: http://localhost:5001  (demo password: Demo#12345678)
LMS_API_URL=http://localhost:5001/api/v1 npm run dev -w lms-web      # terminal 2: http://localhost:3000
npm run start -w lms-mobile                      # terminal 3: Expo (Android emulator reaches host at 10.0.2.2)
```
Demo users (all use the password above): `admin@lms.local`, `teacher@lms.local` (assigned to both batches), `teacher2@lms.local` (assigned to none, to see 403 on rosters), `student1@lms.local`, `student2@lms.local`. The "Morning Batch" has 1 seat, so a second student sees "Full".

Checks: `npm run typecheck`, `npm run test:client`, `npm test -w lms-web`, `npm run build -w lms-web` then `bash tools/e2e-web.sh`.

## Run: real backend (Phase 2, needs .NET 8 + Docker)
```bash
docker compose up -d
cd backend && dotnet build LMS.sln && dotnet run --project LMS.SelfCheck
dotnet tool install --global dotnet-ef --version 8.0.11
dotnet ef migrations add InitialIdentityAndCore --project LMS.Infrastructure --startup-project LMS.API --output-dir Persistence/Migrations
dotnet run --project LMS.API     # Development: migrates and seeds demo data
```
Then point the web at it: `LMS_API_URL=http://localhost:5001/api/v1` (or trust the dev cert: `dotnet dev-certs https --trust` and use `https://localhost:7001/api/v1`).
Mobile: set `EXPO_PUBLIC_API_URL` (see `apps/mobile/.env.example`; release builds require https).

## Environment variables
| Variable | Where | Purpose |
|---|---|---|
| `LMS_API_URL` | web (server only) | API base URL incl. `/api/v1` |
| `EXPO_PUBLIC_API_URL` | mobile | API base URL; https required in release builds |
| `ConnectionStrings__Default`, `Jwt__SigningKey` (32+ chars), `Cors__Origins__0` | API | DB, token signing, allowed web origin |
| `Seed__AdminEmail`, `Seed__AdminPassword` | API | First admin if seeding is enabled |

## Security notes and known limitations
- Web: tokens never reach browser JavaScript. State-changing BFF calls need `X-Requested-With: lms-web` and a matching `Origin`.
- Refresh de-duplication in the BFF is **in-process** (5 s). With multiple web instances, parallel refreshes can look like token reuse and sign the user out; use sticky sessions or add a short reuse grace window on the API before scaling out.
- The BFF forwards `X-Forwarded-For`; the API must be configured to trust it (ForwardedHeaders) or all web logins share one rate-limit bucket.
- No CSP header yet (needs nonce setup); basic security headers are set in `next.config.ts`.
- `appsettings.Development.json` holds local-only credentials. Never reuse them.

## Phase 7 contract additions
`GET /fees/mine`, `GET /batches/{id}/fees` (manage), `GET /fees/accounts/{id}/payments`, `POST /fees/accounts/{id}/payments` (staff, offline; **Idempotency-Key required**),
`POST /payments/initiate` (student; **Idempotency-Key required**), `GET /payments/{id}`, `GET /payments/{id}/receipt`, `POST /payments/{id}/refunds` (Admin; **Idempotency-Key required**),
`GET /reports/fees` (Admin), `POST /payments/webhook` (provider only, no bearer token, `X-Signature`), and dev-only `POST /dev/gateway/payments/{id}/complete` (404 unless the simulator is on).
New codes: 409 `AMOUNT_EXCEEDS_DUE`, `NOTHING_DUE`, `IDEMPOTENCY_KEY_REUSED`, `PAYMENT_NOT_REFUNDABLE`, `REFUND_EXCEEDS_PAYMENT`; 404 `FEE_ACCOUNT_NOT_FOUND`, `PAYMENT_NOT_FOUND`, `RECEIPT_NOT_AVAILABLE`; 502 `GATEWAY_ERROR`, `REFUND_FAILED`; 401 `INVALID_SIGNATURE`.
Enrolling now creates a `FeeAccount` (snapshot of the course fee, due on the batch start date). New tables: FeeAccounts, PaymentTransactions, Receipts, Refunds, WebhookEvents, ReceiptCounters, so generate the EF migration after this phase's code. Existing enrolments (if any) need a one-off backfill of fee accounts.
**Mock-only test knobs:** `PAYMENT_WEBHOOK_SECRET`, `PENDING_HOLD_MS`, and the headers `X-Mock-Gateway: down` / `X-Mock-Gateway-Refund: fail` (the web layer does not forward them).
Required configuration: `Payments__Provider`, `Payments__WebhookSecret` (16+ characters), `Payments__CheckoutBaseUrl`.

## Phase 6 contract additions
Batch-scoped (Admin / assigned Teacher = manage; actively enrolled Student = student; everyone else 403, unknown batch 404):
`GET/PUT /batches/{id}/attendance` (+`?date=`), `GET /batches/{id}/attendance/mine`, `GET /batches/{id}/gradebook`, `GET /batches/{id}/results/mine`,
`GET/POST /batches/{id}/assignments`, `PUT/DELETE /assignments/{id}`, `POST /assignments/{id}/submission`, `GET /assignments/{id}/submissions`, `PUT /submissions/{id}/grade`,
`GET/POST /batches/{id}/quizzes`, `GET/DELETE /quizzes/{id}`, `PATCH /quizzes/{id}/publish`, `POST /quizzes/{id}/attempts`, `POST /quiz-attempts/{id}/submit`, `GET /quizzes/{id}/attempts/mine`.
New codes: 409 `DUE_DATE_PASSED`, `ALREADY_GRADED`, `MAX_MARKS_BELOW_GRADES`, `ASSIGNMENT_HAS_SUBMISSIONS`, `NO_ATTEMPTS_LEFT`, `ALREADY_SUBMITTED`, `QUIZ_TIME_EXPIRED`, `QUIZ_HAS_ATTEMPTS`; 422 `STUDENT_NOT_IN_BATCH`; 404 `ASSIGNMENT_NOT_FOUND`, `SUBMISSION_NOT_FOUND`, `QUIZ_NOT_FOUND`, `ATTEMPT_NOT_FOUND`; 409 `CONFLICT` for concurrent edits.
The backend adds tables for attendance, assignments, submissions, quizzes, questions, options, attempts and answers (and `RowVersion` columns on submissions and attempts), so generate the EF migration after this phase's code.
**Mock-only test knobs:** `QUIZ_UNIT_MS` (default 60000) and `QUIZ_GRACE_MS` (default 30000) let `tools/e2e-web.sh` treat a "quiz minute" as one second.

## Phase 5 contract additions
`POST/PUT/DELETE /courses` (Admin; delete = soft delete, 409 `COURSE_HAS_ACTIVE_ENROLLMENTS`), `GET/POST /batches`, `PUT /batches/{id}` (409 `CAPACITY_BELOW_ENROLLMENTS`),
`POST /batches/{id}/teachers`, `DELETE /batches/{id}/teachers/{teacherId}` (422 `NOT_A_TEACHER`, 409 `ALREADY_ASSIGNED`, 404 `NOT_ASSIGNED`),
`POST /users` (Teacher or Student only; 409 `EMAIL_TAKEN`), `PATCH /users/{id}/status` (409 `CANNOT_DEACTIVATE_SELF`; deactivation revokes refresh tokens),
`GET/POST /courses/{id}/lessons`, `PUT/DELETE /lessons/{id}`. Validation failures are `422 VALIDATION_ERROR` with `details: [{field, issue}]`.
`BatchSummary` and `EnrollmentSummary` gained `courseId`. The backend adds a `Lessons` table, so generate the EF migration after this phase's code.

## Phase 4 contract additions (beyond Phase 1 doc)
`GET /reports/dashboard` (role-specific, discriminated by `role`), `GET /users` (Admin), `GET /batches/mine` (Teacher), `GET /batches/{id}/students` (assigned Teacher or Admin; 403 FORBIDDEN / 404 BATCH_NOT_FOUND), `GET /enrollments/mine` (Student). Backend adds a `BatchTeachers` table, so the first EF migration must be generated after this phase's code.

## How Phase 7 rules are defined (please confirm these match your school's policy)
- **Fee account:** one per enrolment; the amount is the course fee at the moment of enrolment and never changes if the course fee is edited later. Due date = batch start date. Status: Paid, PartiallyPaid, Unpaid, Overdue (owed and past due), Overpaid.
- **Online payments:** a student may pay any part of the outstanding balance. An open (pending) checkout reserves its amount for 30 minutes so two checkouts cannot together exceed what is owed. Every payment, offline record and refund needs an `Idempotency-Key`; repeating a request with the same key returns the original result instead of charging or refunding twice, and reusing a key for a different amount is rejected.
- **Webhooks:** accepted only with a valid signature; each event id is processed once; the amount and currency must match the payment or it is quarantined (not credited, flagged for review); a success is never undone by a late failure; a failed payment may be retried on the same order and credited if it later succeeds.
- **Overpayment:** if money arrives for an already-settled account (e.g. staff recorded cash while an online checkout was open) the payment is recorded and flagged `OVERPAID` for staff; an admin must refund the excess manually. Students never see these flags.
- **Offline payments:** Admin or the batch's assigned teacher can record cash/UPI/bank transfer/cheque (a decision of mine; tighten to Admin-only if you prefer). **Refunds are Admin-only**; online refunds go through the provider, offline refunds are only recorded (the money is returned outside the system).
- **Receipts:** one per successful payment, numbered `RCT-<year>-<6 digits>`, with a snapshot of names and amounts. The web page is printable ("Save as PDF" from the browser); there is **no server-generated PDF and no emailed invoice yet**.
- **Not built:** instalment plans and fee structures beyond the course fee, taxes (GST), late fees, payment reminders, invoices, vendors/purchases ("Total Purchase / Purchase Outstanding" from the original SR requirements), paying from the mobile app (it shows fees, history and receipts; payment is on the web).

## How Phase 6 rules are defined (please confirm these match your school's policy)
- **Attendance %** = (Present + Late) / (Present + Late + Absent); Excused days are ignored. Dates must fall inside the batch's start/end and may be at most 1 day ahead of UTC today (time-zone tolerance). Saving is all-or-nothing; unmarked students are left unchanged. Stored as one row per student per day (simpler than the sessions + records tables sketched in the Phase 1 ER doc).
- **Assignments:** text answers only (no file upload yet). Students can resubmit until graded; after the due date a submission is accepted and flagged late only if the teacher allowed late work. Grading is 0..max marks, 2 decimals; a graded submission is locked.
- **Quizzes:** single-answer multiple choice, auto-scored on the server. The deadline is set by the server when an attempt starts (+30 s grace on submit). Starting again resumes the same attempt and deadline. An expired or abandoned attempt still uses up an attempt. Unanswered = 0 marks. Students never receive which option is correct, even after submitting (no answer review yet). Quizzes cannot be edited after creation (create / publish / unpublish / delete-if-no-attempts).
- **Gradebook:** attendance %, assignment earned/possible (graded work plus overdue unsubmitted work as 0; upcoming ungraded work is not counted yet), quiz earned/possible (best submitted attempt per published quiz). **No overall or weighted grade is computed.**

## Limitations found in Phase 7 (not yet fixed)
- The abandoned-checkout hold (30 minutes) is a time heuristic; a webhook arriving after it expires still credits the account (and may overpay, which is flagged).
- If the provider call fails after the payment row is created, that attempt is marked Failed under its key; the client must use a **new** key to try again (the web UI does this).
- Two simultaneous *replays* of the same keyed request can each call the provider to create an order (the provider should de-duplicate by our payment id).
- Refund calls to a provider run inside the account lock (acceptable for low-volume admin use; revisit if refunds become frequent).
- The dev simulator endpoint exists in the codebase behind configuration; confirm it is disabled in every deployed environment.

## Limitations found in Phase 6 (not yet fixed)
- The countdown on web and mobile uses the device clock and is cosmetic; the server deadline is authoritative. A device with a wrong clock may auto-submit early or late (the server still enforces the real limit).
- On mobile, leaving the quiz screen does not pause the timer and there is no back-button interception or "are you sure" prompt.
- Student quiz list calls the attempts query once per quiz (N+1); fine for small batches.
- Teachers grade assignments and build quizzes on the web only; mobile has attendance marking for teachers and the full student flow.
- Concurrency (double submit, student edits while teacher grades) relies on `RowVersion` + a 409 `CONFLICT` handler that has **never run**.

## Limitations found in Phase 5 (not yet fixed)
- **Deactivating a user does not end their current access token** (stateless JWT, up to 15 minutes). New logins and refreshes are blocked and refresh tokens are revoked. Shorten `Jwt:AccessTokenMinutes` or add a per-request active check if this matters.
- **Editing a batch's capacity is not serialised against concurrent enrolments** (enrolment locks the batch row; the admin update does not). A simultaneous enrol and capacity cut could briefly overshoot. Wrap `UpdateBatch` in the same row-lock transaction before relying on it.
- Lesson order is append-only (no reordering UI); lesson content is plain text (no rich text or file attachments yet).
- Lesson read access for students requires an **active** enrolment in any batch of the course.

## Next steps
1. Build `backend/` on a machine with NuGet access, generate the migration, and fix compile errors.
2. Point web and mobile at the real API and repeat the six-step workflow check; add xunit/Testcontainers tests.
3. Phase 8: a real payment-provider adapter (sandbox-tested), vendors/purchases, email notifications and PDF receipts/invoices, file uploads, wider reports.
