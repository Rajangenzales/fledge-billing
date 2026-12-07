# Requirement-to-code traceability matrix

**Document ID:** TRACE-001  
**Version:** 0.1  
**Status:** In progress; not a frozen baseline  
**Started:** 7 December 2026  
**Scope:** Initial trace of Product Completion PRD V1.1 and Database Design V1.0  
**Rule:** A source file proves implementation presence, not end-to-end acceptance. Automated tests and owner-observed manual evidence are recorded separately. Missing evidence is not inferred.

## 1. Status vocabulary

- **Implemented / automated evidence:** implementation path and relevant automated test files are identified.
- **Implemented / manual pending:** code path exists, but required browser/device acceptance is not recorded.
- **Partial / constrained:** only a documented subset is implemented.
- **Not implemented / deferred:** absent or explicitly outside current V1.
- **Unverified:** insufficient direct evidence to decide.
- **Conflict:** source documents disagree and need reconciliation.

## 2. PRD V1.1 product-principle trace

| ID | Requirement | Implementation evidence | Automated evidence | Manual evidence | Current classification |
|---|---|---|---|---|---|
| PRD-P01 | Local-first routine billing and saved-record access | Browser IndexedDB adapter: `packages/web/src/indexed-db.js`; SQLite adapter: `packages/persistence/src/connection.ts` | IndexedDB and SQLite persistence tests exist; exact case mapping remains to be completed | Owner has used hosted browser workspace; offline persistence/reopen not accepted | Implemented foundation / manual pending |
| PRD-P02 | Device-local default dates; saved document date governs output and financial year | `packages/application/src/document.ts`; persistence document finalization; date/financial-year domain helpers | `packages/domain/src/billing.test.ts`, `packages/application/src/document.test.ts`, `packages/persistence/src/document.test.ts` | Date and FY boundary browser acceptance pending | Implemented / automated evidence; manual pending |
| PRD-P03 | Financial logic belongs in domain/application, not presentation | `packages/domain/src/money.ts`, `gst.ts`, `billing.ts`; `packages/application/src/document.ts` | Domain/application tests identified; UI boundary audit docs 29/38 | Browser journey pending | Implemented foundation; boundary audit to finish |
| PRD-P04 | Finalized financial documents preserve original values/snapshots | Application document model; SQLite document repository; browser document repository; snapshot migrations | Application and persistence document tests cover finalization and historical snapshots | Owner manually finalized a synthetic invoice; mutation/historical reload not fully tested | Implemented / automated evidence; manual pending |
| PRD-P05 | Backup and synchronization are distinct, opt-in capabilities | `packages/web/src/backup.js`; no cloud sync implementation in current baseline | Backup tests identified; cloud sync absent | Backup/restore acceptance pending | Backup implemented; cloud sync deferred |
| PRD-P06 | GST is sourced/versioned/testable/reviewed; settings cannot override legal treatment | `packages/domain/src/gst.ts`; `packages/persistence/src/gst.ts`; selected place-of-supply and user-entered rates | `packages/domain/src/gst.test.ts`, billing/application/persistence tests | GST UI limitation observed; practitioner evidence incomplete | Partial / constrained; compliance sign-off open |
| PRD-P07 | Versioned migrations and recoverable updates | `packages/persistence/src/migrate.ts`; SQLite migrations 1–17; IndexedDB schema version 6; PWA update path | Migration and backup tests identified | Upgrade/rollback and real-browser recovery pending | Implemented foundation / manual pending |
| PRD-P08 | Feature completion requires full user journey and acceptance | PRD acceptance journey; runbook docs 34; implementation register docs 38 | Automated suites exist, but no single complete end-to-end acceptance result | Full journey remains incomplete; PDF download/share failure observed by owner | Not accepted / release gate open |

## 3. PRD V1 required capability trace

