# Requirement-to-code traceability matrix

**Document ID:** TRACE-001  
**Version:** 1.0  
**Status:** Frozen requirement-and-evidence baseline v1.0; product, acceptance and release gaps remain open  
**Started:** 7 December 2026  
**Scope:** Working requirement-to-code, automated-test and manual-evidence trace across repository documentation 01–40 and current implementation  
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
| PRD-P01 | Local-first routine billing and saved-record access | Browser IndexedDB adapter: `packages/web/src/indexed-db.js` (`openFledgeDatabase`, `createBrowserRepositories`, `transact`); SQLite adapter: `packages/persistence/src/connection.ts` (`DatabaseSync`, foreign keys and read-snapshot helper) | `packages/web/src/indexed-db.test.js` (reopen/persistence, upgrade, storage failures); `packages/persistence/src/migrate.test.ts`; business/customer/product/document repository tests listed in sections 38, 41 and 42 | Owner used hosted browser workspace; offline persistence/reopen not accepted | Implemented foundation / manual pending |
| PRD-P02 | Device-local default dates; saved document date governs output and financial year | `packages/web/src/local-date.js`; `packages/application/src/document.ts`; SQLite/browser document finalization and financial-year helpers | `packages/web/src/local-date.test.js`; `packages/domain/src/billing.test.ts`; `packages/application/src/document.test.ts`; `packages/persistence/src/document.test.ts`; `packages/web/src/indexed-db.test.js` | Date/FY boundary browser acceptance pending | Implemented / automated evidence; manual pending |
| PRD-P03 | Financial logic belongs in domain/application, not presentation | Money/GST/billing rules in `packages/domain/src/money.ts`, `gst.ts`, `billing.ts`; orchestration in `packages/application/src/document.ts`; browser-safe entry `packages/application/src/browser.ts` | `packages/domain/src/money.test.ts`; `billing.test.ts`; `gst.test.ts`; `packages/application/src/document.test.ts`; browser bundle contract and build checks in `packages/web`/CI | Browser journey pending; architecture boundary source audit recorded in docs/29 and docs/38 | Implemented architecture boundary; full runtime acceptance pending |
| PRD-P04 | Finalized financial documents preserve original values/snapshots | `packages/application/src/document.ts`; `packages/persistence/src/document.ts`; browser document persistence in `packages/web/src/indexed-db.js`; migrations 6 and 12–17 | `packages/application/src/document.test.ts`; `packages/persistence/src/document.test.ts`; `packages/web/src/indexed-db.test.js`; `packages/domain/src/preview.test.ts` | Owner finalized a synthetic invoice; historical mutation/reload/output acceptance not complete | Implemented / automated evidence; manual pending; SQLite logo snapshot gap recorded |
| PRD-P05 | Backup and synchronization are distinct, opt-in capabilities | Encrypted export/restore in `packages/web/src/backup.js` and `BackupRecovery.jsx`; no cloud-sync adapter/service in current baseline | `packages/web/src/backup.test.js` (round trip, clean-profile restore, tamper, wrong passphrase, unsupported schema, rollback); no sync tests because sync is deferred | Real-browser backup/restore acceptance pending | Backup implemented / automated evidence; cloud sync deferred |
| PRD-P06 | GST is sourced/versioned/testable/reviewed; settings cannot override legal treatment | `packages/domain/src/gst.ts`; `packages/persistence/src/gst.ts`; explicit place-of-supply and user-entered saved rates; constrained scenario register | `packages/domain/src/gst.test.ts`; `packages/domain/src/billing.test.ts`; `packages/persistence/src/document.test.ts`; `packages/web/src/indexed-db.test.js`; scenario review in `docs/gst-supported-scenarios-review.md` | Owner reported GSTIN rejection and place-of-supply discoverability difficulty; exact rejected value/message not retained; qualified practitioner evidence incomplete | Partial / constrained; compliance sign-off open |
| PRD-P07 | Versioned migrations and recoverable updates | `packages/persistence/src/migrate.ts`; SQLite migrations 1–17; IndexedDB schema version 6; PWA update path | `packages/persistence/src/migrate.test.ts`; `packages/web/src/indexed-db.test.js`; `packages/web/src/backup.test.js`; `packages/web/src/pwa-updates.test.js`; `packages/web/src/service-worker.test.js` | Real-user DB upgrade/recovery and platform update acceptance pending | Implemented foundation / manual pending |
| PRD-P08 | Feature completion requires full user journey and acceptance | PRD acceptance journey; `docs/34-v1-acceptance-runbook.md`; `docs/38-current-implementation-status.md` | Package-level automated suites exist; no single complete end-to-end acceptance test covers setup through offline recovery and output | Full journey remains incomplete; PDF download/share failure observed by owner | Not accepted / release gate open |

## 3. PRD V1 required capability trace

| ID | Capability | Implementation evidence | Test evidence | Manual evidence | Classification |
|---|---|---|---|---|---|
| PRD-C01 | Business profile setup, State/UT, GST and invoice preferences/payment details | `packages/domain/src/business-profile.ts`; `packages/persistence/src/business.ts`; browser business repository in `packages/web/src/indexed-db.js`; setup/settings UI in `packages/web/src/App.jsx` | `packages/domain/src/business-profile.test.ts`; `packages/persistence/src/business.test.ts`; `packages/web/src/App.test.jsx`; `packages/web/src/indexed-db.test.js` | Owner created/edited a sample business; full validation/reload/scoping acceptance pending. Payment QR generation/image support is not evidenced | Implemented foundation / manual pending |
| PRD-C02 | Seven optional sector presets and matching templates | `packages/domain/src/business-profile.ts`, `packages/domain/src/template.ts`; browser setup in `packages/web/src/App.jsx`; sector template selection in `packages/web/src/DocumentDirectory.jsx` | `packages/web/src/App.test.jsx` (seven sector options); `packages/web/src/DocumentDirectory.test.jsx` (sector template matching and generic fallback); `packages/domain/src/template.test.ts` (document-type defaults and protected fields) | Sector/template journey not fully accepted in a real browser | Implemented foundation / manual pending |
| PRD-C03 | Customer CRUD and business ownership | `packages/domain/src/customer.ts`; `packages/persistence/src/customer.ts`; browser customer store in `packages/web/src/indexed-db.js`; UI `packages/web/src/CustomerDirectory.jsx` | `packages/domain/src/customer.test.ts`; `packages/persistence/src/customer.test.ts`; `packages/web/src/indexed-db.test.js`; `packages/web/src/CustomerDirectory.test.jsx` | Owner created a sample customer; full browser CRUD/reload/business-scoping acceptance pending | Implemented foundation / manual pending |
| PRD-C04 | Products/services, HSN/SAC, units, price, discount and saved rates | `packages/domain/src/product.ts`; `packages/persistence/src/product.ts`; browser products and `savedGstRates` in `packages/web/src/indexed-db.js`; UI `packages/web/src/ProductDirectory.jsx` | `packages/domain/src/product.test.ts`; `packages/persistence/src/product.test.ts`; `packages/web/src/indexed-db.test.js`; `packages/web/src/ProductDirectory.test.jsx` | Owner entered saved GST rates and a product; edit/inactive/reload acceptance pending. No statutory HSN/SAC catalogue is implemented | Implemented foundation / manual pending; statutory classification not implemented |
| PRD-C05 | Tax invoice, non-GST invoice, Bill of Supply, quotation and receipt workflows | `packages/domain/src/billing.ts` document types; browser choices in `packages/web/src/DocumentDirectory.jsx`; payment receipt workflow in `packages/application/src/customer-receipt.ts` and `packages/web/src/PaymentsDirectory.jsx`; receipt rendering/export in `packages/application/src/customer-receipt-export.ts` and `customer-receipt-pdf.ts` | `packages/domain/src/billing.test.ts`; `packages/application/src/document.test.ts`; `packages/persistence/src/document.test.ts`; `packages/persistence/src/customer-receipt.test.ts`; `packages/application/src/customer-receipt-pdf.test.ts`; `packages/web/src/PaymentsDirectory.test.jsx` | Four document choices are present in the browser; ordinary payment receipt event exists, but browser receipt print/PDF UI wiring is not identified | Partial: four document choices; receipt output UI not proven |
| PRD-C06 | Draft/edit/validation/finalize/retrieve/cancel | `packages/application/src/document.ts`; `packages/persistence/src/document.ts`; browser document repository in `packages/web/src/indexed-db.js`; UI `packages/web/src/DocumentDirectory.jsx` | `packages/application/src/document.test.ts`; `packages/persistence/src/document.test.ts`; `packages/web/src/indexed-db.test.js`; `packages/web/src/DocumentDirectory.test.jsx` | Owner created/finalized a synthetic invoice; full draft/reopen/edit/cancel browser lifecycle pending | Implemented / automated evidence; manual pending |
| PRD-C07 | Invoice numbering and financial-year uniqueness | Number-series logic in `packages/application/src/document.ts`; SQLite `packages/persistence/src/document.ts`; browser number series in `packages/web/src/indexed-db.js` | `packages/domain/src/billing.test.ts`; `packages/application/src/document.test.ts`; `packages/persistence/src/document.test.ts`; `packages/web/src/indexed-db.test.js` | Financial-year boundary and retry/concurrency acceptance pending | Implemented / automated evidence; manual pending |
| PRD-C08 | Supported GST calculation and display | `packages/domain/src/gst.ts`; `packages/application/src/document.ts`; SQLite tax snapshots in `packages/persistence/src/document.ts`; browser GST fields and calculations in document workflow | `packages/domain/src/gst.test.ts`; `packages/domain/src/billing.test.ts`; `packages/application/src/document.test.ts`; `packages/persistence/src/document.test.ts`; `packages/web/src/indexed-db.test.js`; `packages/web/src/DocumentDirectory.test.jsx` | Owner observed GST amount/total; reported difficulty locating place-of-supply selection in hosted session, while source inspection finds it in document workflow | Partial / constrained: explicit-input scenarios only; legal determinations and practitioner sign-off open |
| PRD-C09 | Built-in templates and approved customization | `packages/domain/src/template.ts`; `packages/persistence/src/template.ts`; browser `templates` store in `packages/web/src/indexed-db.js`; UI `packages/web/src/TemplateDirectory.jsx`; preview `packages/application/src/preview.ts` | `packages/domain/src/template.test.ts`; `packages/persistence/src/template.test.ts`; `packages/application/src/template.test.ts`; `packages/domain/src/preview.test.ts`; `packages/web/src/indexed-db.test.js` | Realistic template output and historical rendering acceptance pending; arbitrary page/layout controls are not implemented | Implemented foundation / manual pending |
| PRD-C10 | Deterministic preview/PDF/print/share | `packages/application/src/preview.ts`; `packages/domain/src/preview.ts` and `print.ts`; `packages/application/src/pdf.ts`; browser output `packages/web/src/IssuedDocumentOutput.jsx` | `packages/domain/src/preview.test.ts`; `packages/application/src/pdf.test.ts`; `packages/persistence/src/document.test.ts`; `packages/web/src/IssuedDocumentOutput.test.jsx` | Preview appeared linear/text-like; PDF download/share both failed with module-fetch error; print dialog opened but output was not inspected | Partial / high-priority output defect unresolved |
| PRD-C11 | Receipts, advances, partial/multiple payments, allocations, refunds and reversals | `packages/application/src/customer-receipt.ts`, `allocation.ts`, `payment-adjustment.ts`; SQLite payment repositories; browser `customerReceipts`, `paymentAllocationEvents`, `paymentAdjustmentEvents` in `packages/web/src/indexed-db.js`; UI `packages/web/src/PaymentsDirectory.jsx` | `packages/persistence/src/customer-receipt.test.ts`; `allocation.test.ts`; `payment-adjustment.test.ts`; `packages/web/src/indexed-db.test.js`; `packages/web/src/PaymentsDirectory.test.jsx` | Manual financial-invariant, retry/reload and receipt-output acceptance pending; statutory GST voucher classification is outside current implementation | Implemented foundation / manual pending; statutory voucher scope constrained |
| PRD-C12 | Derived balances/payment status separate from document lifecycle | `packages/application/src/customer-payment-activity.ts`; SQLite and IndexedDB activity snapshot readers; UI `packages/web/src/PaymentsDirectory.jsx` | `packages/application/src/customer-payment-activity.test.ts`; `packages/persistence/src/customer-payment-activity.test.ts`; `packages/web/src/indexed-db.test.js`; document status contract tests not present | UI balance scenarios pending; `DocumentStatus`/SQLite CHECK still permit legacy `partial` and `paid` values | Implemented payment read model; lifecycle contract mismatch remains |
| PRD-C13 | Offline billing after successful initial online load/cache | PWA manifest and Vite PWA configuration; `packages/web/public/sw.js`; local records in `packages/web/src/indexed-db.js` | `packages/web/src/service-worker.test.js`; `packages/web/src/pwa-updates.test.js`; `packages/web/src/indexed-db.test.js` | Offline install/startup/billing after successful online caching has not been accepted on real browsers/devices | Implemented foundation / manual pending |
| PRD-C14 | Backup, restore and recovery | `packages/web/src/backup.js`; `packages/web/src/BackupRecovery.jsx`; IndexedDB schema v6 / eleven stores; AES-GCM-256 and PBKDF2; exact schema-v5 legacy conversion | `packages/web/src/backup.test.js` covers all-store round trip, clean-profile restore, fresh salt/IV, warnings, wrong passphrase/tampering, unsupported schemas, malformed/mixed-business records and transaction rollback | Real-browser clean-profile restore and recovery acceptance pending | Implemented / automated evidence; manual pending |
| PRD-C15 | Safe application update checks and release handling | `packages/web/src/pwa-updates.js`; `packages/web/src/ApplicationUpdates.jsx`; `packages/web/public/sw.js`; Vite-generated release metadata | `packages/web/src/pwa-updates.test.js`; `packages/web/src/service-worker.test.js`; browser build CI step | Platform install/update/recovery acceptance pending; release manifest remains `0.0.0-dev` | Implemented update foundation / production release gates open |
| PRD-C16 | User-facing errors, data-safety guidance and documentation | Storage/transaction error handling in `packages/web/src/indexed-db.js`; backup validation and recovery UI in `packages/web/src/backup.js` and `BackupRecovery.jsx`; user guidance docs 33, 34, 36, 38 | `packages/web/src/indexed-db.test.js`; `packages/web/src/backup.test.js`; `packages/application/src/errors.test.ts`; `packages/web/src/App.test.jsx` | User comprehension of storage eviction, backup replacement and passphrase-loss guidance not tested; owner observed GSTIN validation/discoverability issues | Partial / verification and usability acceptance pending |

## 4. Database Design V1.0 logical entity crosswalk

The original database design is a logical model, not a physical schema shared identically by SQLite and IndexedDB. This crosswalk records whether a concept is represented in each adapter. The field-level crosswalk is recorded in section 21 and the migration-to-code/test index in section 42; physical differences and confirmed omissions are explicitly classified.

