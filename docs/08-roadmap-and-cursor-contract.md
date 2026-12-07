# Fledge Billing — Roadmap, Milestones & Cursor Development Contract

**Phase:** 8 of 8  
**Status:** Approved implementation contract  
**Version:** 1.7

## 1. Development Rule

Cursor or any other coding agent must not invent architecture or product scope. The approved product, architecture, database, compliance, template, distribution, platform and milestone documents are the source of truth. Every implementation task must reference the relevant document.

## 2. Milestones

### M0 — Foundation
Repository structure, application shell, environment configuration, logging, error handling, testing foundation.

### M1 — Business Setup
Business profile, State/UT master, GST registration settings, application settings.

### M2 — Customers
Customer CRUD, addresses, State/UT, GSTIN and registration data.

### M3 — Products & Services
Product/service CRUD, HSN/SAC, units, saved GST configuration, tax-inclusive setting.

### M4 — Billing Engine
Documents, line items, discounts, charges, totals, lifecycle, numbering.

### M5 — GST Engine
GST rules, state/UT context, place of supply, CGST/SGST/UTGST/IGST, rates, inclusive/exclusive pricing, rounding and tests.

### M6 — Invoice Templates and Vendor Customization
Template model, built-in templates, vendor-editable safe labels/fields/sections, custom fields, versioning and rendering model.

### M7 — PDF / Print / Share
Deterministic invoice rendering, PDF, print and share.

### M8 — Payments, Advances & Financial Adjustments
Payment events, customer advances, unallocated balances, payment allocations/reallocations, partial and multiple payments, refunds/reversals, derived balances/statuses, linked receipts, and linked credit/debit notes with independent numbering and tax snapshots.

### M9 — Backup & Recovery
Local backup, restore, validation, recovery workflows and optional encrypted cloud backup. Cloud backup must not be confused with synchronization.

### M10 — Update System
Version metadata, PWA/service-worker update lifecycle, Check for Updates, release notes, update state and migration handling.

### M11 — QA
Calculation tests, lifecycle tests, migration tests, rendering tests, offline tests, update tests, security tests and cross-platform browser/device validation.

### M12 — V1 Release
PWA deployment, production hosting, documentation, release checklist, account/payment service configuration, support/monitoring and production validation.

## 2.1 Historical implementation snapshot — main after PR #44 (1 November 2026)

This section is retained as a historical record of the repository before the later browser workflow PRs. Its status table and next-focus paragraph are superseded by [Product Completion PRD V1.1](./31-product-completion-prd-v1.1.md), [V1 Implementation Milestones & GitHub Issue Backlog](./32-implementation-milestones-and-issues-v1.0.md), and the current M9/M10 implementation records. Use those newer documents for current implementation status. A merged milestone label does not mean every legal scenario, user workflow or release criterion is complete.