| ID | Capability | Implementation evidence | Test evidence | Manual evidence | Classification |
|---|---|---|---|---|---|
| PRD-C01 | Business profile setup, State/UT, GST and invoice preferences | Browser business repository and business UI; SQLite business persistence; state data in domain | Business/domain/persistence tests to map fully | Owner created/edited sample business; full validation/reload/scoping pending | Implemented foundation / manual pending |
| PRD-C02 | Seven optional sector presets and matching templates | Domain preset/template definitions and browser setup workflow | Preset/template tests to map fully | Not fully accepted | Implemented foundation / manual pending |
| PRD-C03 | Customer CRUD and business ownership | Browser customer repository in `indexed-db.js`; SQLite customer persistence | Customer adapter tests to map fully | Owner created sample customer; full CRUD/scoping pending | Implemented foundation / manual pending |
| PRD-C04 | Products/services, HSN/SAC, units, price, discount and saved rates | Browser product/saved-rate repositories; SQLite product persistence | Product and saved-rate tests to map fully | User entered saved GST rates and product; edit/inactive/reload pending | Implemented foundation / manual pending |
| PRD-C05 | Tax invoice, non-GST invoice, Bill of Supply, quotation and receipt workflows | Domain document types; application document workflow; receipt/payment application services | Domain/application/persistence document and payment tests | Owner saw only three document types in UI; full supported document matrix not accepted | Partial / UI discrepancy to trace |
| PRD-C06 | Draft/edit/validation/finalize/retrieve/cancel | `packages/application/src/document.ts`; persistence document adapters | Application and persistence document tests | Owner created/finalized synthetic invoice; draft/reopen/cancel lifecycle pending | Implemented / automated evidence; manual pending |
| PRD-C07 | Invoice numbering and financial-year uniqueness | Application number-series logic; SQLite and IndexedDB number-series stores | Billing/application/persistence tests | FY boundary and retry acceptance pending | Implemented / automated evidence; manual pending |
| PRD-C08 | Supported GST calculation and display | `packages/domain/src/gst.ts`; application document calculation; persistence tax snapshots | GST/billing/application/persistence tests | Owner observed GST amount and total; place-of-supply UI unclear | Partial / constrained |
| PRD-C09 | Built-in templates and approved customization | Domain templates; SQLite template persistence; IndexedDB templates; browser template UI | Template tests and PRD records PR #66 | Realistic template and historical rendering acceptance pending | Implemented foundation / manual pending |
| PRD-C10 | Deterministic preview/PDF/print/share | `packages/application/src/preview.ts`, `packages/domain/src/print.ts`, `packages/application/src/pdf.ts`, `IssuedDocumentOutput.jsx` | PDF, preview, persistence tests | Preview appeared linear/text-like; PDF download/share both failed with module-fetch error; print dialog opened but output not inspected | Partial / defect unresolved |
| PRD-C11 | Receipts, advances, partial/multiple payments, allocations, refunds and reversals | `PaymentsDirectory.jsx`; IndexedDB receipt/allocation/adjustment stores; application payment workflows | Payment/application/persistence tests | Manual financial-invariant and retry/reload acceptance pending | Implemented foundation / manual pending |
| PRD-C12 | Derived balances/payment status separate from document lifecycle | Application payment read models and customer activity view | Payment activity/snapshot tests | UI balance scenarios pending | Implemented foundation / manual pending |
| PRD-C13 | Offline billing after successful initial online load/cache | PWA manifest/service worker; IndexedDB local data | PWA/build tests; runtime offline proof not established here | Offline install/startup/billing not accepted | Implemented foundation / manual pending |
| PRD-C14 | Backup, restore and recovery | `packages/web/src/backup.js`; schema v6, eleven stores; AES-GCM/PBKDF2; exact schema-v5 legacy conversion | Backup tests are present; detailed cases to map | Real browser clean-profile restore pending | Implemented / automated evidence; manual pending |
| PRD-C15 | Safe application update checks and release handling | PWA lifecycle/update code and release manifest | Update/build tests to map | Platform update/recovery pending; release metadata remains development version | Partial / release gates open |
| PRD-C16 | User-facing errors, data-safety guidance and documentation | Browser storage/backup errors; docs 33, 34, 36, 38 | Error-path tests to map | User guidance comprehension not tested | Partial / verification pending |

## 4. Database Design V1.0 logical entity crosswalk

The original database design is a logical model, not a physical schema shared identically by SQLite and IndexedDB. This crosswalk records whether a concept is represented in each adapter. Exact field-by-field mapping remains in progress.