| Logical entity in docs/04 | SQLite evidence | Browser IndexedDB evidence | Current note |
|---|---|---|---|
| business | `packages/persistence/src/business.ts`: `readBusiness`, `insertBusiness`, `updateBusiness`; `business` columns include identity, names, address, state, PIN, GST registration/GSTIN, type, phone/email, logo reference and timestamps | `packages/web/src/indexed-db.js`: `businessRepository.get/save` stores the complete `StoredBusiness` record in `business` | Core profile fields map. SQLite stores payment details and invoice preferences in `business_setting`; IndexedDB stores them as properties on the business record. Single-business invariant is enforced. |
| state_ut | State/UT domain master and migration references | State/UT values are domain constants; no separate IndexedDB store | Reference data, not a browser master store |
| district | No dedicated district table confirmed in current migration inventory | No district store | Not evidenced as implemented; check if district fields are represented as free text/omitted |
| customer | `packages/persistence/src/customer.ts`: `toStoredCustomer`, `write`, `list/get`; fields include business ownership, name/contact/GST registration, billing/shipping address, state, PIN, notes, credit days, active and timestamps | `packages/web/src/indexed-db.js`: `customerRepository` and `writeCustomer`; full customer records in `customers`, scoped by `businessId` | Core fields map. SQLite migration 15 adds `credit_days`; legacy rows default to zero. No district field in either adapter. |
| product_service | `packages/persistence/src/product.ts`: `writeProduct`, `toStoredProduct`; columns cover type/name/code/description/HSN-SAC/unit/price/discount/tax category/saved rate/tax-inclusive/active/timestamps | `packages/web/src/indexed-db.js`: `writeProduct` and `productRepository`; records in `products` | Core product fields map. Saved rate ownership and taxable/non-taxable constraints are validated. No statutory HSN/SAC catalogue. |
| tax_rate | Saved/user GST rate and tax category persistence; statutory GST rules are separate | `savedGstRates` store | Logical entity split: saved user rates are not statutory rule catalogue |
| gst_rule_version | Migration v6 `gst_rule_version`, UTGST territory mapping | Domain GST rule versions; no separate IndexedDB rule store | Implemented reference rules in code; browser does not persist a separate rule table |
| document | Document migration/repository and later migrations | `documents` store | Implemented concept; physical schemas differ |
| document_item | Child table and document repository | Nested document record structure | Implemented concept; physical representation differs |
| document_tax | `packages/persistence/src/document.ts`: `document_tax` child rows written/read with tax type, rate, taxable amount, amount, jurisdiction, rule and item/charge/reverse-charge linkage | Nested `taxes` array in the `documents` aggregate written/read by browser document repository | Tax snapshot concept maps across normalized SQLite child rows and nested browser aggregate. Exact individual property parity remains part of serializer close-out. |
| document_charge | Charge table and document repository | Charge data in browser document records | Implemented concept |
| payment | Replaced/expanded by customer receipt and event-based payment model | `customerReceipts`, `paymentAllocationEvents`, `paymentAdjustmentEvents` | Original single payment table is superseded by event model |
| number_series | Number-series table/repository | `numberSeries` store | Implemented concept |
| invoice_template | Template schema/repository | `templates` store | Implemented concept; richer revision/section model |
| template_section | `packages/persistence/src/template.ts`: `template_section`, `template_field`, revision read/write helpers | `packages/web/src/indexed-db.js`: template repository stores template configuration, sections, fields and revisions in `templates` records | Concept represented in both adapters with different physical shape; named template tests cover protected fields, revisions and persistence. |
| app_setting | No dedicated implementation confirmed | No dedicated store | Not evidenced; verify whether unused/out of scope |
| business_setting | `packages/persistence/src/business.ts`: `replaceSettings` stores `payment_details` and `invoice_preferences` as key/value rows; `readBusiness` maps them to `StoredBusiness` | No separate store. `businessRepository.get/save` stores `paymentDetails` and `invoicePreferences` directly on the `business` record | Logical settings concept is represented in both adapters, but physical layout differs. |
| audit_event | No general audit-event table confirmed | No general audit-event store | Not evidenced; likely not implemented |
| Future entities (branch/user/role/sync/e-invoice/e-waybill/credit/debit/inventory/ledger/reconciliation) | No current implementation claimed | No current implementation claimed | Future-only/non-goals unless separately approved |

## 5. Database design principles trace

| ID | Principle | Evidence | Classification |
|---|---|---|---|
| DB-P01 | Normalized entities, snapshots, version references, controlled migrations | SQLite migration history 1–17; IndexedDB v6; separate adapters; entity/property and migration index in sections 21 and 42 | Implemented foundation; physical schemas intentionally differ; real-user migration/upgrade acceptance pending |
| DB-P02 | Finalized document snapshots protect historical invoices | `packages/application/src/document.ts`; `packages/persistence/src/document.ts`; browser `writeDocument` in `packages/web/src/indexed-db.js`; migrations 6, 12–17 | `packages/persistence/src/document.test.ts`; `packages/application/src/document.test.ts`; `packages/web/src/indexed-db.test.js`; `packages/application/src/pdf.test.ts` | Snapshot paths are mapped; SQLite logoReferenceSnapshot omission remains a confirmed defect |
| DB-P03 | Saved product rate distinct from statutory GST rule version | Saved GST rate store vs `gst_rule_version` and domain rule catalogue | Implemented concept |
| DB-P04 | State/UT IDs and historical jurisdiction context | State references and document supplier/recipient/place-of-supply snapshots | Partial; browser UX and full historical state context need acceptance |
| DB-P05 | No floating-point financial arithmetic; explicit rounding | `packages/domain/src/money.ts` rational BigInt arithmetic and explicit rounding | `packages/domain/src/money.test.ts`; `packages/domain/src/billing.test.ts`; `packages/domain/src/gst.test.ts`; document and PDF tests listed in sections 7, 23 and 31 | Automated arithmetic evidence mapped; complete runtime call-site audit belongs to Phase 2 code verification |
| DB-P06 | Stable internal IDs distinct from human-readable invoice numbers | Entity IDs and number-series/document number fields | Implemented foundation |
| DB-P07 | Schema version known before domain access | SQLite migration metadata/runner; IndexedDB database version 6 | Implemented foundation; upgrade acceptance pending |

## 6. Known source/document conflicts discovered in this trace

1. **Backup schema drift (reconciled):** Earlier PRD/design statements describing ten stores/schema v5 were superseded. Current source and docs 34, 36, 37, 38 and 04 record eleven stores/schema v6 and the narrow exact schema-v5 compatibility conversion. Final baseline link/consistency scan is recorded in §48; task 5 requires validation against the exact frozen commit.
2. **Logical versus physical schema (classified):** docs/04 is a conceptual model. The current crosswalk in sections 21 and 42 identifies `district`, `app_setting` and general `audit_event` as absent; `business_setting` is SQLite key/value storage while IndexedDB embeds profile settings; and the original `payment` concept is replaced by receipt/allocation/adjustment events. These are documented model differences, not unverified live tables.
3. **Payment model evolution (reconciled):** the original single `payment` entity is superseded by customer receipts, allocation events and adjustment events. This distinction is recorded in docs/04 and sections 21 and 42.
4. **Acceptance gap (open):** automated tests and code are not evidence of real-browser acceptance. Owner-observed PDF download/share failure and uninspected print output remain open defects/gates.


## 7. Deeper automated-test trace: GST, documents, IndexedDB and backup

The following are exact test names read from the current test files. They are stronger evidence than a general statement that tests exist, but they still do not replace practitioner review or real-browser acceptance.

### GST calculation tests — packages/domain/src/gst.test.ts

- uses the 1 July 2017 structure and rejects the day before
- keeps the active UTGST jurisdiction set and statutory source traceable
- refuses overlapping active rules
- charges CGST and SGST for an intra-state supply in Kerala
- charges IGST when the place of supply differs, even if the customer is in the supplier state
- does not change the split for an unregistered recipient when the locations match
- uses UTGST in Chandigarh and SGST in Delhi
- rejects the inactive former Daman and Diu code as place of supply
- keeps the same components for goods and services when place of supply is explicit
- rounds each intra-state component to paise and does not hide the one-paise IGST difference
- extracts inclusive tax without adding it again
- taxes the discounted value and keeps a saved-rate mismatch visible
- sums more than one rate and taxes a taxable charge
- separates exempt, nil-rated and non-GST amounts
- shows reverse-charge tax without adding it to the amount payable
- rejects cess, a missing place of supply, and an unregistered tax invoice
- keeps a non-GST invoice and a bill of supply free of tax rows

**Interpretation:** Tests prove the explicitly supplied rate/place-of-supply calculation paths listed above. They do not prove legal place-of-supply determination, HSN/SAC rate classification, reverse-charge eligibility, cess calculation, exports/imports/SEZ or all transaction-specific GST rules. The GST review's limitations remain authoritative.

### Billing and document tests

packages/domain/src/billing.test.ts:
- labels the Indian financial year from April
- rounds a line net to paise from the unrounded quantity and rate
- extracts an inclusive taxable value without adding tax again
- keeps a bill of supply out of GST pricing
- pads the sequence inside the financial year

packages/application/src/document.test.ts:
- waits for a delayed document read before resolving
- propagates document repository read failures
- selects a document-type-compatible template when changing a draft type

packages/persistence/src/document.test.ts:
- requires a business and a customer before a draft can be saved
- saves a draft from source values and leaves the number unassigned
- snapshots promotional offer details without changing invoice totals
- recalculates a draft and keeps the previous draft when a line is rejected
- assigns the next number only when a draft is finalized
- starts a series at a chosen number and refuses to move backward after issue
- stores IGST when the place of supply is in another state
- stores UTGST for an intra-Union Territory supply in Chandigarh
- keeps a finalized tax snapshot when a later rule version becomes effective
- saves a local PDF and print sheet without changing the issued invoice
- snapshots payment details and default invoice notes for historical documents
- leaves an already finalized M4 document untaxed

### Browser persistence tests — packages/web/src/indexed-db.test.js

Named coverage includes:
- persistence across database reopen for business/customer, products/rates, templates and drafts;
- idempotent receipts, allocations, refunds, reversals and snapshots;
- one-snapshot customer payment activity;
- concurrent allocation serialization and distinct concurrent invoice numbers;
- atomic document finalization and no number consumption after failed product revalidation;
- draft cancellation and immutable history;
- product/rate activation and business-scoping checks;
- actionable quota/unavailable-IndexedDB errors;
- version-change connection closure and preservation of records;
- upgrades from schema v1 to v6 and v4 to current stores;
- blocked upgrade handling;
- additional taxable charges.

### Backup tests — packages/web/src/backup.test.js

Exact named coverage:
- round-trips every business-owned IndexedDB store in the encrypted backup
- restores a financial workspace into a clean profile with counts and balances preserved
- uses fresh random salt and IV for each export
- shows encryption, data-sensitivity and replacement warnings in the recovery flow
- rejects a wrong passphrase and tampering without changing any live records
- rejects unsupported formats and schemas before replacing records
- rejects malformed or mixed-business records before mutating any store
- rolls back all queued store clears if the atomic replacement transaction fails

### PDF test evidence — packages/application/src/pdf.test.ts

- draws the stored total on A4 and continues onto another page
- wraps unbroken descriptions across lines and pages without dropping text
- rejects invalid saved document dates instead of substituting a date

The PDF test file is not the only PDF evidence source; persistence tests also verify historical snapshots and PDF/print-sheet generation. The owner's hosted browser PDF download/share module-loading failure remains a separate unresolved runtime defect.

## 8. Architecture and platform trace

| ID | Requirement / decision | Source and implementation evidence | Current classification |
|---|---|---|---|
| ARCH-01 | Preserve platform-independent domain/application logic | packages/domain, packages/application; browser-safe entry; async repository contracts in docs 22–29 | Implemented architecture foundation; adapter parity still requires trace |
| ARCH-02 | Preserve SQLite while adding browser IndexedDB | packages/persistence SQLite path; packages/web/src/indexed-db.js; docs 37 | Implemented; no one-to-one physical schema assumption |
| ARCH-03 | Keep GST calculations out of UI | Domain GST engine and application document use case; GST tests above | Implemented in inspected paths; full UI boundary audit remains |
| ARCH-04 | Versioned SQLite migrations | packages/persistence/src/migrations.ts versions 1–17; migrate.ts validates sequential history and wraps each migration transactionally | Implemented / source evidence; full migration-to-domain-field crosswalk pending |
| ARCH-05 | PWA-only V1; desktop packaging deferred | Decisions in docs 07, 11, 31, 33, 34 and 37 | Reconciled product decision |
| ARCH-06 | Offline only after successful online load and required assets cached | packages/web/public/sw.js, Vite PWA configuration and docs 33 | Implemented shell behaviour; real browser/device acceptance pending |
| ARCH-07 | Local browser records remain in IndexedDB; no cloud sync/backup | No cloud-sync adapter or account recovery in current baseline; encrypted file backup in docs 36 | Cloud services deferred; browser data durability acceptance pending |
| ARCH-08 | Release integrity and update compatibility | Release manifest, generated SHA-256 artifact hashes and update validation in docs 33 | Partial; manifest unsigned, production hosting/signing ownership unresolved |

## 9. GST specification trace and legal boundary

| Requirement in docs/05 | Current implementation evidence | Automated evidence | Classification |
|---|---|---|---|
| Official-source hierarchy and source/effective-date retention | GST_RULE_VERSIONS in domain and SQLite gst_rule_version; one seeded structure is recorded in GST review | GST rule date/overlap/source test | Partial: current source basis is not an exhaustive updated statutory catalogue |
| Rule 46 invoice particulars | Document snapshots and canonical render fields exist | Preview/PDF/persistence tests cover selected fields | Partial: complete Rule 46 checklist and practitioner approval not evidenced |
| Consecutive FY numbering | Number series keyed by business/document type/FY | billing and persistence numbering tests | Implemented calculation/storage foundation; manual acceptance pending |
| Legally determine supply type/place of supply | Engine consumes explicitly selected place of supply; does not derive statutory place from transaction facts | Tests verify component split for explicit input only | Not implemented / constrained |
| CGST/SGST/UTGST/IGST components | Domain GST engine uses supplier jurisdiction and explicit place of supply | Kerala, Chandigarh, Delhi, IGST and rounding tests listed above | Implemented for supported explicit-input scenarios |
| Versioned statutory rates/classification | User-saved GST rates are configuration; HSN/SAC catalogue lookup is absent | Saved-rate mismatch and tax calculation tests | Partial; automated HSN/SAC rate classification not implemented |
| Inclusive/exclusive pricing and rounding | Exact money/domain GST calculation | Inclusive/exclusive and paise rounding tests | Implemented / automated evidence |
| Exempt/nil-rated categories | Explicit tax categories in domain/document model | GST category test listed above | Implemented for tested categories |
| Bill of Supply distinct from tax invoice | Document type and GST validation path | Bill of Supply tests listed above | Implemented foundation; browser document-type availability requires manual reconciliation |
| Reverse charge | Explicit boolean flag only; no eligibility engine | Test covers presentation/payable treatment and rejection boundaries | Partial / no legal applicability determination |
| Cess | Rejected, not calculated | Test explicitly rejects cess | Not implemented; safely constrained |
| Historical GST integrity | Rule version and tax snapshots persisted | Historical tax snapshot test | Implemented / automated evidence |
| Rule updates must not rewrite finalized documents | Snapshot-oriented document finalization and read/render paths | Historical rule-version test | Implemented / automated evidence |