| Area | Repository status | Verified scope and remaining boundary |
| --- | --- | --- |
| M0 — M4 | Implemented baseline | TypeScript monorepo, SQLite migrations through version 12, business/customer/product records, billing documents, exact money arithmetic and document numbering. |
| M5 — GST Engine | Core implementation merged (PR #12) | CGST/SGST/UTGST/IGST component calculations, explicit GST rate input, inclusive/exclusive pricing, tax snapshots and tests. No HSN/SAC rate lookup; place-of-supply determination for IGST Act sections 10–13 remains unresolved; compensation cess is not calculated; reverse-charge support is restricted. Do not describe this as complete coverage of all GST scenarios. |
| M6 — Templates | Partially implemented (PRs #13–17) | Built-in template snapshots, safe label/visibility edits, custom-field snapshots, sample preview and historical rendering. Section/field reordering and full brand customization remain outstanding. |
| M7 — PDF / Print / Share | Partially implemented (PR #18) | Local PDF export and printable text from the issued-document render. Full customer-facing print preview and platform share workflow remain outstanding. |
| M8 — Payments and Adjustments | Partially implemented | M8-02A customer receipts/advances, M8-02B allocation/release history with derived invoice settlement, M8-02C refunds/receipt-refund reversals, M8-04A receipt-time identity snapshots, M8-04B ordinary payment receipt print/PDF, and the read-only customer payment activity statement are merged (PRs #24–26, #29–30 and #32). Credit/debit note domain design is documented in docs/16; statutory note implementation, voucher automation and GST advance automation remain outstanding. |
| PWA and platform foundations | W0–W1G merged; W1H complete; W2/W3 browser business, customer, product and saved-rate slices implemented | A separate React/Vite browser shell is merged in `packages/web` (PR #35). W1A–W1G migrated application repositories to Promise-based contracts. W1H completed the caller/browser audit, added the adapter-neutral payment activity snapshot contract, exported safe receipt render/print-lines functions, and verified the retained browser dependency guard. Native IndexedDB currently supports business profiles, customers, products and saved GST rates. Invoice/document persistence, payment persistence, service worker, offline first-load, backup and sync are not implemented. See docs/29 and docs/30. |
| Security and accounts | Specification only | Registration, authentication, email verification, password reset, sessions and authorization are not implemented. |
| Cloud services | Specification only | Optional cloud backup, multi-device sync, subscription gateway, Admin Control Centre and product analytics are not implemented. |

The current main-branch SQLite registry has twelve migrations, including customer receipts (9), payment allocation events (10), refund/reversal events (11), and receipt-time identity snapshots (12). Preserve the existing SQLite implementation and migration history while introducing future adapters.

**W0 browser shell (PR #35 merged):** Product owner approved React + Vite with a dedicated `packages/web` package. The initial shell is responsive and uses placeholder navigation; it does not persist or transmit business data.

**W1 browser compatibility and repository audit:** Merged in PR #36 and recorded in [docs/22](./22-w1-browser-compatibility-and-repository-audit.md). The domain layer is the browser-reuse candidate; the application root barrel includes Node-only exports; persistence is Node/SQLite-specific. Current application repository contracts are synchronous and cannot be implemented directly over asynchronous IndexedDB.

**W1A async repository and transaction contract (PR #37 merged):** Recorded in [docs/23](./23-w1a-async-repository-and-transaction-contract.md). It defines Promise semantics, atomic repository commands, explicit unit-of-work boundaries, the financial/ownership invariants that must remain atomic, and the SQLite compatibility strategy.

**W1B async business/customer migration (PR #38 merged):** Business-profile and customer application use cases and their SQLite adapters now use Promise-based repository contracts. Existing SQLite transaction boundaries remain intact. Other application repositories are not yet migrated.

**W1C browser-safe entry and production bundle guard (PR #39 merged):** The curated `@fledge/application/browser` subpath exposes only the migrated business-profile/customer use cases. The Vite production build retains this API as a contract entry and rejects Node built-in imports and server runtime globals. Implementation details and verification limits are recorded in [docs/24](./24-w1c-browser-safe-entry-and-bundle-guard.md). IndexedDB schema and wrapper remain deferred until remaining application workflows have compatible async contracts. See [docs/21](./21-pwa-frontend-foundation-plan.md).

**W1D async product and saved GST rate migration (PR #40 merged):** All ProductRepository methods and product/saved-rate use cases use Promise-based contracts. SQLite write transactions remain intact, and product writes validate referenced saved GST rate ownership inside the same transaction. The curated browser entry and retained production contract include product workflows. See [docs/25](./25-w1d-async-product-and-gst-rate-repositories.md).

**W1E async invoice and document repository migration (PR #41 merged):** DocumentRepository methods and document application workflows use Promise-based contracts. SQLite finalization, number-series allocation and draft replacement retain their atomic transaction boundaries. Invoice rendering, PDF export and print callers await document reads. See [docs/26](./26-w1e-async-invoice-and-document-repository.md).

**W1F async template repository migration (PR #42 merged):** TemplateRepository methods, template use cases, previews, restoration and issued-document rendering now use Promise-based contracts. SQLite built-in installation, default selection and immutable revision writes retain their transaction boundaries. The curated browser entry includes template and preview workflows. See [docs/27](./27-w1f-async-template-repository.md).

**M8 design progress (31 October 2026):** M8-01 product direction has owner approval, with statutory automation still gated on qualified GST-practitioner review. M8-02 payment and customer-advance domain design is documented in [docs/14](./14-m8-02-payment-advance-domain-model.md). M8-02A adds customer receipt persistence, idempotent receipt recording and a derived unallocated customer advance. Allocation/release history and derived invoice settlement are merged in M8-02B. M8-02C implements append-only refund, receipt reversal and refund reversal events, derived advance adjustments and allocation guards. Credit/debit notes, statutory receipt/refund vouchers and GST advance automation remain out of scope.

**M8-04 design progress:** Ordinary payment receipt content, rendering boundaries, receipt-time identity snapshot requirements and the split between snapshot persistence and print/PDF work are documented in [docs/17](./17-m8-04-payment-receipt-generation.md). This excludes statutory GST receipt vouchers and GST advance automation.

**M8-04A implementation merged (PR #29):** Receipt-time business/customer identity snapshot capture and migration 12 are documented in [docs/18](./18-m8-04a-receipt-identity-snapshots.md). Existing receipts intentionally remain without fabricated snapshots.

**M8-04B implementation merged (PR #30):** Ordinary payment receipt print text and local A4 PDF export use persisted receipt events and immutable receipt-time identity snapshots. Legacy receipts without identity snapshots are blocked from formal print/PDF. No human-facing receipt serial number or statutory GST voucher behaviour is included.

**M8-03 design progress:** Credit/debit note categories, immutable record expectations, original-invoice linkage, date/numbering boundaries, customer-balance interactions and approval gates are documented in [docs/16](./16-m8-03-credit-debit-note-domain-model.md). This is design-only; no schema, migration, tax calculation or note workflow is authorized. D-05 to D-08 and note-specific decisions remain open pending owner/accountant and qualified GST-practitioner review.

**M8 customer payment activity statement merged (PR #32):** A read-only customer-scoped application query combines existing receipt, allocation/release, refund and reversal events with derived summary totals. It preserves receipt/invoice references and deterministic chronological ordering. It is not a full accounting ledger and does not apply credit/debit-note effects or GST treatment.

**W1G async payment repository migration (PR #43 merged):** Receipt, allocation, payment-adjustment and customer payment activity workflows now use Promise-based contracts. SQLite receipt idempotency and identity snapshot capture, allocation/release, and refund/reversal transactions remain adapter-owned. Receipt PDF export awaits the async render model and remains server-only. No schema changes or IndexedDB work were included. See [docs/28](./28-w1g-async-payment-repositories.md).

**Next implementation focus — extend W2/W3 in focused slices:** add browser invoice drafting/finalization while preserving atomic numbering and immutable snapshots. Keep each IndexedDB command within its approved repository transaction boundary; the current adapter supports business profiles, customers, products and saved GST rates. The payment activity snapshot contract and browser-safe receipt render model are in place, but payment persistence still needs its own IndexedDB adapter implementation. Keep Node PDF/filesystem code out of the browser graph. Resolve owner/accounting decisions and obtain qualified GST-practitioner review before authorizing credit/debit-note persistence or statutory behaviour. Cross-cutting security, backup/recovery and PWA lifecycle work remain mandatory before public release. Do not claim production readiness or cross-platform offline PWA support yet.


## 3. Cross-cutting platform and service prerequisites

The product direction and detailed contracts are defined in docs/11-pwa-offline-sync-and-platform-operations.md. The first browser implementation proposal is in docs/21-pwa-frontend-foundation-plan.md. These are cross-cutting capabilities, not a reason to implement every subsystem in one PR.

Before public V1 release, plan and implement focused issues for:

- Cross-platform PWA shell and supported browser matrix.
- IndexedDB persistence adapter while preserving domain/application boundaries and existing SQLite compatibility where needed.
- Offline billing and local data durability.
- Account security, email verification, password reset and sessions as defined in docs/10.
- Account/business/device identity and authorization.
- Usage-based trial allowance, monthly/annual subscription and payment gateway integration.
- Private Admin Control Centre with MFA, RBAC and audited account/device/entitlement controls.
- Detailed but privacy-conscious telemetry with notice, opt-out for optional analytics and retention limits.
- Optional encrypted cloud backup, restore and deletion.
- Optional multi-device synchronization designed into the architecture and released only after conflict, numbering, payment and security validation.

### Platform direction

- Working product label: Fledge Billing; final founder-approved brand name remains pending. Rename only after explicit approval.
- Delivery direction: cross-platform Progressive Web Application (PWA).
- Initial target platforms: Windows, Android, iPhone/iPad and macOS.
- PWA browser persistence: IndexedDB adapter.
- Existing SQLite implementation must not be casually deleted or replaced. Inspect actual code and preserve data/migration compatibility.
- Routine billing must work offline after initial app assets and account activation are available.
- Default business data mode is local-only.
- Cloud backup and cloud sync are separate, optional, explicitly enabled features.
- Background sync is platform-dependent. Always provide a safe foreground retry path; do not promise immediate background upload on every platform.

## 4. Security prerequisite

The M0–M4 repository does not yet implement authentication, login, password protection, email verification, password reset, sessions or authorization. Before customer-facing account UI or public release, implement and test the account-security prerequisite defined in docs/10. Email verification is online; already activated local billing must remain usable offline.

Admin authentication is separate from customer authentication and must include MFA, role-based permissions and immutable audit events. Account suspension must not delete local business data. A permanently offline device cannot receive remote revocation until it reconnects.

## 5. Data and synchronization rules

- Local-first is mandatory. In local-only mode, customer business records must not be uploaded to GenZales.
- PWA structured business data is stored in IndexedDB through repository interfaces. Do not use localStorage for business records.
- Request persistent browser storage where supported, but never claim it is guaranteed. Provide export and backup guidance.
- Optional cloud backup uploads a recoverable snapshot. Optional cloud sync propagates changes between device-local databases. They are not interchangeable.
- Multi-device sync is an approved target capability: an invoice created on one device should appear on another after successful sync.
- Each device retains a local database. Do not describe this as one database directly shared by all devices.
- Sync must be idempotent, resumable, business-scoped and conflict-aware.
- Finalized financial documents are immutable. Never use last-write-wins to rewrite finalized invoices.
- Invoice numbering must remain unique across devices and offline scenarios. Design a safe allocation/reservation policy before enabling multi-device finalization.
- Payments must not duplicate during retry or conflict resolution.
- Do not enable backup or sync without explicit user consent.

## 6. Subscription and trial rules

- Subscription plans: free trial, monthly and annual.
- Trial is usage-based, not day-based.
- Admin-configurable allowance: 2–5 eligible finalized bills; recommended default is 5.
- Eligible trial bills: GST tax invoices, non-GST invoices and bills of supply.
- Drafts, quotations and payment receipts do not consume the allowance.
- Trial usage follows the account/business across devices and cannot reset through reinstall or clearing local data.
- Existing data remains accessible and exportable when trial allowance is exhausted or an account is suspended.
- Integrate a payment gateway before public launch. Use a provider-independent subscription interface and server-verified, idempotent payment webhooks.
- Fledge subscription payments are separate from customer payments recorded in the local billing database.
- Admin may issue complimentary access and make audited entitlement adjustments.
- Offline entitlement/grace policy must be documented and tested before release.

## 7. Analytics and privacy rules

Detailed operational and product analytics are approved, but must be transparent and data-minimized.

- Track defined events such as app launch, module use, finalized document counts, trial consumption, backup/sync results, app version, update results and redacted crash diagnostics.
- Do not collect invoice contents, PDFs, customer identities/contact details/GSTINs, product prices, tax values, business revenue, credentials or encryption keys.
- Separate essential security/service telemetry from optional product analytics.
- Provide a clear notice, optional analytics opt-out, event retention policy and deletion process.
- Admin dashboards should prefer aggregate metrics. Access to identifiable event-level data must be restricted and audited.
- Do not call telemetry anonymous if account/device identifiers can link events.

## 8. GitHub Issue Rule

Each milestone is decomposed into small issues. A Cursor task should normally implement one issue at a time.

Issue structure:
- Objective
- User value
- Requirements
- Acceptance criteria
- Files/modules expected
- Tests required
- Relevant architecture/PRD references
- Migration impact and rollback/safety notes where applicable

## 9. Implementation Order

Foundation → Data Model → Domain → Application Use Cases → Repositories → UI → Rendering → Distribution.

For the PWA, add the IndexedDB persistence adapter and service-worker/application shell without moving GST or money logic into the UI. Platform-specific capabilities must be isolated behind adapters.

## 10. GST Development Rule

Every GST calculation rule requires source/reference, effective date/version, deterministic test cases and expected result. No GST logic may be introduced as an unexplained conditional in UI code. If a legal scenario is ambiguous, stop and report it rather than guessing.

## 11. Invoice Development Rule

Invoice calculations are centralized. Display components consume calculation results. A change to a PDF/template must never alter invoice totals. Finalized documents retain tax, template, field and relevant identity snapshots.

## 12. Database Rule

All schema changes use migrations. Never manually mutate production schema through ad-hoc startup logic. Preserve existing M0–M4 records and test migrations from both a fresh database and the current schema. Changes to IndexedDB also require versioned, tested migrations and safe upgrade handling.

## 13. Git Rule

Use meaningful commits. Avoid mixing unrelated features. Keep the main branch buildable. Use focused branches and pull requests. Do not commit secrets, credentials, signing keys, local databases, backup payloads or real customer data.

## 14. Definition of Done

An issue is complete only when implementation exists, tests exist where applicable, acceptance criteria pass, architecture rules are respected, and documentation is updated when behaviour changes. Report commands actually run and their results. Cross-platform claims require tests on the stated platforms; do not infer iOS or Android support from desktop browser tests.

## 15. First Coding-Agent Prompt Contract

Before coding any milestone, Cursor must read:
- README.md
- docs/01-product-vision.md
- docs/02-prd-v1.md
- docs/03-architecture.md
- docs/04-database-design.md
- docs/05-gst-compliance-spec.md
- docs/06-invoice-template-system.md
- docs/07-update-and-distribution.md
- docs/08-roadmap-and-cursor-contract.md
- docs/09-technology-stack.md
- docs/10-m5-to-m8-implementation-contract.md
- docs/11-pwa-offline-sync-and-platform-operations.md
- docs/12-m8-payments-advances-and-adjustments-design.md when working on M8 or related billing-date/payment adjustments.
- docs/13-m8-01-gst-compliance-and-product-decisions.md before implementing M8 statutory date, advance, receipt-voucher or credit/debit-note behaviour.

Then the coding agent summarizes the relevant architecture and implementation plan, identifies affected packages/migrations/tests, and proceeds with one approved/specified issue. It must not redesign the system unless explicitly instructed.

## 16. Historical implementation baseline and current authority

The implementation snapshot in §2.1 and the original planning text in this section are historical. M0–M4 domain foundations remain; M5 has a constrained GST calculation engine; M6 template management and M7 document output have implementation foundations with manual visual/output acceptance still open. M8 is partially delivered: receipts, advances, allocations/releases, refunds/reversals, receipt identity snapshots, ordinary receipt export/PDF application APIs and customer payment activity are implemented in the current repository. Browser receipt output UI, credit/debit-note workflows and statutory GST voucher/tax automation remain gated.

The current repository is no longer only a CLI/local HTTP health shell. It includes a React/Vite PWA with IndexedDB persistence, offline shell caching, update workflow, browser billing/payment screens and encrypted backup/restore. The Node/SQLite runtime is retained as a separate adapter path. Authentication, subscriptions, payment gateway, Admin Control Centre and cloud sync are not implemented in the current V1 baseline; their necessity depends on the owner-approved private-pilot versus public/commercial scope. Use docs/31, docs/34, docs/38 and docs/40 for current implementation and release status. M9 backup is implemented with manual acceptance pending; M10 PWA/update logic is implemented with platform acceptance and production metadata gates; M11/M12 quality and release gates remain open.

## 17. Release Gate

V1 cannot be called production-ready until critical GST calculations, financial arithmetic, invoice numbering, local data persistence, offline operation, authentication/security, vendor customization guardrails, rendering, payments, backup/restore, update behaviour, subscription/entitlement handling, privacy controls and supported-platform acceptance tests pass.

Multi-device synchronization must not be advertised as available until sync, conflict resolution, duplicate-number prevention, payment idempotency, device security and recovery tests pass.


## 18. Billing dates, GST mode and expanded M8 scope

- GST is not mandatory for every Fledge business. Registration and statutory obligations still govern the applicable business and transaction.
- Core GST/non-GST domain/application support and browser business/document workflows exist; manual setup, invoice lifecycle and output acceptance remain pending. Statutory legal determinations remain constrained.
- The saved document date is already used for numbering and rendering. The future UI must expose date selection and preserve that exact date in PDF/print.
- Do not print today's date or a generated-on date by default. Keep document date, created timestamp, finalized timestamp and optional due date separate. Financial-year numbering follows document date.
- Past/future date support is subject to legally verified validation. Technical acceptance is not legal permission.
- Payment state is separate from document lifecycle. Reconcile legacy `partial`/`paid` schema values safely if persisted.
- Payment receipts, advances, allocations/releases, refunds/reversals and derived activity are implemented in the current repository. Credit/debit-note workflows and statutory voucher/tax effects remain gated.
- M8 depends on stable finalized totals, immutable GST snapshots, historical party identity snapshots and a canonical render model.
- Read docs/12 for detailed M8 scope. Unresolved statutory questions remain blocking decisions, not assumptions.

### Required M8 sequence

1. Verify statutory date, GST advance, receipt-voucher and credit/debit-note questions using current official sources.
2. Stabilize invoice-date policy, numbering and historical party/tax snapshots.
3. Define payment, advance, allocation, refund and adjustment domain contracts.
4. Add migration and persistence with transaction/idempotency tests.
5. Add application use cases and derived balance/payment status.
6. Add receipt, credit-note and debit-note rendering.
7. Complete offline/retry/concurrency and historical immutability tests.

Do not implement M8 as only a basic payment row tied to one invoice. It requires customer-level advances and separately traceable allocation and adjustment events.


## 19. M8-01 compliance decision gate

The official-source research baseline and proposed product decisions are recorded in docs/13-m8-01-gst-compliance-and-product-decisions.md. Key controls:

- A finalized GST invoice date represents its actual issue date. Future-dated tax invoices are not finalized; future dates may be used on drafts/pro-forma documents.
- Historical invoices genuinely issued outside Fledge may be imported with their original issue date and a separate system-entry timestamp. Do not backdate a newly issued invoice to misrepresent its issue date.
- Goods advances and services advances must not share one automatic tax treatment. Notification 66/2017-Central Tax provides advance tax-payment relief for goods within its scope; service advances require section 13 analysis.
- Statutory receipt vouchers and refund vouchers are distinct from generic payment receipts and money-transfer events.
- Credit notes and debit notes are linked independent documents. Section 34 credit-note tax-adjustment deadline and conditions must be enforced separately from commercial customer-credit accounting.
- M8 implementation remains blocked pending product-owner approval, GST-practitioner review of open statutory questions, and confirmation that M5/M6/M7 snapshot/render dependencies are adequate.

The date and statutory rules above are proposed policy in a research baseline, not proof that current code enforces them and not legal advice or authorization to automate unresolved tax treatment. Current finalization does not enforce future-date rejection or provide a dedicated historical-import workflow. Do not implement open decisions by inference.

## 16. Current roadmap authority (7 December 2026)
The milestone descriptions above are the original implementation roadmap. The historical snapshot in §2.1 is explicitly superseded and must not be used as the current status. Current implementation and release scope are governed by [Product Completion PRD V1.1](./31-product-completion-prd-v1.1.md), [V1 Implementation Milestones & GitHub Issue Backlog](./32-implementation-milestones-and-issues-v1.0.md), [Current Implementation Status](./38-current-implementation-status.md), and [V1 Acceptance Runbook](./34-v1-acceptance-runbook.md).

The approved V1 distribution is PWA-only; desktop installers and cloud synchronization are deferred. The browser uses IndexedDB while the Node path retains SQLite. Encrypted backup export does not encrypt live IndexedDB records. PDF download/share currently has an observed dynamic-import failure in the owner's hosted workspace session and remains unresolved. These are current facts/gates, not completed roadmap items.