| Logical entity in docs/04 | SQLite evidence | Browser IndexedDB evidence | Current note |
|---|---|---|---|
| business | Migration/business repository files; business profile fields | `business` store | Implemented concept; exact field mapping pending |
| state_ut | State/UT domain master and migration references | State/UT values are domain constants; no separate IndexedDB store | Reference data, not a browser master store |
| district | No dedicated district table confirmed in current migration inventory | No district store | Not evidenced as implemented; check if district fields are represented as free text/omitted |
| customer | Customer migration/repository | `customers` store | Implemented concept |
| product_service | Product migration/repository | `products` store | Implemented concept |
| tax_rate | Saved/user GST rate and tax category persistence; statutory GST rules are separate | `savedGstRates` store | Logical entity split: saved user rates are not statutory rule catalogue |
| gst_rule_version | Migration v6 `gst_rule_version`, UTGST territory mapping | Domain GST rule versions; no separate IndexedDB rule store | Implemented reference rules in code; browser does not persist a separate rule table |
| document | Document migration/repository and later migrations | `documents` store | Implemented concept; physical schemas differ |
| document_item | Child table and document repository | Nested document record structure | Implemented concept; physical representation differs |
| document_tax | Migration v6 tax table | Tax snapshots within browser document records | Implemented concept; exact persistence mapping pending |
| document_charge | Charge table and document repository | Charge data in browser document records | Implemented concept |
| payment | Replaced/expanded by customer receipt and event-based payment model | `customerReceipts`, `paymentAllocationEvents`, `paymentAdjustmentEvents` | Original single payment table is superseded by event model |
| number_series | Number-series table/repository | `numberSeries` store | Implemented concept |
| invoice_template | Template schema/repository | `templates` store | Implemented concept; richer revision/section model |
| template_section | SQLite template section/field structures | Template configuration/revision data in `templates` records | Concept represented; exact shape mapping pending |
| app_setting | No dedicated implementation confirmed | No dedicated store | Not evidenced; verify whether unused/out of scope |
| business_setting | Business settings embedded in business/profile or related records; exact mapping pending | No dedicated store confirmed | Needs field-level trace |
| audit_event | No general audit-event table confirmed | No general audit-event store | Not evidenced; likely not implemented |
| Future entities (branch/user/role/sync/e-invoice/e-waybill/credit/debit/inventory/ledger/reconciliation) | No current implementation claimed | No current implementation claimed | Future-only/non-goals unless separately approved |

## 5. Database design principles trace

| ID | Principle | Evidence | Classification |
|---|---|---|---|
| DB-P01 | Normalized entities, snapshots, version references, controlled migrations | SQLite migration history 1–17; IndexedDB v6; separate adapters | Implemented foundation; detailed schema audit pending |
| DB-P02 | Finalized document snapshots protect historical invoices | Document party/item/tax/template snapshots and migration additions | Automated evidence exists; field-level test mapping pending |
| DB-P03 | Saved product rate distinct from statutory GST rule version | Saved GST rate store vs `gst_rule_version` and domain rule catalogue | Implemented concept |
| DB-P04 | State/UT IDs and historical jurisdiction context | State references and document supplier/recipient/place-of-supply snapshots | Partial; browser UX and full historical state context need acceptance |
| DB-P05 | No floating-point financial arithmetic; explicit rounding | `packages/domain/src/money.ts` rational BigInt arithmetic and explicit rounding | Automated evidence exists; complete call-site audit pending |
| DB-P06 | Stable internal IDs distinct from human-readable invoice numbers | Entity IDs and number-series/document number fields | Implemented foundation |
| DB-P07 | Schema version known before domain access | SQLite migration metadata/runner; IndexedDB database version 6 | Implemented foundation; upgrade acceptance pending |

## 6. Known source/document conflicts discovered in this trace

1. **Backup schema drift:** PRD V1.1 and Database Design previously described ten stores/schema v5. Source code currently defines eleven stores/schema v6 and an exact schema-v5 compatibility conversion. The PRD and database design were corrected on 7 December 2026. Verify docs 34, 36, 37 and all other backup references before baseline freeze.
2. **Physical schema mismatch:** docs/04 describes conceptual entities such as `payment`, `district`, `app_setting`, `business_setting` and `audit_event`; current adapter inventories do not establish a one-to-one physical implementation for all of them. They must not be represented as live tables without evidence.
3. **Payment model evolution:** the original single `payment` entity is superseded by receipts, allocation events and adjustment events. Preserve this distinction in the canonical schema documentation.
4. **Acceptance gap:** automated tests and code are not evidence of real-browser acceptance. Owner-observed PDF download/share failure and uninspected print output remain open defects/gates.

## 7. Remaining trace work

This document is deliberately not marked complete. Continue the trace across the remaining authoritative and historical specifications, including:

- Original PRD and product vision (docs 01–02)
- Architecture and deployment (docs 03, 07, 09, 11, 33, 35, 37)
- GST specification and supported-scenarios review (docs 05, 13, GST review)
- Invoice-template system (doc 06 and template implementation plans)
- Roadmap, domain contracts and implementation milestones (docs 08, 12–30, 32)
- Acceptance runbook and implementation status (docs 34, 38)
- Backup/recovery and update/distribution specifications (docs 36–37)

For every requirement, add exact implementation paths, exact automated test case names or test-file references, owner/manual evidence and a disposition. Only after all source documents are reconciled and conflicts closed may this matrix be marked complete and the documentation baseline frozen.