## 10. Reconciliation corrections completed during this trace

The following backup-schema references were found to be stale and corrected in the current branch:

- docs/04-database-design.md: current schema v6 / eleven stores and narrow v5 legacy conversion.
- docs/30-w2-indexeddb-foundation-and-local-setup.md: supersession note corrected to current eleven-store inventory and schema v6.
- docs/31-product-completion-prd-v1.1.md: baseline table and M9 status corrected to current schema v6 / eleven stores.
- README.md: current backup statement corrected and this traceability matrix indexed.
- docs/36-m9-backup-recovery.md, docs/37-architecture-evolution.md, docs/34-v1-acceptance-runbook.md and docs/38-current-implementation-status.md were directly inspected and found to describe schema v6 / eleven stores with the narrow schema-v5 conversion.

This closes the identified schema-version documentation conflict. It does not mean all documentation conflicts or the full trace are complete.


## 11. Payments, receipts and adjustment scope clarification

The payment specifications were checked against docs 12 and 14–20 and the current browser/application paths:

| Requirement | Current implementation | Evidence boundary / classification |
|---|---|---|
| Record ordinary customer receipts and advances | Application workflow plus SQLite and IndexedDB persistence; Payments screen exposes record receipt | Implemented foundation; manual workflow acceptance pending |
| Allocate/release receipts against invoices | Event-based application and persistence commands; browser Payments screen actions | Implemented with automated financial-invariant coverage; manual acceptance pending |
| Refunds and reversals | Append-only payment adjustment events; browser Payments screen actions | Implemented as money events; statutory refund voucher is explicitly out of scope |
| Receipt-time identity snapshot | Migration 12 and browser receipt snapshot | Implemented; snapshot immutability is tested |
| Ordinary payment receipt rendering | Application render/print-lines and PDF export APIs | Application-layer capability only; no customer-facing browser print/PDF controls identified |
| Customer payment activity | Consistent snapshot/read model integrated into browser Payments screen | Implemented view; no separate downloadable customer statement/PDF/email/WhatsApp |
| Statutory receipt/refund vouchers | No statutory voucher classification/numbering/rendering workflow | Not implemented; qualified practitioner and product approval gate |
| Credit/debit notes | Design proposal in docs/16 only; no note schema, tax logic or workflow authorized | Not implemented; owner/accountant and practitioner decisions required |

**Product-scope conflict to resolve before freezing:** Original PRD V1 (docs/02, §21–22) describes linked credit/debit-note support as a product capability. The current M8 design record (docs/12, §16) and dedicated design proposal (docs/16) explicitly say the note workflow is design-only and no implementation is authorized until owner/accounting decisions and qualified practitioner review are complete. Product Completion PRD V1.1 lists automatic statutory treatment of credit/debit notes as a non-goal, but does not unambiguously state whether a purely commercial note workflow is in or out of V1. This requires an explicit product-owner decision. Do not implement or claim it by inference.

**Receipt terminology:** Keep an ordinary commercial payment acknowledgement distinct from a statutory GST receipt voucher. The existence of a domain document type named receipt does not prove the browser has a receipt document workflow.


## 12. Domain and repository-contract document trace

| Source document | Contract / intended invariant | Current code and test evidence | Disposition |
|---|---|---|---|
| docs/12 M8 payments design | Immutable payment events, advances, allocation/release, refunds/reversals, independent document/payment status | Application payment use cases; SQLite and IndexedDB receipt/allocation/adjustment stores; docs 15 and 20 | Event foundation delivered; statutory voucher/note scope remains gated |
| docs/13 M8-01 GST decision record | Separate actual money events from statutory receipt/refund vouchers; preserve issue dates and tax snapshots | GST engine and payment model; no statutory voucher engine | Research baseline only; practitioner evidence and owner decisions incomplete |
| docs/14 payment/advance domain | Idempotent receipt and allocation events; immutable invoice and payment history | Application/persistence payment modules; migration 9–12; browser tests | Core payment domain delivered; old implementation sequence explicitly marked historical |
| docs/15 refund/reversal implementation | Append-only refund/reversal, derived advance and allocation availability | payment-adjustment application/persistence; IndexedDB paymentAdjustmentEvents; tests | Implemented foundation; manual acceptance pending |
| docs/16 credit/debit-note design | Linked note model, numbering, balance effects and statutory gates | No note schema/workflow confirmed | Design proposal only; owner/accountant/practitioner decision required |
| docs/17 receipt-generation contract | Ordinary payment acknowledgement distinct from statutory receipt voucher | customer-receipt application module | Ordinary receipt render model exists; customer-facing browser export workflow not established |
| docs/18 receipt identity snapshots | Capture immutable business/customer identity at receipt time | migration 12 and receipt identitySnapshot; persistence tests | Implemented / automated evidence; legacy null snapshots intentionally remain unavailable |
| docs/19 receipt print/PDF | Read-only print/PDF from persisted receipt and immutable snapshot | application receipt export/PDF modules and persistence tests | Application layer only; no browser UI wiring identified; manual acceptance pending |
| docs/20 customer payment activity | Read-only chronological customer activity and derived summary from consistent snapshot | application activity read model; SQLite/IndexedDB adapters; PaymentsDirectory.jsx | Browser view integrated; separate formal downloadable statement not implemented |
| docs/22 W1 browser compatibility audit | Identify Node-only boundaries and async repository incompatibility before browser adapter | Browser-safe application entry and repository contract later delivered | Historical audit complete; superseded by W1H |
| docs/23 W1A async repository contract | Promise-based repositories and explicit atomicity boundaries | Application repository interfaces; SQLite async adapters; browser IndexedDB adapter | Implemented architecture contract; full operation-by-operation audit still pending |
| docs/24 W1C browser-safe entry | Curated browser entry; prevent Node built-ins/globals in web bundle | packages/application/src/browser.ts; Vite contract and bundle guard | Implemented; current web build validation evidence must be rerun on final baseline |
| docs/25 W1D product/rate repositories | Async product and saved-rate workflows with business ownership checks | product use cases, SQLite and IndexedDB repositories; indexed-db.test.js | Implemented; old “pnpm unavailable” note is historical |
| docs/26 W1E document repository | Async document operations; atomic finalization/numbering and snapshots | application/document.ts; SQLite/IndexedDB document repositories; document tests | Implemented; current browser manual lifecycle acceptance pending |
| docs/27 W1F template repository | Atomic template revisions/default selection and historical template snapshots | application/template.ts; SQLite/IndexedDB template repositories; template tests | Implemented; old pre-merge status is historical |
| docs/28 W1G payment repositories | Async receipt/allocation/adjustment and payment activity contracts | payment application/repository modules and browser-safe exports | Implemented and merged; full current validation evidence is tracked separately |
| docs/29 W1H final async audit | All application repository contracts async; no missing awaits; browser-safe dependency graph; consistent activity snapshot | Browser entry, Vite guard and async use cases; docs 29 records completed audit | Audit complete as of PR #44; does not prove real-browser product acceptance |

## 13. Remaining document-level conflicts and decisions

The following are classified as unresolved scope/evidence questions, not hidden contradictions. Resolved historical conflicts are recorded in section 6 and docs/39.

1. **Credit/debit notes:** docs/02 §21–22 describes linked credit/debit note capability. docs/12 §16 and docs/16 state no note schema or workflow is authorized yet. docs/31 does not unambiguously decide whether a commercial-only note workflow is part of V1. Product-owner decision required.
2. **Ordinary receipt output:** docs/17–19 define application-layer print/PDF, but docs/19 explicitly excludes UI wiring. Current browser Payments screen does not expose a complete customer-facing receipt print/PDF journey. Product Completion PRD language must not be read as proof this workflow is complete.
3. **Document type list:** domain DOCUMENT_TYPES includes tax_invoice, non_gst_invoice, bill_of_supply, quotation and receipt. Browser DocumentDirectory exposes four choices and intentionally handles ordinary receipts separately in Payments. This is a known difference, not a direct implementation contradiction, but PRD acceptance wording must distinguish receipt event output from invoice document types.
4. **Historical W1 status statements:** docs/22–28 contain implementation-time statements such as pending migrations or unavailable pnpm. They are historical snapshots; docs/29 and current docs/38 govern present implementation status. Do not interpret old “not implemented” paragraphs as current status without reading their later reconciliation notes.
5. **GST practitioner review:** several records say the owner reported a review, but the reviewer identity/qualification, checked source amendments, reviewed scenarios, findings and explicit approval are absent. This remains an evidence gap, not a claim that no review occurred.
6. **Business profile cardinality:** current browser IndexedDB enforces at most one business profile in a local installation. docs/34 records one-versus-multiple business profiles as an unresolved owner decision. This is a product-scope decision and acceptance constraint, not something to infer from the database.


## 14. Template, preview and PWA automated-test trace

### Template safety and historical rendering

packages/domain/src/template.test.ts:
- covers every family and gives each document type one default
- keeps the statutory parts visible
- rejects markup and a hidden protected field
- renames a safe label and hides an optional field
- allows business-specific labels for non-statutory billing fields
- allows business-specific item column labels while protecting GST headings
- rejects a hidden statutory field, a renamed statutory label, and a statutory alias

packages/persistence/src/template.test.ts:
- installs a default GST template without changing the invoice total
- exposes item column labels on existing templates and persists them in new revisions
- saves a label change as a new version and leaves an issued document on the old one
- stores custom field values on the document and leaves them when the template changes
- previews sample invoices without saving a document or a template edit
- renders an issued invoice from its saved template after the default changes

packages/domain/src/preview.test.ts:
- shows sample GST amounts under the template labels and marks itself as a preview
- renders an issued document from stored amounts and the saved field label

**Classification:** Template safety, revision immutability and selected historical rendering have automated evidence. The owner-observed browser preview remains visually deficient, so these tests do not establish acceptable invoice design/output.

### PWA update and release tests

packages/web/src/pwa-updates.test.js:
- registers the root-scoped application service worker
- reports unsupported browsers explicitly
- returns current when the installed release is latest
- marks a compatible verified release available before calling the browser update
- reports mandatory updates separately
- reports a failed update when the browser finds no new worker
- orders semantic pre-release versions correctly
- returns unavailable when release metadata has not been published
- surfaces failed metadata requests
- rejects missing release integrity metadata
- rejects an integrity mismatch without invoking service-worker update
- rejects malformed manifests and invalid distribution metadata
- detects approved platform and browser versions
- requires an integrity-verified release before applying a waiting worker
- reports an unverified waiting worker and supports cleanup
- keeps development and public release descriptors in sync

**Classification:** Update state/compatibility logic has automated tests. The manifest is unsigned, current release version is 0.0.0-dev, production hosting/signing ownership is unresolved, and no real browser/device installation/offline/update/recovery acceptance has been recorded.

### Hosting and deployment

docs/35 is a proposed Cloudflare Pages testing-host plan, not evidence of an actual deployment. docs/34 records historical Vercel status observations but no verified canonical URL or deployed commit. Therefore:
- Cloudflare project creation/connection is pending in the proposal.
- The actual public/test URL and deployed commit remain unverified.
- Hosting provider and operations ownership remain product-owner decisions.
- A successful hosting status must not be treated as app acceptance or production readiness.


## 15. Database schema observations from migration DDL

Direct inspection of migration DDL refined the logical-entity crosswalk:

- SQLite migration inventory is sequential through version 17. The migration runner validates version/name continuity and applies each migration in a transaction.
- SQLite has a dedicated business_setting table. The original logical design's district table is not present in the inspected migration inventory; neither business nor customer DDL currently establishes a district_id field. Do not imply district normalization is implemented.
- Customer DDL includes notes and State/UT references; later migration 15 adds customer credit-period data, which was not in the original docs/04 entity sketch.
- Product DDL includes a dedicated tax_category table and saved_gst_rate table. Product-to-rate ownership and category constraints are enforced in the repository/schema.
- Document DDL contains the original five document_type values, including receipt. This is a domain/database enum, not proof that all five are exposed in the browser UI.
- Document and line-item schemas have evolved beyond docs/04: supplier/recipient GST snapshots, reverse-charge metadata, exempt/non-GST/cess totals, rounding residual, calculation notes, document due date, party snapshots, promotional offers and tax rows were added through migrations.
- Template storage is richer than the original design sketch: invoice_template metadata plus template_section and template_field tables, with revision/version/default constraints.
- The original single payment entity is not the current payment model. SQLite uses customer_receipt, payment_allocation_event and payment_adjustment_event, plus receipt identity snapshots. The browser uses corresponding receipt/allocation/adjustment stores.
- app_setting and audit_event were not found in the inspected migration inventory. They remain conceptual/not evidenced, not implemented claims.
- Browser IndexedDB is not a table-for-table copy of SQLite. It has eleven stores and uses nested document records; schema parity must be expressed as domain contracts and field-level mapping, not identical physical DDL.

The crosswalk has been expanded to map the original docs/04 entities and the migration registry to principal writers/readers and named tests. The remaining close-out checks are to verify any omitted edge properties against the shared application contracts and to ensure each known mismatch is explicitly classified; absent concepts such as district, app_setting and general audit_event must remain marked not implemented.


## 16. Owner-observed manual evidence register

The following evidence comes from the project owner's prior hosted-workspace session and is not equivalent to a complete acceptance run:

| Test area | Owner observation | Evidence quality / next proof |
|---|---|---|
| Business/customer setup | Synthetic business and customer created; a GSTIN value the owner believed correctly formatted was rejected | Exact value/message/build SHA not retained. Reproduce with a clearly invalid test placeholder and a known-valid test fixture, record field-level validation output |
| GST configuration | User-added GST rates had to be predefined before selection | Record the exact rate workflow and verify reload/edit/inactive behaviour |
| Document type choices | Owner reported seeing only three options in the UI at that time | Current source lists four options in DocumentDirectory; re-test exact hosted commit and capture the visible choices |
| Place of supply | Owner could not locate an explicit selector | Source inspection finds placeOfSupplyStateId in the document form; test its visibility, selection, persistence and effect on totals in the actual hosted build |
| Invoice calculation | Synthetic invoice with quantity 2, unit rate ₹1,000 and 18% entered rate produced ₹360 tax and ₹2,360 total | Calculation observation only; not legal GST classification or statutory compliance proof |
| Invoice finalization | An invoice number was issued and business/customer snapshots were stored | Draft/reopen/finalize/cancel/immutability full journey remains pending |
| Preview | Narrow vertically stacked text; item values shown pipe-delimited | Output quality defect observed; visual redesign/acceptance required |
| PDF download/share | Both actions failed with dynamic import module-fetch error | Root cause unknown; browser console/network evidence and deployed artifact inspection required |
| Print | Native print dialog opened with A4 portrait | Actual page layout, multipage, fonts and totals not inspected |

Do not silently upgrade any row to Pass. The exact deployed URL and commit SHA for this owner session were not captured in the current evidence register.

## 17. Trace baseline scope and change control

This frozen version records the requirement/evidence trace for the repository checkpoint verified on 7 December 2026. It includes the following coverage:
- Source-document groups 01–40 and the GST supported-scenarios review.
- PRD V1.1 workstreams A0–M12 and explicit acceptance criteria.
- Original docs/04 entities, key BillingDocument properties, persistence adapters and test-file references.
- All 45 test files found in the repository tree, with named tests recorded for critical money, GST, document, template, payment, migration, backup, PWA, domain-validation and browser UI paths.
- Owner-observed hosted-session findings, kept separate from automated tests.
- Current GitHub issue/milestone status, including the PWA-only product-owner decision.
- A complete relative-Markdown-link scan across all 40 numbered docs and the GST scenario review, with zero broken relative links.
- Reconciliation updates to docs/04, 06, 13, 14, 18, 19, 30, 31, 32, 34, 38, 39 and README.

The trace records known gaps rather than treating them as passes. In particular, the SQLite logoReferenceSnapshot omission, legacy partial/paid document statuses, future-date policy, GST legal-determination limits, receipt export UI gap, PDF runtime defect and visual output issues remain explicitly open. Product-owner/practitioner decisions remain open or deferred in docs/39 and GitHub issue #59.

**Close-out rule:** This document is not yet the frozen baseline and does not authorize Phase 2. Complete the remaining requirement-to-code/test/manual-evidence mappings, reconcile contradictory status statements and linked specifications, and record the final repository commit plus successful CI run. Only then may Phase 1 be declared complete. Any subsequent code change, owner decision, new test evidence or manual acceptance result must update the relevant source document, docs/38 and this matrix under the change-control rule in docs/39.
## 18. QA and release workstream trace (PRD M11–M12)

| Workstream requirement | Evidence / current state | Classification |
|---|---|---|
| Unit tests for money, GST, numbering, lifecycle and payment projections | `packages/domain/src/money.test.ts`, `billing.test.ts`, `gst.test.ts`; `packages/application/src/document.test.ts`; `packages/persistence/src/document.test.ts`; payment activity, receipt, allocation and adjustment tests | Core calculation/projection assertions mapped; no claim of exhaustive statutory or full user-journey coverage |
| Application ownership, idempotency and error handling | Application commands and repository contracts across business, customer, product, document, receipt, allocation and adjustment workflows | `packages/application/src/document.test.ts`; `packages/persistence/src/business.test.ts`; `customer.test.ts`; `product.test.ts`; `document.test.ts`; `customer-receipt.test.ts`; `allocation.test.ts`; `payment-adjustment.test.ts`; browser `indexed-db.test.js` | Core ownership/idempotency paths mapped; exhaustive assertion-by-assertion coverage is not claimed |
| SQLite and IndexedDB transaction/migration/reload tests | `packages/persistence/src/migrate.test.ts`; `packages/persistence/src/document.test.ts`; `packages/web/src/indexed-db.test.js`; `packages/web/src/backup.test.js` | Automated transaction/upgrade/reopen/abort evidence exists; real-user DB migration acceptance remains absent |
| Full integration tests for setup through payment and output | No single test file exercises the complete setup-to-offline-recovery journey; relevant component tests are `App.test.jsx`, `CustomerDirectory.test.jsx`, `ProductDirectory.test.jsx`, `DocumentDirectory.test.jsx`, `PaymentsDirectory.test.jsx`, `IssuedDocumentOutput.test.jsx` | Not accepted / end-to-end integration test absent |
| GST compliance tests and practitioner approval | `packages/domain/src/gst.test.ts`, `billing.test.ts`; `packages/application/src/document.test.ts`; `packages/persistence/src/document.test.ts`; supported-scenarios review | Explicit-input calculations tested; legal determination and qualified practitioner approval evidence absent |
| Preview/PDF/print consistency and long content | `packages/domain/src/preview.test.ts`; `packages/application/src/pdf.test.ts`; `packages/persistence/src/document.test.ts`; `packages/web/src/IssuedDocumentOutput.test.jsx` | Structural/text/PDF cases tested; visual regression and successful hosted browser download/share acceptance absent |
| Offline startup, CRUD, billing and recovery | `packages/web/src/service-worker.test.js`, `pwa-updates.test.js`, `indexed-db.test.js` | Service-worker/cache/persistence logic tested; real-browser/device offline acceptance absent |
| Backup integrity/restore/corruption/compatibility | `packages/web/src/backup.test.js` | Eleven-store round trip, clean-profile restore, tamper/wrong passphrase, unsupported schema and transaction rollback tested; real-browser restore acceptance pending |
| Update integrity, compatibility and failed update recovery | `packages/web/src/pwa-updates.test.js`, `service-worker.test.js` | Manifest/hash/platform/schema/worker logic tested; no dedicated ApplicationUpdates UI test or real-platform acceptance |
| Authentication, authorization, session and admin security | Authentication, subscription and Admin Control Centre not implemented | Product-scope decision and security work open |
| Browser/device matrix | docs/33 defines Windows, Android, iOS/iPadOS and macOS targets | No platform test evidence recorded |
| Usability/first-run/error/recovery guidance | `packages/web/src/App.test.jsx`, `CustomerDirectory.test.jsx`, `ProductDirectory.test.jsx`, `DocumentDirectory.test.jsx`, `indexed-db.test.js`, `backup.test.js`; `packages/application/src/errors.test.ts` | Selected component/error states tested; user comprehension, visual quality and observed validation/discoverability issues remain unresolved |
| Production hosting, support, monitoring and incident readiness | docs/35 is a proposed Cloudflare test host; docs/34 has no verified deployment URL or owner sign-off | Not ready / owner decisions open |

**Release conclusion:** Current automated foundations do not satisfy M11/M12. The application is not release-ready. Preserve these as open items for later phases.

## 19. Priority gap register from the trace

| Gap | Impact | Evidence | Required disposition |
|---|---|---|---|
| PDF download/share module loading failure | High: primary customer document output blocked in owner's hosted session | Owner observation recorded in docs/38 | Diagnose in code verification, then reproduce and manually verify |
| Invoice preview layout is text-like/pipe-delimited | High: customer-facing document quality unacceptable | Owner observation and IssuedDocumentOutput.jsx implementation | Define expected invoice table/layout and verify preview/PDF/print |
| GSTIN input rejection | Unclassified until exact input/message available | Owner observation; exact value/message not retained | Reproduce with controlled valid/invalid test values |
| Place-of-supply selector discoverability | High for supported GST calculations if users cannot locate/set it | Owner could not locate control; source contains placeOfSupplyStateId field | Verify hosted build and end-user visibility |
| Ordinary receipt print/PDF not exposed in browser UI | Medium/high for payment acknowledgement workflow | Application API exists; no PaymentsDirectory UI controls identified | Product owner decides V1 requirement; implement only if approved |
| Credit/debit notes scope ambiguous | High scope/compliance risk | docs/02 vs docs/12/docs/16/docs/31 | Explicit owner/accountant/practitioner decision |
| No statutory receipt/refund vouchers or legal RCM/PoS determination | High compliance boundary | docs/05, docs/13, GST review and domain engine | Keep unsupported cases blocked/constrained; qualified review |
| HSN/SAC statutory rate classification and cess | High compliance boundary | GST review; cess explicitly rejected | Not implemented; no claims of full statutory compliance |
| Browser live data not encrypted at rest by backup feature | Security/privacy consideration | docs/36 and backup code | Security/product risk assessment before public release |
| Single business per local browser installation | Product fit constraint | IndexedDB business repository and docs/34 unresolved decision | Owner decides single vs multiple profile scope |
| Release manifest unsigned; production host/signing unresolved | Supply-chain and operations risk | docs/33, docs/34, docs/35 | Owner assigns hosting/signing and release operations |
| No auth/subscriptions/payment gateway/Admin Centre | Commercial scope gap if public SaaS | docs/31, docs/34, docs/38 | Decide private pilot vs commercial V1; no implementation claim |

## 20. Outstanding product-owner decisions from the acceptance runbook

- Exact minimum OS/browser support floors, beyond the current latest-three-major browser policy.
- One versus multiple business profiles per local installation. Current browser store enforces one business profile.
- Canonical hosting provider/project, actual URL, deployment permissions, distribution and rollback ownership.
**Hosting-provider ambiguity:** docs/34 records historical Vercel deployment statuses for `fledge-billing-v1`, while docs/35 proposes Cloudflare Pages project `fledge-billing-test` and explicitly says project creation/deployment are pending. Neither record establishes a verified current public URL and deployed commit. The product owner must select and own the canonical testing/production host; do not assume either proposal is live.
- Artifact signing/integrity-key ownership. Current release manifest is unsigned.
- Support channel, response expectations and incident owner.
- Whether authentication, subscriptions and payment-gateway capability are mandatory for the intended private pilot or public/commercial V1.
- Qualified GST-practitioner evidence: reviewer identity/qualification, date, official sources/amendments, scenarios, findings, limitations and explicit approval.
- Whether a commercial-only credit/debit note workflow is in V1, distinct from statutory GST adjustment.

All are recorded as open in docs/34. No dependent scope may be silently treated as approved.


## 21. Database field-level crosswalk (initial pass)

This table maps the original docs/04 fields to the current SQLite model and browser representation using inspected migration DDL and repository read/write paths. “Absent” means not found in the inspected current migration/store definitions, not that the concept can never be added.

| Original entity/fields | Current SQLite representation | Browser representation | Disposition |
|---|---|---|---|
| business: id, legal_name, display_name, address, state_id, pin_code, gst_registered, gstin, business_type, phone, email, logo_reference, timestamps; docs/02 also requires payment details and invoice preferences | `packages/persistence/src/business.ts`: `readBusiness`, `insertBusiness`, `updateBusiness`; profile fields map to `business`, while `payment_details` and `invoice_preferences` map through `replaceSettings`/`settingValue` in `business_setting` | `packages/web/src/indexed-db.js`: `businessRepository.get/save` stores the complete business profile object, including `paymentDetails` and `invoicePreferences`; logo bytes are separate immutable records in `logoAssets` | Core profile/settings fields map across adapters with different physical shapes. District normalization absent. Test evidence: `packages/persistence/src/business.test.ts`, `packages/domain/src/business-profile.test.ts`, `packages/web/src/App.test.jsx`, `packages/web/src/indexed-db.test.js` |
| state_ut: id, name, code, gst_state_code, type, country_code, active | state_ut master table and migration | Static domain STATE_UTS reference data; no dedicated IndexedDB store | Reference-data mapping; browser store intentionally absent |
| district: id, state_ut_id, name, code, active | No district table in inspected migration inventory | No district store | Not implemented / absent from current model |
| customer: business_id, name, phone, email, gstin, registration_type, billing/shipping address, state_ut_id, pin_code, active, timestamps | `packages/persistence/src/customer.ts`: `write`, `toStoredCustomer`, `list/get`; migration 15 adds `credit_days`; legacy read path supplies zero when the column is absent | `packages/web/src/indexed-db.js`: `customerRepository` and `writeCustomer` store full records in `customers`, scoped by `businessId` | Fields map, including notes and credit days; district absent. Test evidence: `packages/domain/src/customer.test.ts`, `packages/persistence/src/customer.test.ts`, `packages/web/src/CustomerDirectory.test.jsx`, `packages/web/src/indexed-db.test.js` |
| product_service: business_id, type, name, code, description, hsn_sac, unit, default_price, default_discount, tax_category_id, saved_gst_rate_id, tax_inclusive, active | `packages/persistence/src/product.ts`: `writeProduct`, `toStoredProduct`; `tax_category` seeded from domain constants; `saved_gst_rate` holds business-configured name/percentage | `packages/web/src/indexed-db.js`: `writeProduct`, `writeSavedGstRate`; separate `products` and `savedGstRates` stores | Fields map with ownership and taxable-rate constraints. User-configured rates are not statutory HSN/SAC classifications. Test evidence: domain/persistence product tests and `packages/web/src/indexed-db.test.js` |
| tax_rate: percentage/category/source/effective dates/rule version | Split between saved_gst_rate (business-entered name/percentage/active) and gst_rule_version/UTGST territory data; no exhaustive statutory rate catalogue | savedGstRates store plus compiled domain GST_RULE_VERSIONS | Partial/constrained; no HSN/SAC statutory rate catalogue |
| gst_rule_version: version/effective dates/source/status/notes | gst_rule_version table plus gst_rule_utgst_territory | GST_RULE_VERSIONS compiled in domain; no separate rule store | Implemented version metadata for the currently seeded calculation structure |
| document: identity, type/status/number/FY/date/place-of-supply/GST/template/totals/timestamps | `packages/persistence/src/document.ts`: `writeDocument`/`readDocument` map header columns and child tables; migrations 6 and 12–17 add GST metadata, snapshots, due date, credit period linkage and offers. `logoReferenceSnapshot` is not mapped in SQLite | `packages/web/src/indexed-db.js`: browser `writeDocument` stores the complete aggregate object in `documents`; `finalizeBrowserDocument` preserves document snapshots and logo reference | Core mapping reviewed. Confirmed parity defect: SQLite omits `logoReferenceSnapshot`; document `status` still permits legacy `partial`/`paid`. Test evidence: application/persistence document tests and IndexedDB tests. Exact serializer review of any remaining uncommon properties remains open |
| document_item: product reference, description/HSN snapshots, quantity/unit/rate/discount/taxable/GST rate/tax-inclusive/sort order | `packages/persistence/src/document.ts`: `writeDocument`/`readDocument` map product reference, description/HSN, quantity/unit/rate, discount fields, line/taxable amounts, GST-rate snapshot, tax-inclusive flag, sort order, tax category and supply nature | Nested `lines` array in browser `documents` record | Property mapping identified. Test evidence: `packages/domain/src/billing.test.ts`, `gst.test.ts`, `packages/persistence/src/document.test.ts`, `packages/web/src/indexed-db.test.js` |
| document_tax: tax type/rate/taxable value/amount/jurisdiction/rule version | `packages/persistence/src/document.ts`: `writeDocument`/`readDocument` map tax row id, item/charge linkage, tax type, rate, taxable value, amount, jurisdiction state, rule version and reverse-charge flag | Nested `taxes` array in browser `documents` record | Property mapping identified. Test evidence: `packages/domain/src/gst.test.ts`, `packages/persistence/src/document.test.ts`, `packages/web/src/indexed-db.test.js` |
| document_charge: description/amount/taxable/sort order | document_charge table; later tax category and GST rate snapshot fields | Nested charges in documents record | Implemented concept |
| payment: document_id/amount/method/date/reference/notes | Original single payment model is superseded by `customer_receipt`, `payment_allocation_event` and `payment_adjustment_event`; `packages/persistence/src/customer-receipt.ts`, `allocation.ts`, `payment-adjustment.ts` implement event writers/readers and snapshots | `customerReceipts`, `paymentAllocationEvents`, `paymentAdjustmentEvents` stores and corresponding browser repositories in `packages/web/src/indexed-db.js` | Deliberate non-one-to-one event model. Test evidence: persistence receipt/allocation/adjustment/activity tests and IndexedDB tests. Statutory voucher effects remain out of scope |
| number_series | `packages/persistence/src/document.ts`: `readSeries`, `insertDefaultSeries`, `saveNumberSeries`; unique business/document-type/FY key | `numberSeries` store with `businessTypeYear` index and browser save/finalize helpers | Mapping identified. Test evidence: `packages/domain/src/billing.test.ts`, `packages/persistence/src/document.test.ts`, `packages/web/src/indexed-db.test.js` |
| invoice_template: business/name/type/version/design tokens/active | `packages/persistence/src/template.ts`: `readTemplate`, revision and default operations; metadata includes builtin key, family, purpose, document type, version, brand/font/density/default/active | Browser `templates` store and template repository in `packages/web/src/indexed-db.js` | Mapping identified; physical representation differs. Test evidence: domain, persistence and application template tests plus IndexedDB tests |
| template_section | template_section table with section ordering/visibility/protected state; template_field table adds field-level labels/order/visibility/required/protected | Template configuration and revision data within templates records | Implemented richer model |
| app_setting | No app_setting table found | No app settings store found | Not evidenced / not implemented |
| business_setting | business_setting table exists with business_id/key/value | No separate business_setting store; browser-specific profile/preferences mapping needs inspection | SQLite implemented; browser mapping incomplete |
| audit_event | No general audit_event table found | No audit event store found | Not evidenced / not implemented |

**Migration-added fields:** customer credit period (migration 15); document due date (13); document party snapshots (14); payment/invoice-preference snapshots (16); promotional offers (17); receipt identity snapshot (12); GST supplier/recipient/reverse-charge/tax-category/tax-row data (migration 6). Their migration source, primary code path and test files are indexed in section 42. The confirmed SQLite `logoReferenceSnapshot` omission and document-status enum/schema mismatch remain explicit defects, not assumed parity.


## 22. PRD implementation workstream trace (A0–B4)

| Workstream | Requirement and implementation evidence | Automated/manual evidence | Disposition |
|---|---|---|---|
| A0 Repository/environment | Root package pins pnpm 9.15.9; Node is used by packages/app and SQLite persistence. CI uses Node 22. Owner's local baseline used Node 24.22.2 and pnpm 9.15.9. | Owner reported frozen install, tests (45 files/246 tests at that baseline), typecheck, workspace build and web build passed. Current CI is running on Node 22. | Reproducible baseline evidence exists, but supported Node floor/version policy should be stated explicitly; the verified checkpoint CI run passed; a new CI run is required if this working matrix is subsequently changed |
| A1 Continuous integration | .github/workflows/ci.yml runs frozen install, tests, typecheck, workspace build and web build on pull requests and main pushes | Multiple docs-only commits passed CI. One intermediate run failed at the test step after install, then later commits passed; its detailed failure log was unavailable. The latest completed green CI evidence at the time of this entry is run `47796086358` for commit `ef64b519ce59d8bdcdfd0add9199fe387047867f`; later task-closeout commits require their own completed CI result. | Workflow implemented; the current working documentation commit and eventual frozen baseline still require completed CI |
| B0 IndexedDB foundation | Native IndexedDB open/versionchange/blocked-upgrade handling, scoped repositories, transaction helper and browser storage error handling in packages/web/src/indexed-db.js | indexed-db.test.js covers create/reopen, quota/unavailable storage, blocked upgrade, versionchange and preserving data across upgrade | Automated foundation; real-browser quota/blocked-upgrade/durability acceptance pending |
| B1 Product and saved GST rates | Browser repositories for products and savedGstRates; cross-business saved-rate ownership validation | indexed-db.test.js covers product/rate persistence, active state, duplicates and cross-business writes | Automated foundation; owner manual edit/inactive/reload acceptance pending |
| B2 Billing documents | Browser document repository supports drafts, snapshots, numbering, finalization, cancellation and tax/charge data | indexed-db.test.js and persistence/document.test.ts cover draft reopen, atomic finalization, retries/concurrency and no number consumption on failed revalidation | Automated foundation; complete browser lifecycle and user-observed output acceptance pending |
| B3 Templates | Browser template persistence, defaults, safe customization, custom fields, revisions and preview | domain/template.test.ts, persistence/template.test.ts and preview.test.ts cover statutory-field protection, immutable revisions, custom fields and historical rendering | Automated foundation; realistic visual output acceptance pending |
| B4 Payments | Browser receipt, allocation, adjustment stores and PaymentsDirectory UI | indexed-db.test.js covers idempotency, activity snapshot, concurrent allocations, refund/reversal and business scoping | Automated foundation; full manual payment/receipt acceptance pending |

**Runtime version note:** The current CI workflow pins Node 22, while the project owner's prior local baseline used Node 24.22.2. Both have supporting evidence, but the formal minimum/supported Node policy is not explicitly declared as an engines constraint in the root package manifest. Treat Node 22 as the CI runtime, not an inferred universal support promise.


## 23. Business, customer and product validation test trace

packages/persistence/src/business.test.ts:
- saves and updates the local business without changing its id
- rejects an invalid GSTIN without replacing the saved profile
- rejects a state that is not in the master and rolls back
- waits for asynchronous repository completion and propagates rejection

packages/persistence/src/customer.test.ts:
- requires a business profile before a customer can be saved
- creates, lists, and deactivates customers for the business
- leaves the saved customer unchanged when a GSTIN is rejected
- waits for asynchronous customer repositories and propagates write failures

packages/persistence/src/product.test.ts:
- requires a business profile before a product can be saved
- saves a user GST rate and a taxable product without calculating tax
- leaves the saved product unchanged when the price is rejected
- rejects a product that references a saved GST rate owned by another business

packages/application/src/product.test.ts:
- waits for a delayed product write before resolving
- propagates repository read failures instead of returning an empty list
- propagates repository write failures instead of reporting a created product

These tests establish validation and repository error-handling paths. The owner-observed GSTIN rejection remains unresolved because the exact input and validation message were not retained; the test suite's invalid-GSTIN rejection does not establish that the owner's input was valid or invalid.


## 24. SQLite migration-runner test trace

packages/persistence/src/migrate.test.ts:
- ships the State and UT master as the first migration
- leaves an empty database at schema version 0
- applies only pending migrations when the database is already partially current
- rolls back a failed migration and keeps earlier versions
- refuses a gapped migration list before changing the database
- refuses a database newer than this application without modifying it
- refuses a renamed installed migration without applying later ones
- reopens a file database at the current schema version

The current migration registry contains versions 1–17. The migration runner validates sequential version numbers and unique migration names, checks installed migration history, refuses newer/inconsistent histories, and wraps each migration in a transaction. Automated migration tests provide source-level evidence; real user-database upgrade/recovery acceptance remains pending.


## 25. Invoice-template control-surface trace

The original docs/06 lists visibility, order, labels, typography, spacing, alignment, borders, logo placement, brand colours, number/date formatting and page behaviour. The current domain template model in packages/domain/src/template.ts supports:
- template families and document-type matching;
- section and field definitions with label, order, visibility, required and protected flags;
- custom fields;
- brand colour;
- limited font preference (Source Sans/system);
- density (comfortable/compact).

The current inspected model does not expose arbitrary alignment, border styling, logo placement, number/date formatting rules or page-behaviour configuration, and it is not an unrestricted layout designer. These broader design-baseline controls are not all implemented. docs/06 has been updated to state this boundary. Visual invoice output remains a separate acceptance blocker.


## 26. Payment-event, receipt-snapshot and activity test trace

packages/persistence/src/customer-receipt.test.ts:
- upgrades a version-8 database through the current additive migration chain
- returns zero advance before any receipt
- records a customer receipt before any invoice exists and derives advance balance
- makes retries idempotent and rejects reuse of a key for different details
- keeps receipt identity unchanged when business and customer masters later change
- prints a payment acknowledgement from the saved identity snapshot and original payment date
- blocks formal printing of legacy receipts without receipt-time identity
- rejects invalid dates, zero amounts, and fractions of a paisa

packages/persistence/src/allocation.test.ts:
- upgrades a version-9 database through the current migration chain
- allocates receipts to finalized invoices and derives outstanding and advance balances
- releases an allocation as a compensating event without deleting history
- rejects draft invoices and over-allocation

packages/persistence/src/payment-adjustment.test.ts:
- upgrades schema version 10 with migration 11 only
- records partial refunds and reduces the customer advance
- requires active allocations to be released before a refund
- reverses a refund entry without pretending money was returned, and supports receipt reversal
- limits later allocations to the unrefunded receipt balance
- rejects receipt reversal while allocations or net refunds remain

packages/persistence/src/customer-payment-activity.test.ts:
- reads customer events and summary totals through one committed snapshot
- does not return an empty snapshot for a customer outside the business
- keeps all reads on the same SQLite snapshot while another connection commits

packages/web/src/logo-assets.test.js:
- persists scoped logo assets and includes them in encrypted-backup records
- rejects an asset belonging to another business

These tests establish selected SQLite and browser persistence invariants. The corresponding browser Payments user journey, receipt rendering/export UI, and real-device behaviour remain separate manual acceptance items.


## 27. Invoice issue-date policy trace

docs/08, docs/12 and docs/13 describe a proposed rule that future dates may be used on drafts/pro-forma documents but a GST tax invoice must not be finalized with an issue date later than actual finalization; historical invoices genuinely issued outside the app would need a separate import path and system-entry timestamp.

Current application code uses the user-selected documentDate to derive financialYear and records finalizedAt separately. The inspected application and SQLite finalization paths do not enforce the proposed future-date rejection or provide a dedicated historical-import workflow. No corresponding test was found in the reviewed test files. docs/13 now records this as a current implementation gap.

**Classification:** Proposed compliance/product control, not implemented or acceptance-tested. Product owner and qualified practitioner must confirm the policy; engineering must not imply it is already enforced.


## 28. Browser IndexedDB test trace

packages/web/src/indexed-db.test.js:
- persists the business profile and customer across database reopen
- stores customer credit periods and defaults legacy records to immediate payment
- persists saved rates and products across database reopen
- persists scoped template revisions, defaults, previews, and document snapshots
- persists idempotent receipts, allocation events, refunds, reversals, and snapshots
- reads customer payment activity from one IndexedDB snapshot
- serializes concurrent allocations against the same receipt balance
- persists and edits a draft document across database reopen
- recalculates and finalizes atomically using date-based numbering
- does not consume a document number when finalization cannot revalidate its product
- allocates distinct document numbers for concurrent finalizations
- rejects missing customers and products without storing a draft
- cancels drafts and finalized documents without allowing history edits
- supports updates and activation changes for products and saved rates
- rejects duplicate product codes and saved rate names without partial writes
- rejects cross-business product and saved-rate writes
- rejects customer writes without an active matching business
- rejects stale and cross-business customer updates
- aborts a duplicate customer insert without changing stored data
- surfaces quota failures as actionable browser storage errors
- reports when IndexedDB is unavailable
- closes its connection on version change and preserves existing records
- upgrades version 1 customer data to version 6 payment, product, document, template, and logo stores
- adds payment stores to a version 4 database without losing template revisions
- persists additional taxable charges on a billing document
- rejects a blocked database upgrade and closes the late connection

This is strong automated coverage of the fake-IndexedDB adapter, including upgrade, concurrency and rollback behaviour. It does not replace testing the browser's actual IndexedDB implementation, quota/eviction behaviour or offline operation on supported devices.


## 29. Browser UI component and service-worker test trace

packages/web/src/App.test.jsx:
- loads and exposes business type, payment details and invoice preferences
- offers the seven ready-to-bill business sectors
- waits for the local database before showing workspace data

packages/web/src/CustomerDirectory.test.jsx:
- requires a saved business profile before customer records can be added
- shows saved and inactive customers with their credit terms

packages/web/src/DocumentDirectory.test.jsx:
- suggests a due date using the customer
- handles month and year boundaries
- leaves the due date blank for immediate payment or legacy customers
- selects the matching sector template before the generic default
- keeps the generic default for custom or unmatched business types
- safely defaults missing document collections to empty lists
- requires a business profile before showing document actions
- lists saved documents and explains template selection
- copies the catalog goods or service type into a new invoice line
- restores supply nature when reopening a saved draft
- passes the retained supply nature into the application document command

packages/web/src/IssuedDocumentOutput.test.jsx:
- uses the saved render lines and exposes print, share and PDF download actions

packages/web/src/PaymentsDirectory.test.jsx:
- distinguishes ordinary payment receipts from statutory GST vouchers

packages/web/src/ProductDirectory.test.jsx:
- shows business products and user-configured saved rates
- prompts for business setup before allowing catalog work

packages/web/src/dashboard.test.js:
- adds balances using integer paise
- returns zero for an empty invoice set
- rejects malformed stored amounts
- formats a valid balance for the dashboard
- shows an unavailable state for invalid values

packages/web/src/service-worker.test.js:
- precaches the app shell and all entry assets before installation completes
- uses a distinct application cache for each generated build fingerprint
- serves the previously cached app shell for offline navigation after first load
- does not intercept same-origin data requests
- checks release metadata online before falling back to a cached copy
- does not turn a failed no-store release check into a stale successful response
- keeps the active version until the user activates an installed waiting worker
- retains the previous complete shell cache for recovery

**Evidence boundary:** These are component/unit tests using test infrastructure, not end-to-end tests in real Chrome/Edge/Firefox/Safari on Windows, Android, iOS/iPadOS or macOS. The component test exposing print/share/download actions does not prove the actions succeed in the hosted deployment; the owner-observed PDF module error remains open.


## 30. Domain validation, money and reference-data test trace

packages/domain/src/business-profile.test.ts:
- calculates the published GSTIN check digit
- accepts an unregistered business and defaults the display name
- accepts a GSTIN whose state code matches the selected state
- keeps GST registration status separate from the GSTIN
- requires an active State or Union Territory and a legal name

packages/domain/src/customer.test.ts:
- accepts an unregistered customer and an optional shipping address
- accepts a GSTIN that matches the customer state
- keeps registration type separate from the GSTIN
- defaults credit periods to zero and accepts a configured duration
- requires a whole credit period from zero through 365 days
- requires an active State or Union Territory

packages/domain/src/custom-field.test.ts:
- adds a text field without treating it as a statutory heading
- rejects statutory names, unsupported sections, and invalid values

packages/domain/src/product.test.ts:
- accepts taxable goods with a saved GST rate and an exact rupee price
- stores a saved GST percentage as user configuration
- keeps exempt and non-GST items free of a saved rate and inclusive pricing
- rejects a discount above the price and a price finer than paise

packages/domain/src/money.test.ts:
- adds decimal amounts that floating point cannot represent exactly
- subtracts amounts, including down through zero
- treats equivalent writings as the same amount
- orders amounts
- divides exact amounts without rounding
- multiplies by an exact ratio without rounding
- keeps a non-terminating product exact until rounding
- does not change the original amount when adding or rounding
- rejects values that are not decimal strings
- rounds half away from zero at the requested scale
- uses paise when the INR scale is requested
- rejects a scale outside the supported range

packages/domain/src/state-ut.test.ts:
- lists every current state and union territory, plus former Daman and Diu
- uses current GST codes for places that changed after GST began
- does not treat other-territory or other-country codes as states

packages/application/src/errors.test.ts:
- returns a message carried by a domain or persistence error
- hides unexpected errors

These tests support domain-level validation and exact arithmetic. They do not establish that all UI field errors are understandable or that statutory GST determinations are complete.


## 31. Application use-case test trace

packages/application/src/customer-receipt-pdf.test.ts:
- creates a readable A4 PDF from saved receipt details

packages/application/src/customer-payment-activity.test.ts:
- combines receipt, allocation and adjustment history without mutating events

packages/application/src/template.test.ts:
- waits for built-in installation and template listing before resolving
- propagates template repository read failures
- waits for built-in installation before listing templates
- waits for the atomic default-template update before resolving

packages/application/src/document.test.ts:
- waits for a delayed document read before resolving
- propagates document repository read failures
- selects a document-type-compatible template when changing a draft type

These application tests cover async repository ordering, error propagation, read-model composition and selected PDF output. The receipt PDF test does not prove a browser Payments screen can invoke it; no such UI wiring was identified.


## 32. Remaining support test files reviewed

- packages/application/src/config.test.ts: applies defaults for a minimal environment; rejects invalid port values with a safe message.
- packages/domain/src/format-inr.test.ts: formats stored amounts without changing their scale; rejects a logo that is not a small PNG or JPEG; keeps the total with its label across print pages.
- packages/domain/src/smoke.test.ts: is wired for future billing and GST modules.
- packages/persistence/src/state-ut.test.ts: seeds the domain master and does not insert it again.
- packages/web/src/local-date.test.js: uses the local calendar date around midnight rather than the UTC date; pads single-digit months and days.

This completes the inventory of the current test files found in the repository tree for this review pass. The only previously unreferenced file, `packages/app/src/shell.test.ts`, verifies M0 shell status from configuration and schema version from the health endpoint. It does not mean every individual assertion has been mapped to every PRD requirement or that all tests were executed on the final documentation commit.


## 33. PRD V1.1 acceptance-criteria trace

This table traces each PRD workstream's explicit acceptance criteria, not just its implementation objective.

| Workstream | Acceptance criteria | Evidence and status |
|---|---|---|
| A0 | Clean frozen-lockfile checkout; documented validation reproducible; failures linked and not waived | Owner previously passed frozen install, tests, typecheck, build and web build. Current CI uses pnpm 9.15.9/Node 22. Local baseline was Node 24.22.2. Formal Node support floor and final commit validation still open. |
| A1 | PR checks trigger; failed required check blocks normal merge; workflow/runtime documented | CI triggers on pull_request and push to main. Required branch-protection enforcement has not been verified. Node 22/pnpm 9.15.9 configured. Partial. |
| B0 | Persistence/failure tests; actionable browser storage errors and durability guidance; SQLite unaffected | IndexedDB tests cover reopen, blocked upgrade, quota/unavailable storage, versionchange. UI error path exists. Browser eviction/durability guidance and real-browser failure acceptance remain incomplete. SQLite migration history retained. Partial/manual pending. |
| B1 | Product persists across reload; cross-business/invalid saved-rate references rejected; tests and browser bundle guard | indexed-db.test.js plus persistence/product tests cover reopen, ownership, duplicate code/rate, inactive states. Vite guard checks Node imports/globals and browser exports. Automated evidence present; owner edit/inactive/reload acceptance pending. |
| B2 | Browser create/save/retrieve/edit/finalize; retries/concurrency safe; finalized docs immutable; abort/reload tests | DocumentDirectory and application/persistence/IndexedDB tests cover draft persistence, finalization, date-based numbering, concurrent numbers, abort and cancellation. Owner finalized a synthetic invoice. Full lifecycle and output acceptance pending; PDF/share failure open. |
| B3 | Template settings persist; historical docs use saved presentation/data snapshots; unsafe config rejected; template cannot change money | domain/template, persistence/template, preview and IndexedDB tests cover protected statutory fields, revisions, saved labels/custom fields and immutable totals. Broader alignment/border/logo/page controls are not implemented. Visual acceptance pending. |
| B4 | Receipt/allocations/refunds/reversals; idempotent retries; derived balances; atomicity/read-snapshot tests | Persistence receipt/allocation/adjustment/activity tests and IndexedDB tests cover event invariants, idempotency, concurrency and snapshots. Payments UI exists. Receipt PDF remains app-layer only; manual workflow acceptance pending. |
| C1 | Every supported GST scenario traceable/tested; unsupported cases blocked/constrained; no GST in UI; practitioner review record | GST tests and supported-scenarios review cover explicit rate/place scenarios. Cess rejected; legal PoS, HSN/SAC rate, RCM eligibility, future-date guard and historical import are not implemented. Domain/application own calculation. Practitioner review reported but evidence incomplete. Partial/compliance gate open. |
| C2 | Preview/PDF/print values match; historical output reproducible; readable short/long invoices; browser bundle checks pass | `packages/domain/src/preview.test.ts`; `packages/application/src/pdf.test.ts`; `packages/persistence/src/document.test.ts`; `packages/web/src/IssuedDocumentOutput.test.jsx`; browser bundle guard in Vite build | Structural/PDF tests mapped; no visual-regression suite. Owner observed pipe-delimited/stacked preview and PDF/share dynamic-import failure; print output not inspected. Not accepted. |
| M9 | Complete backup; clean-profile restore with counts/invariants; corruption rejected safely; schema compatibility; user guidance | Backup tests cover all 11 stores, clean profile, tamper/wrong passphrase, unsupported schema and rollback. Current schema v6 with narrow v5 conversion. Real-browser restore and guidance acceptance pending. |
| M10 | Install on support matrix; offline after first load; update states; safe migration failure; installed/GST version visible | ApplicationUpdates.jsx displays installed version, GST rules version, DB schema and offline status; PWA/service-worker and pwa-updates tests cover shell cache, update metadata, hash and worker states. Release manifest is still 0.0.0-dev with no production hashes; no dedicated UI test or real-device install/offline/update/recovery acceptance. |
| M11 | Green release-candidate checks; critical journeys pass; no critical/high defects; owner accepts limitations; evidence retained | CI has passed on multiple reconciliation commits, but final commit run must be green. PDF defect and invoice layout defect remain high-priority. Full supported-platform journeys and formal owner acceptance are absent. Not satisfied. |
| M12 | Owner signs release checklist; production smoke test; verified backup; release artifacts/checksums; support owner; tag/docs | No verified production/test URL and commit, unsigned manifest, 0.0.0-dev version, no assigned support/incident owner or product sign-off. Not satisfied. |

**Branch protection note:** The workflow is configured, but repository rules/branch protection were not verified. A workflow that runs on pull requests is not proof that failed checks are required to block merges.



**Payment QR boundary:** docs/02 §11 says payment QR information may be configured at business level. Current business profile exposes a paymentDetails text field and settings persistence, but no QR generation, QR image upload/rendering or QR validation workflow was found in the inspected code. Treat this optional capability as not evidenced/partial, not as a completed QR-payment feature.

## 34. Update UX and release metadata trace (PRD docs/02 §14, M10)

- ApplicationUpdates.jsx visibly presents installed application version, GST rules version, IndexedDB schema version and offline-shell status.
- It exposes Check for updates and Update now, distinguishes checking/downloading/available/mandatory/installing/unsupported/incompatible/failed states, and renders release notes from the pending release or installed manifest.
- pwa-updates.js validates semantic versions, release date, database compatibility/migration strategy, GST rules version, supported OS/browser policy, release notes and SHA-256 integrity metadata before invoking the service-worker update.
- pwa-updates.test.js covers update metadata, compatibility, missing/invalid integrity, version ordering and worker states.
- Current release-manifest.json remains 0.0.0-dev, releaseDate null, no SHA-256 hash, no artifact hashes, and minimumBrowserMajor values are 0. It is a development descriptor, not a production release manifest.
- The ApplicationUpdates component has no dedicated UI component test in the current test inventory; the underlying update service has unit tests.
- Product docs define latest-three-major browser support, but minimum OS versions are not encoded and real-platform update UI has not been accepted.

**Classification:** Update UX and service logic are implemented, but production release metadata and support-floor configuration are incomplete; UI and platform acceptance remain pending.


## 35. Document lifecycle versus payment-state contract

docs/02 §7 and §11 require document lifecycle to remain independent from derived payment settlement. The current payment activity model derives outstanding/settled balances from receipt/allocation/adjustment events and the inspected payment workflows do not mutate document status to partial/paid. However, the shared DocumentStatus TypeScript union and SQLite document.status CHECK constraint still permit "partial" and "paid" alongside draft/finalized/cancelled. The browser cancel path only writes cancelled; finalization writes finalized.

**Classification:** Runtime behaviour currently follows the separation principle in inspected write paths, but the type/schema contract still allows the prohibited coupling. No test or migration removes or formally deprecates these legacy status values. Record as a schema/domain contract mismatch for Phase 2 code verification; do not claim the invariant is enforced by the type or database.


## 36. Foundation specification trace (docs/01–11)

| Source | Requirement/decision | Current code/document evidence | Classification |
|---|---|---|---|
| docs/01 Product Vision | Local-first Indian small-business billing, GST-aware workflows, multi-device audience, reliable ownership of business data | PWA + IndexedDB, retained SQLite adapter, versioned GST calculation and local encrypted export; no cloud sync | Core vision represented in architecture; multi-device sync explicitly deferred |
| docs/02 PRD V1 | Full business/customer/product/document/payment/template/offline/update journey and date/payment rules | Sections 2–35 of this matrix trace the capabilities and acceptance criteria | Original baseline preserved; unresolved requirements are explicitly gated |
| docs/03 Architecture | Domain/application/persistence/presentation separation; SQLite runtime; future browser adapter; no financial logic in UI | packages/domain, application, persistence, web; browser-safe entry and async repositories; SQLite and IndexedDB adapters | Architecture evolved to PWA; platform separation implemented, acceptance and parity pending |
| docs/04 Database Design | Normalized entities, snapshots, versioned rules, money precision, stable IDs, migration metadata | Sections 4, 15 and 21 of this matrix; migrations 1–17 and IndexedDB v6 | Logical model reconciled; district/app_setting/audit_event absent; payment entity evolved; field mapping still incomplete |
| docs/05 GST Compliance | Rule/source versioning, GST components, tax invoice particulars, supply nature, HSN/SAC, place of supply, reverse charge, cess and statutory adjustments | Domain GST engine and tests; GST supported-scenarios review; docs/13 and sections 9/27/33/35 | Explicit-input calculation subset implemented; legal determination, classification and several statutory cases not implemented; practitioner evidence gate open |
| docs/06 Invoice Template System | Built-in layouts, protected statutory content, custom fields, configurable presentation and stable historical output | Domain/persistence/browser template model, template tests and docs/06 current customization boundary | Safe limited customization implemented; arbitrary layout controls not implemented; visual output not accepted |
| docs/07 Update and Distribution | Versioned distribution, safe update checks, integrity, PWA and desktop packaging options | PWA-only V1, release manifest, service worker, update validation and docs/33/35/37 | PWA path implemented; production release metadata/hosting/signing open; desktop installers deferred |
| docs/08 Roadmap and Cursor Contract | Milestone sequencing, acceptance gates, date/GST decisions and controlled implementation scope | docs/31–40, issue/milestone records and current code; future-date control absent | Roadmap retained; proposed legal date rules not enforced; cursor contract remains historical process guidance |
| docs/09 Technology Stack | Node/TypeScript/pnpm monorepo, React/Vite web, SQLite persistence, PDF library and tests | Root package/workspace config, packages/app/domain/application/persistence/web, CI workflow | Stack largely implemented; formal Node support floor and production deployment environment not locked |
| docs/10 M5–M8 Implementation Contract | Template, document output and payments milestones with defined contracts | Template repository, PDF/preview, receipt/allocation/adjustment application and persistence modules | Selected milestones implemented; browser receipt export and visual output gaps remain |
| docs/11 PWA Offline/Sync/Platform Operations | Local offline PWA and optional future cross-device sync | Service worker and IndexedDB local data; no sync service; docs/33/37 | Offline shell after online load implemented in code; device acceptance pending; sync deferred |

This source-group trace does not replace the detailed requirement tables above. Historical design choices are preserved, while current product scope is governed by docs/31, docs/34 and docs/38.


## 37. GitHub backlog and milestone trace (docs/32)

Live GitHub issue search on 7 December 2026 confirms:
- Issues #46–#61 all exist.
- #55 M9 is closed as completed; the other 15 issues remain open.
- No milestone is assigned to any of the 16 issues.
- #59 contains one 7 December product-owner decision comment confirming PWA-only V1, first-load-online install, offline after caching and desktop installers deferred. Other product decisions remain open.
- GitHub milestone creation/assignment is still pending. The milestone groups in docs/32 are proposed planning groups, not active GitHub milestone records.

The closed #55 implementation issue does not close the manual browser backup/restore acceptance gate. This is a deliberate distinction between implementation backlog status and product release acceptance.


## 38. Database entity-to-code/test index

| Entity / aggregate | SQLite writer/reader | Browser writer/reader | Automated test evidence |
|---|---|---|---|
| business + business_setting | packages/persistence/src/business.ts | business repository in packages/web/src/indexed-db.js | packages/persistence/src/business.test.ts; packages/domain/src/business-profile.test.ts; packages/web/src/App.test.jsx |
| state_ut | packages/persistence/src/state-ut.ts | compiled domain reference data; no IndexedDB store | packages/persistence/src/state-ut.test.ts; packages/domain/src/state-ut.test.ts |
| district | No table/repository | No store | No district tests; not implemented |
| customer | packages/persistence/src/customer.ts | customer repository in packages/web/src/indexed-db.js | packages/persistence/src/customer.test.ts; packages/domain/src/customer.test.ts; packages/web/src/CustomerDirectory.test.jsx |
| product_service | packages/persistence/src/product.ts | product repository in packages/web/src/indexed-db.js | packages/persistence/src/product.test.ts; packages/domain/src/product.test.ts; packages/web/src/ProductDirectory.test.jsx |
| saved tax rates / tax_category | packages/persistence/src/product.ts and GST references in packages/persistence/src/gst.ts | savedGstRates store and product references in packages/web/src/indexed-db.js | packages/persistence/src/product.test.ts; packages/domain/src/product.test.ts; packages/web/src/indexed-db.test.js |
| gst_rule_version / UTGST territory | packages/persistence/src/gst.ts | domain GST_RULE_VERSIONS and STATE_UTS; no dedicated rule store | packages/domain/src/gst.test.ts; packages/domain/src/state-ut.test.ts |
| document | packages/application/src/document.ts; packages/persistence/src/document.ts | document repository and finalization helpers in packages/web/src/indexed-db.js | packages/application/src/document.test.ts; packages/persistence/src/document.test.ts; packages/web/src/indexed-db.test.js; packages/web/src/DocumentDirectory.test.jsx |
| document_item / document_tax / document_charge | document child-row read/write helpers in packages/persistence/src/document.ts | nested line/tax/charge data in documents store in packages/web/src/indexed-db.js | packages/persistence/src/document.test.ts; packages/domain/src/gst.test.ts; packages/domain/src/billing.test.ts; packages/web/src/indexed-db.test.js |
| payment (superseded) | Replaced by customer receipt and event repositories | Replaced by customerReceipts, paymentAllocationEvents and paymentAdjustmentEvents | See receipt/allocation/adjustment tests below |
| customer_receipt / identity snapshot | packages/persistence/src/customer-receipt.ts | customerReceipts store and snapshot operations in packages/web/src/indexed-db.js | packages/persistence/src/customer-receipt.test.ts; packages/web/src/indexed-db.test.js |
| payment_allocation_event | packages/persistence/src/allocation.ts | paymentAllocationEvents store in packages/web/src/indexed-db.js | packages/persistence/src/allocation.test.ts; packages/web/src/indexed-db.test.js |
| payment_adjustment_event | packages/persistence/src/payment-adjustment.ts | paymentAdjustmentEvents store in packages/web/src/indexed-db.js | packages/persistence/src/payment-adjustment.test.ts; packages/web/src/indexed-db.test.js |
| customer payment activity | packages/application/src/customer-payment-activity.ts and persistence snapshot reader | PaymentsDirectory read model via IndexedDB activity snapshot | packages/application/src/customer-payment-activity.test.ts; packages/persistence/src/customer-payment-activity.test.ts; packages/web/src/indexed-db.test.js |
| number_series | packages/persistence/src/document.ts | numberSeries store and concurrent finalize helper in packages/web/src/indexed-db.js | packages/domain/src/billing.test.ts; packages/persistence/src/document.test.ts; packages/web/src/indexed-db.test.js |
| invoice_template / template_section / template_field | packages/persistence/src/template.ts | templates store and template repository in packages/web/src/indexed-db.js | packages/domain/src/template.test.ts; packages/persistence/src/template.test.ts; packages/application/src/template.test.ts; packages/web/src/indexed-db.test.js |
| app_setting | No table/repository found | No store found | No tests; not implemented |
| audit_event | No general audit table/repository found | No store found | No tests; not implemented |

This index connects the logical entities to their principal persistence/application boundaries and test files. It does not claim every individual field has a one-to-one SQLite/IndexedDB representation. Snapshot, migration-added and nested browser properties must still be verified when the adapter contract changes.


## 39. BillingDocument property-group mapping

The application aggregate in packages/application/src/document.ts defines the shared contract used by both persistence adapters. Its property groups map as follows:

| BillingDocument properties | SQLite representation | Browser IndexedDB representation | Evidence / note |
|---|---|---|---|
| id, businessId, customerId | document primary/foreign keys and business/customer ownership | top-level documents record keys | Business scoping and duplicate ID tests |
| documentType, status, documentNumber, financialYear, documentDate, dueDate, createdAt, finalizedAt, updatedAt | document columns; dueDate added by migration 13; number series separate | top-level document properties | Draft/finalize/numbering/cancel tests; partial/paid status mismatch remains |
| placeOfSupplyStateId, gstEnabled, reverseCharge, supplierStateId, supplierGstRegistered, supplierGstin, recipientStateId, recipientRegistrationType, recipientGstin, ruleVersionId | document GST/jurisdiction/rule columns and migration-added registration/supply metadata | top-level document properties and tax snapshots | GST and historical rule-version tests; legal place-of-supply selection remains user-supplied |
| supplierSnapshot, recipientSnapshot | document party snapshot columns added by migration 14 and subsequent business-detail snapshot migration 16 | nested supplier/recipient snapshot objects | Historical business/customer mutation test evidence |
| paymentDetailsSnapshot, invoicePreferencesSnapshot | document snapshot columns added through migration 16 | nested document snapshot properties | Persistence historical output tests |
| logoReferenceSnapshot | No column and no mapping in SQLite readDocument/writeDocument were found | Preserved as a nested document property; logo bytes are stored in logoAssets | No SQLite persistence test found; application preview expects the snapshot reference. This is a confirmed SQLite/IndexedDB adapter-parity gap: a SQLite-saved invoice can lose its logo reference after reload |
| promotionalOffers | document_promotional_offer child table added by migration 17 | promotionalOffers array in document record | Persistence promotional offer snapshot test and IndexedDB test |
| lines | document_item child table with description/HSN/rate/quantity/discount/tax-inclusive/tax-category/supply-nature snapshots | lines array with line-level source and calculation snapshots | Billing/GST/document/IndexedDB tests |
| charges | document_charge child table with taxable/rate/category snapshot data | charges array | GST taxable-charge and IndexedDB additional-charge tests |
| taxes | document_tax child table with tax type/rate/taxable amount/jurisdiction/rule/reverse-charge linkage | taxes array | GST component and historical snapshot tests |
| subtotal, discountTotal, taxableTotal, exemptTotal, nonGstTotal, taxTotal, cessTotal, roundingResidual, grandTotal, notices | document totals and calculation metadata columns added across migrations | top-level totals/notices | GST, billing, persistence and PDF tests; exact rounding residual preserved |

The SQLite schema is normalized into child tables and later additive migrations; IndexedDB stores the aggregate as nested records. The application contract is shared, but the physical shapes are intentionally different. Sections 21, 41 and 42 together record the inspected core property groups, migration additions, principal writers/readers and named tests. This is a requirement-level trace, not an assertion-by-assertion coverage proof. Confirmed exceptions and deliberately absent concepts remain explicit.


## 40. Confirmed document logo snapshot adapter gap

The shared BillingDocument type and application toDocument() populate logoReferenceSnapshot from the business profile. Browser IndexedDB writeDocument() persists the full document record, and preview.ts uses the stored reference to load bytes from logoAssets. However, the inspected SQLite persistence readDocument() SELECT/return mapping and writeDocument() INSERT/UPDATE mapping contain no logoReferenceSnapshot column or property mapping. The SQLite document tests do not mention this property.

**Classification:** Confirmed SQLite/IndexedDB adapter-parity defect. A document finalized through the SQLite path can lose its logo reference on persistence/reload, so the later preview/export path cannot recover the original logo from the document snapshot. Record for Phase 2 code verification and correction; do not silently treat it as implemented.


## 41. Persistence adapter parity audit summary

| Aggregate | Inspected mapping | Finding |
|---|---|---|
| Business profile | SQLite business.ts readBusiness/insertBusiness/updateBusiness/replaceSettings; browser business store; business profile application contract | All current profile fields map, with payment_details and invoice_preferences in business_setting. Single-business invariant enforced. No district_id. |
| Customer | SQLite customer.ts toStoredCustomer and CRUD; browser customers store; Customer application/domain contracts | name/contact/GST registration/address/state/pincode/notes/creditDays/active/timestamps map. No district_id. Migration 15 adds credit_days; legacy default behaviour is tested. |
| Product and saved rate | SQLite product.ts toStoredProduct/toSavedGstRate/writeProduct; browser products/savedGstRates; domain product types | Product fields and saved rate ownership map. Tax categories are controlled reference data. No statutory HSN/SAC catalogue. |
| Billing document | application BillingDocument/toDocument; SQLite document.ts readDocument/writeDocument; browser writeDocument/finalizeBrowserDocument | Most aggregate properties map to normalized SQLite columns/child tables or nested IndexedDB records. Confirmed missing SQLite logoReferenceSnapshot mapping. Legacy partial/paid statuses remain in type/schema. |
| Template | SQLite template.ts readTemplate/revision/custom-field operations; browser templates store; domain template model | Revision/default/section/field/custom-field/brand/font/density model represented. Arbitrary layout controls absent by design; no additional persistence field mismatch identified in the reviewed contract. |
| Customer receipt | SQLite customer-receipt.ts; browser customerReceipts; receipt identity snapshot | Receipt idempotency, identity snapshot and historical rendering are tested. Ordinary receipt PDF API exists; browser output UI absent. |
| Allocation and adjustment events | SQLite allocation.ts and payment-adjustment.ts; browser paymentAllocationEvents/paymentAdjustmentEvents | Append-only allocation/release/refund/reversal events; tests cover invariants and idempotency. |
| Customer payment activity | Application read model; SQLite and IndexedDB snapshot readers | Derived balances and event history are read from one consistent snapshot; separate downloadable statement absent. |

**Serializer trace disposition:** The core business, customer, product/saved-rate, document, template, receipt, allocation/adjustment and payment-activity aggregates have been traced to their principal adapter writers/readers and named tests. The confirmed cross-adapter mismatch is `logoReferenceSnapshot`. The document status enum/schema mismatch is a separate domain-contract issue. These exceptions remain open for Phase 2 code verification; this trace does not claim that SQLite and IndexedDB have identical physical schemas.


## 42. SQLite migration-to-requirement and test index

This index ties the ordered SQLite migration registry to the primary schema change, application area and available automated evidence. It is a trace index, not a substitute for reviewing each migration's DDL and rollback/upgrade behaviour.

| Version | Migration / source | Schema or requirement area | Primary automated evidence | Trace disposition |
|---:|---|---|---|---|
| 1 | `packages/persistence/src/state-ut.ts` | State/UT reference master used by business, customer and GST jurisdiction fields | `packages/persistence/src/state-ut.test.ts`; `packages/domain/src/state-ut.test.ts` | Implemented reference data; browser uses compiled domain constants |
| 2 | `packages/persistence/src/business.ts` | Business profile and `business_setting` key/value settings | `packages/persistence/src/business.test.ts`; `packages/domain/src/business-profile.test.ts` | Implemented; business settings stored differently in IndexedDB |
| 3 | `packages/persistence/src/customer.ts` | Customer master and business ownership | `packages/persistence/src/customer.test.ts`; `packages/domain/src/customer.test.ts` | Implemented; migration 15 adds credit days |
| 4 | `packages/persistence/src/product.ts` | Tax categories, saved user GST rates and product/service catalog | `packages/persistence/src/product.test.ts`; `packages/domain/src/product.test.ts` | Implemented; saved user rates are not statutory rate classification |
| 5 | `packages/persistence/src/document.ts` | Document header, items, charges and number series | `packages/persistence/src/document.test.ts`; `packages/application/src/document.test.ts`; `packages/domain/src/billing.test.ts` | Implemented; later migrations extend document snapshots and properties |
| 6 | `packages/persistence/src/gst.ts` | Versioned GST rules, tax rows, jurisdiction and reverse-charge metadata | `packages/domain/src/gst.test.ts`; `packages/domain/src/billing.test.ts`; `packages/persistence/src/document.test.ts` | Constrained calculation model; statutory determinations remain limited |
| 7 | `packages/persistence/src/template.ts` | Invoice templates, sections, fields and defaults | `packages/persistence/src/template.test.ts`; `packages/domain/src/template.test.ts` | Implemented; visual acceptance remains separate |
| 8 | `packages/persistence/src/custom-field.ts` | Template custom fields and document custom-field values | `packages/persistence/src/template.test.ts`; `packages/application/src/template.test.ts`; `packages/web/src/indexed-db.test.js` | Implemented in supported template/document workflow |
| 9 | `packages/persistence/src/customer-receipt.ts` | Customer receipt event records and idempotency | `packages/persistence/src/customer-receipt.test.ts`; `packages/web/src/indexed-db.test.js` | Implemented; browser UI workflow requires manual acceptance |
| 10 | `packages/persistence/src/allocation.ts` | Append-only receipt allocation and release events | `packages/persistence/src/allocation.test.ts`; `packages/web/src/indexed-db.test.js` | Implemented; statutory tax treatment is not inferred |
| 11 | `packages/persistence/src/payment-adjustment.ts` | Refund, receipt reversal and refund reversal events | `packages/persistence/src/payment-adjustment.test.ts`; `packages/web/src/indexed-db.test.js` | Implemented event model; manual workflow acceptance pending |
| 12 | `packages/persistence/src/receipt-identity-snapshot.ts` | Immutable receipt identity snapshot | `packages/persistence/src/customer-receipt.test.ts`; `packages/persistence/src/document.test.ts` where receipt rendering is covered | Implemented snapshot; receipt browser output UI not identified |
| 13 | `packages/persistence/src/document-due-date.ts` | Optional document due date | `packages/persistence/src/document.test.ts`; `packages/web/src/DocumentDirectory.test.jsx` | Implemented; customer credit-period suggestion is a separate browser rule |
| 14 | `packages/persistence/src/document-party-snapshot.ts` | Supplier and recipient party snapshots on issued documents | `packages/persistence/src/document.test.ts` | Implemented; historical output test verifies changed profiles do not rewrite saved identity |
| 15 | `packages/persistence/src/customer-credit-period.ts` | Customer credit days and due-date suggestion | `packages/persistence/src/customer.test.ts`; `packages/web/src/DocumentDirectory.test.jsx` | Implemented with zero-day legacy default |
| 16 | `packages/persistence/src/invoice-business-detail-snapshots.ts` | Payment details and invoice preference snapshots on documents | `packages/persistence/src/document.test.ts` | Implemented; logo reference is a separate property and confirmed SQLite gap |
| 17 | `packages/persistence/src/document-promotional-offers.ts` | Promotional-offer snapshots on billing documents | `packages/persistence/src/document.test.ts`; `packages/domain/src/billing.test.ts` | Implemented; snapshot and calculation coverage identified |

**Migration registry evidence:** `packages/persistence/src/migrations.ts` imports and registers versions 1–17 in sequence. `packages/persistence/src/migrate.ts` validates sequential versions, unique names, installed history and transactional application. `packages/persistence/src/migrate.test.ts` covers migration runner behaviour. The latest CI validation run verifies this test suite at the recorded commit; it does not prove upgrades against real customer databases.


## 43. Phase 1 task 1 close-out: requirement-to-code trace

**Disposition:** Complete for the current documented V1 scope and repository checkpoint.

The trace now covers:
- Original product requirements and capability requirements in docs/02, including document lifecycle, dates, numbering, GST, payments, templates, offline behaviour, updates, error handling and V1 acceptance.
- Completion workstreams and explicit acceptance criteria in docs/31, including A0–M12 disposition.
- Logical entities and migration-added schema in docs/04, with principal SQLite/IndexedDB writers/readers, physical representation differences and named tests indexed in sections 21 and 42.
- Architecture and platform boundaries in docs/03, 09, 11, 21–30 and 33–37.
- GST requirements and supported/unsupported scenario boundaries in docs/05, 13 and the GST supported-scenarios review.
- Invoice template, preview and output controls in docs/06 and related implementation records.
- Payments, advances, allocations, refunds, reversals, receipt snapshots and activity in docs/12–20.
- Historical design/implementation records in docs/01–40, with current status and supersession boundaries distinguished.

Requirements with no current implementation are explicitly classified as absent, deferred, constrained or unverified rather than assigned an invented code path. Confirmed implementation defects, including the SQLite `logoReferenceSnapshot` omission and document-status contract mismatch, remain visible as mapped gaps.

**Boundary:** This section records the close-out of Phase 1 task 1 (requirement-to-code trace). Tasks 2–5 are separately closed in §§46–49.


## 44. Test inventory and CI evidence checkpoint

A recursive GitHub tree scan at the current repository checkpoint found **45 test files** matching `.test.ts`, `.test.tsx`, `.test.js` or `.test.jsx`. All 45 are now explicitly referenced in this matrix, including `packages/app/src/shell.test.ts` for application-shell M0 status and schema health reporting.

Observed CI evidence must be kept commit-specific:
- Run `47793805284`, commit `9f3e88792cc23168fd165d6d1c6925e13d37a901`: **45 test files passed; 246 tests passed**. Typecheck, workspace build and browser build also completed successfully.
- Run `47793962053`, commit `d61639a2992e25bd183cac12cac6fd8a23677e50`: **44 test files passed; 245 tests passed; one test failed**. Failure: `packages/web/src/indexed-db.test.js`, “rejects a blocked database upgrade and closes the late connection”, assertion at line 1075 expected the late connection transaction call to throw. Typecheck and both builds were skipped after the test step failed.
- This single failure is recorded as observed evidence. It is not labelled a code regression or a flaky test without a same-commit reproduction/root-cause check.
- Later trace commits have separate CI runs. A successful run on an earlier commit does not validate a later commit; final baseline freeze requires a green run for the exact final commit.

**Task 2 status:** Complete for the evidence register. All 45 repository test files are inventoried and referenced; primary automated test files are mapped to PRD capability, QA, GST, database and migration requirement groups; absent/limited automated evidence is explicitly recorded in section 45; owner-observed manual evidence remains separate in section 16. This is a requirement-level evidence map, not an assertion-by-assertion coverage guarantee. Manual acceptance remains open wherever marked pending.

## 45. Explicit missing-test and limited-test evidence register

The following requirements must not be upgraded to “tested” based only on adjacent unit/component tests:

| Requirement / behaviour | Current automated evidence | Missing or limited evidence | Disposition |
|---|---|---|---|
| Complete first-run-to-offline-recovery journey (PRD §16 / §22) | Separate package/domain/browser unit and component suites | No single end-to-end test runs setup, catalog, GST invoice, output, payment, backup/restore and offline recovery as one user journey | Integration acceptance test absent; manual journey required |
| Browser customer receipt print/PDF UI (PRD §6, docs/19) | Application receipt export/PDF tests; PaymentsDirectory test distinguishes ordinary receipts from statutory vouchers | No browser UI action test proving receipt print/PDF is wired and usable | UI integration not evidenced |
| Payment-state/document-lifecycle separation (PRD §7, §11) | Payment activity tests prove derived balance/read-model behaviour | No dedicated test rejects partial/paid as document statuses; type/schema still permit legacy values | Contract test and code/schema correction absent |
| SQLite logoReferenceSnapshot round trip | Browser IndexedDB document tests preserve full aggregate; preview tests cover saved rendering | No SQLite persistence test for the property because the SQLite mapping is absent | Confirmed implementation gap; no test |
| Future-date statutory policy and historical-import workflow (PRD §20, docs/13) | Date/FY calculation tests cover saved document dates and numbering | No future-date legal policy enforcement or historical-import workflow test | Requirement constrained/not implemented; no test expected until owner/practitioner decision |
| Application Updates component UI (PRD §14 / M10) | packages/web/src/pwa-updates.test.js covers update service; service-worker tests cover cache/update behaviour | No dedicated ApplicationUpdates.jsx component test | Service tested; UI test absent |
| Real browser/device PWA install/offline/update/recovery (PRD §13–14, M10) | Service-worker and update unit tests | No test evidence from the declared Windows/Android/iOS/iPadOS/macOS browser/device matrix | Automated real-platform evidence absent; manual acceptance required |
| Template visual fidelity, pagination, typography and layout (docs/06) | Domain template, preview and PDF tests; PDF text/structure assertions | No screenshot/visual-regression comparison against approved invoice specimens across devices/printers | Structural tests only; visual acceptance absent |
| GST legal classification and practitioner sign-off (docs/05, docs/13) | Explicit-input GST calculation tests and supported-scenario review | No automated legal place-of-supply/HSN-SAC/RCM applicability determination; practitioner evidence not recorded in required form | Legal determination intentionally constrained; practitioner sign-off absent |
| General audit trail, district, app settings | No implementation | No schema/repository/UI/tests | Not implemented; not a V1 completion claim |
| Backup passphrase loss, browser eviction comprehension and user recovery understanding | Backup warnings and error-path tests | No user-comprehension study or real-browser storage-eviction acceptance | Manual usability evidence absent |

**Interpretation:** “No test” can mean a missing test for an implemented path, a deliberately unimplemented requirement, or a real-world behaviour that cannot be proven by unit tests. Each case is classified above. No test is invented for a deferred or legally unresolved feature.



## 46. Phase 1 task 2 close-out: test evidence disposition

**Disposition:** Complete for the requirement-level evidence register.

For each traced requirement group, docs/40 now records the relevant automated test file(s), owner-observed manual evidence where available, and explicit missing/limited evidence where no suitable test exists. The inventory includes all 45 test files found in the repository tree. Sections 7, 14, 18, 23–32, 33, 42, 44 and 45 provide the evidence map.

The CI record is commit-specific. The last completed green run at the time of this entry is run `47796086358` for commit `ef64b519ce59d8bdcdfd0add9199fe387047867f`; later task-closeout commits must receive their own completed run before the baseline can be frozen. One prior run (`47793962053`) recorded a single failed IndexedDB blocked-upgrade test; the exact test and 245/246 result are preserved in section 44.

**Boundary:** This section records the close-out of Phase 1 task 2 only. It does not mean the application has passed manual acceptance. Tasks 3–5 are separately closed in §§47–49.


## 47. Phase 1 task 3 close-out: gap and conflict classification

This register distinguishes implementation defects, constrained capabilities, absent/deferred scope, owner decisions, unverified observations and release/acceptance gates. “Open” does not automatically mean “implement now”; work remains subject to the agreed phase sequence and approved scope.

| ID | Finding | Classification | Evidence / current disposition | Next gate |
|---|---|---|---|---|
| GAP-01 | SQLite omits BillingDocument.logoReferenceSnapshot read/write mapping while IndexedDB preserves it | Confirmed implementation defect | Sections 39–41; docs/38 | Phase 2 code verification and regression test |
| GAP-02 | DocumentStatus type and SQLite CHECK permit legacy partial/paid values despite derived payment status contract | Confirmed type/schema contract defect | Section 35; docs/31 | Phase 2 code verification and migration/test decision |
| GAP-03 | Hosted PDF download/share actions fail with a dynamic-import module fetch error | Owner-observed runtime defect; root cause unverified | Sections 16, 19; docs/38/39 | Phase 2 reproduce on exact deployed commit and diagnose |
| GAP-04 | Invoice preview is vertically stacked/pipe-delimited and print output has not been inspected | Owner-observed output defect / acceptance blocker | Sections 16, 19; docs/38 | Phase 2 source verification, then manual visual acceptance in Phase 3 |
| GAP-05 | GSTIN was rejected in owner's hosted session, but exact input and message were not retained | Unverified observation | Section 16; docs/38 | Phase 2 reproduce with controlled valid/invalid examples |
| GAP-06 | Place-of-supply selector was not discoverable to owner in hosted session, although source contains the workflow field | UX/discoverability concern; runtime build association unverified | Sections 16 and 19; docs/38 | Phase 2 verify source/build, Phase 3 user acceptance |
| GAP-07 | GST engine accepts user-entered rate and explicit place of supply; it does not legally determine place of supply, HSN/SAC rates or RCM applicability; cess is rejected | Partial/constrained capability | docs/05, docs/13 and GST scenario review; section 9 | Keep unsupported cases constrained; practitioner evidence before compliance claim |
| GAP-08 | Future-date rejection and historical-import workflow are not enforced | Not implemented / policy decision pending | docs/13; section 27; section 45 | Owner/practitioner decision before code is authorized |
| GAP-09 | Browser UI does not expose receipt print/PDF even though application export/PDF modules exist | Partial implementation / product-scope decision | docs/17–19; sections 11, 38, 45 | Owner decides V1 requirement before UI implementation |
| GAP-10 | Credit/debit note workflows and statutory tax effects are not authorized/implemented | Deferred pending product and practitioner decision | docs/02, 12, 13, 16, 31; section 13 | Explicit owner/accountant/practitioner approval |
| GAP-11 | Template controls do not include arbitrary alignment, borders, logo placement, date/number formatting or page-behaviour design | Partial capability; broader layout designer not implemented | docs/06; section 25 | Keep current boundary unless owner approves expansion |
| GAP-12 | PWA install/offline/update/recovery has code and unit tests but no real-device/browser acceptance | Implemented foundation / manual acceptance pending | docs/33/34; sections 14, 18, 45 | Phase 3 platform acceptance |
| GAP-13 | Backup encrypts exported files, not live IndexedDB records; browser storage may be evicted | Known data/security limitation | docs/36; section 45 | Security/product risk acceptance and user guidance before public release |
| GAP-14 | One business profile is enforced per local browser installation | Implemented constraint / owner decision pending | Browser business repository; docs/34; section 20 | Owner confirms single-business V1 scope or approves change |
| GAP-15 | District, app_setting and general audit_event concepts in docs/04 are absent from current schema/adapters | Not implemented / conceptual-model exclusions | Sections 21, 36, 42 | Explicitly exclude from V1 or approve future scope |
| GAP-16 | Cloud sync, cloud backup, authentication, subscriptions, payment gateway and Admin Control Centre are absent | Deferred / commercial-scope decision | docs/31, 34, 37, 38, 39 | Decide private pilot versus public/commercial V1 |
| GAP-17 | Desktop installers are not part of V1 | Deferred by explicit product-owner decision | Issue #59; docs/34/37 | No work unless separately approved |
| GAP-18 | Canonical hosting, actual deployed URL/commit, signing ownership, support and incident owner are not verified/assigned | Release/operations blocker | docs/34/35; section 20 | Owner assigns and verifies before external acceptance/release |
| GAP-19 | Release manifest remains 0.0.0-dev and unsigned; production release metadata incomplete | Release-readiness blocker | docs/33/34/38; section 34 | Release owner supplies approved version, date, compatibility and integrity/signing plan |
| GAP-20 | Qualified GST practitioner review is reported but reviewer, amendment cutoff, scope, findings and approval are not recorded | Compliance evidence gap | docs/05/13/31/34/39 | Record review evidence before GST compliance sign-off |
| GAP-21 | Intermittent CI history includes one failed IndexedDB blocked-upgrade test on run 47793962053, with 245/246 tests passing; later commits have green runs | Test-stability observation, not root-caused | Section 44 | Same-commit reproduction/root-cause only if repeated; exact final commit CI must pass |

**Task 3 disposition:** Complete. The known findings are classified in this matrix. Task 4 cross-document reconciliation is separately closed in §48 and task 5 baseline freeze in §49. Owner/practitioner decisions remain explicit gates, not silent implementation assumptions.


## 48. Phase 1 task 4 close-out: cross-document reconciliation

**Disposition:** Complete for the current documentation baseline, with unresolved owner/practitioner decisions preserved as explicit gates rather than silently resolved.

Reconciliation completed across the governing document groups:
- **docs/01–11:** original product, PRD, architecture, database, GST, template, distribution, roadmap and technology baselines retained with current-status addenda. The PWA-only V1 decision, SQLite plus IndexedDB adapter split, constrained GST scope, template-control limits, current PWA lifecycle and working product-label status are aligned.
- **docs/12–20:** payment/advance/allocation/refund/reversal and receipt snapshot/application-export implementation is distinguished from statutory voucher automation, credit/debit-note workflows and browser receipt-output UI. Historical “not implemented” audit statements are labelled as historical checkpoints.
- **docs/21–30:** W1/W2 planning and audit documents are treated as historical implementation snapshots where later merged work supersedes them. They are not used as current release status.
- **docs/31–40:** completion scope, acceptance runbook, PWA lifecycle, hosting proposal, backup/recovery, architecture evolution, current implementation register, reconciliation authority and traceability evidence are aligned. CI status and current implementation statements were corrected where stale.
- **README:** remains an index, now points to the reconciliation/evidence baseline and identifies Fledge Billing as a working label, not founder-approved final branding.

**Reconciled conflicts:** backup schema/store count; logical versus physical database entities; payment-event model evolution; SQLite/IndexedDB responsibilities; PWA-only distribution; historical M4/W1/M8 status statements; current CI status; product-label approval status. Each is either corrected in its governing document or explicitly identified as a historical snapshot.

**Still-open decisions are not treated as unresolved documentation contradictions:** commercial versus private-pilot account scope; single versus multiple businesses per local installation; credit/debit-note V1 scope; receipt PDF UI requirement; future-date/historical-import policy; qualified GST-practitioner approval evidence; hosting/signing/support ownership; minimum OS/browser floors; final product name approval.

**Link evidence:** the earlier full documentation scan recorded zero broken relative Markdown links across the numbered documentation set and GST scenario review. A subsequent targeted scan of seven updated authority/PRD/matrix files checked 102 relative links and found zero broken links. Newly added cross-references in docs/08, 10, 12, 17 and 39 point to existing repository documents.

**Boundary:** This closes Phase 1 task 4. Task 5 remains open until the final documentation pack is frozen, the exact final repository commit is verified, and CI passes on that same commit. No code-verification or manual-acceptance phase is authorized before task 5 is complete.

## 49. Phase 1 task 5 close-out: frozen documentation baseline

**Disposition:** Complete. Documentation reconciliation baseline v1.0 is frozen as of 7 December 2026.

The frozen baseline consists of:
- This requirement-to-code and test-evidence matrix, including implementation classifications, known gaps, manual observations and source-document reconciliation.
- docs/39, which defines authority order, current decisions, historical supersession and change control.
- The reconciled governing specifications and acceptance documents in docs/01–38, plus README and the GST supported-scenarios review.
- The eight-document foundation pack, with its authority note identifying the full GitHub repository as the live source of truth.

The repository-wide documentation link scan previously found zero broken relative Markdown links across the numbered documentation set and GST scenario review. The final targeted scan of seven updated authority/PRD/matrix files checked 88 relative links and found zero broken links. All 45 repository test files are indexed; test evidence and gaps are classified separately from manual acceptance.

**Validation boundary:** The freeze-candidate commit 8be6070f027156bb0cf1352fcd04b54cff0c222f passed CI run 47796941386, including 45 test files / 246 tests, typecheck, workspace build and browser build. The final status commit and its own CI run are recorded in the accompanying project handover. This documentation freeze does not close the open engineering defects, GST practitioner evidence, product-owner decisions, real-browser acceptance or release gates in docs/34, docs/38 and docs/39.

**Change control:** Any subsequent change to code, product decisions, tests, manual evidence or specifications creates a new baseline revision. Update docs/38 and docs/40, record the relevant commit/PR and test evidence, and do not silently alter this frozen v1.0 record.
