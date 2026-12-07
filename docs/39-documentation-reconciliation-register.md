# Documentation reconciliation register

**Status:** Phase 1 reconciliation in progress; final baseline freeze pending  
**Date:** 7 December 2026  
**Repository:** `Rajangenzales/fledge-billing`  
**Purpose:** Establish document authority, resolve stale specifications, and prevent historical implementation notes from being mistaken for current product scope or release evidence.

## 1. Authority order

When documents appear to conflict, use this order:

1. **Current product/release truth:** [31 Product Completion PRD V1.1](./31-product-completion-prd-v1.1.md), [38 Current Implementation Status & Evidence Register](./38-current-implementation-status.md), and [34 V1 Acceptance Runbook](./34-v1-acceptance-runbook.md).
2. **Current architecture and runtime boundaries:** [37 Architecture Evolution](./37-architecture-evolution.md), [33 M10 PWA Lifecycle](./33-m10-pwa-lifecycle.md), [36 M9 Backup & Recovery](./36-m9-backup-recovery.md).
3. **Current GST capability boundary:** [GST Supported Scenarios Review](./gst-supported-scenarios-review.md), with unresolved statutory/product decisions in [13 M8-01 Decision Record](./13-m8-01-gst-compliance-and-product-decisions.md).
4. **Detailed domain and engineering contracts:** documents 12–30, read with their explicit status, scope and supersession notes.
5. **Original approved product baselines:** documents 01–11. These preserve intent and design history. Their requirements are not proof of implementation and must be read with the reconciliation addenda appended on 7 December 2026.

The README is an index and summary, not the authority for detailed status. GitHub issues are execution records, not substitutes for specifications or acceptance evidence.

The [40 Requirement-to-Code Traceability Matrix](./40-requirement-traceability-matrix.md) is the working crosswalk for requirements, code paths, automated tests, manual evidence and open gaps. It is an evidence index, not a replacement for the governing specifications. **Phase 1 tasks 1 and 2 are complete** as recorded in docs/40 §§43 and 46: requirement-to-code trace, and requirement-level automated/manual/missing test evidence disposition. **Phase 1 task 3 (gap/conflict classification) is complete** as an evidence inventory in docs/40 §47. Task 4 (cross-document reconciliation) is complete as recorded in docs/40 §48. Task 5 (final baseline freeze) remains open.



**Latest verified CI checkpoint (7 December 2026):** Commit `8457e7d0209d1de334cbebc732736272d35823d6` passed CI run `47795342051`. The latest subsequent formatting-only commits for README/docs/02/docs/31 were still running when this register was updated; verify their runs before final baseline freeze. Phase 1 tasks 1–3 are complete as recorded in docs/40 §§43, 46 and 47. Task 4 (complete cross-document reconciliation) is complete in docs/40 §48. Task 5 (final baseline freeze) remains open until the exact final commit and CI result are verified. Product, acceptance, practitioner and release gates in section 5 remain open regardless of the eventual documentation freeze.

## 2. Current decisions that override earlier ambiguity

- **Distribution:** V1 is PWA-only. Desktop installers are deferred and require separate approval.
- **Offline:** Initial installation requires an online load. Core local billing is intended to work offline after successful initial asset caching. First-load offline installation is unsupported; lazy-loaded assets are offline-capable only after fetched.
- **Persistence:** The Node runtime retains SQLite and its migration history. The browser PWA uses IndexedDB. These are separate adapters with different schema/transaction mechanics; neither silently replaces the other.
- **Cloud services:** Cloud synchronization, cloud backup, account services, subscriptions, payment gateway and Admin Control Centre are not implemented in the current baseline and require separate scope/approval.
- **Backup:** Encrypted local export and validated atomic restore are implemented for backup format v1 / IndexedDB schema v6 across eleven stores; a narrowly defined schema-v5 compatibility conversion supports backups created before the logo-assets store was added. Backup encryption protects the exported file, not live IndexedDB records. Browser storage may be evicted.
- **GST:** The engine calculates a constrained set of scenarios using the user-entered rate and explicitly selected place of supply. It does not determine legal place of supply, classify HSN/SAC rates, or comprehensively determine reverse-charge applicability.
- **Document output:** Browser preview, PDF, print and share have implementation coverage, but manual output acceptance remains open. The owner observed a dynamic-import module fetch failure on both PDF download and share in the hosted workspace. Root cause is not established. Print dialog opens, but printed layout has not been accepted.
- **Security/commercial release:** Authentication, subscriptions, payment gateway and Admin Control Centre are not implemented. Their necessity for private pilot versus public/commercial V1 remains a product decision.
- **Product name:** The current repository/product label is not treated as founder-approved final branding. Rename only after explicit approval.

## 3. Document-by-document disposition

| Document group | Documents | Reconciliation result |
|---|---|---|
| Product foundation | 01–02 | Original vision and PRD retained; addenda point to current PWA-only distribution and completion/evidence documents. |
| Architecture and data | 03–04 | Original layered model and logical schema retained; addenda explain the SQLite plus IndexedDB adapter evolution. |
| GST and templates | 05–06 | Original design retained; addenda clarify limited GST implementation and incomplete visual output acceptance. |
| Distribution and roadmap | 07–08 | Original design/history retained; addenda make PWA-only V1 and newer status sources authoritative. |
| Technology and platform | 09–11 | Original stack/platform strategy retained; addenda distinguish current PWA from deferred cloud/desktop/account ambitions. |
| Payments and statutory decisions | 12–20 | Detailed domain and implementation records retained. Payment events/allocations/refunds/receipts/activity have implementation records; credit/debit notes and statutory voucher/tax effects remain gated. |
| Browser migration | 21–30 | W0–W1/W2 planning history retained; stale statements about missing service worker, document/payment stores and backup are superseded by later records. |
| Completion, release and traceability | 31–40 | Current completion plan, issue backlog, PWA lifecycle, acceptance runbook, hosting proposal, backup guide, architecture evolution, evidence register and requirement-to-code/test-evidence matrix (Phase 1 tasks 1–3 complete; final document reconciliation and baseline freeze pending). |
| GST scenario review | gst-supported-scenarios-review.md | Current constrained calculation scope and statutory limitations; not a compliance sign-off. |
| Reconciliation register | 39 | This document. |

## 4. Known stale or misleading statements corrected by addenda

- Older frontend planning documents (especially 21 and 30) describe an earlier point when document/payment persistence, backup and the PWA lifecycle were not yet implemented. Later delivery records supersede those statements.
- Older roadmap status in 08 and original backlog status in 32 are historical. Current implementation must be read from 31 and 38; manual acceptance from 34.
- Original architecture and technology documents describe SQLite as the local database. That remains true for the Node runtime only; browser PWA records use IndexedDB.
- Earlier platform documents discuss desktop installers, cloud sync, account and subscription capabilities as future platform directions. These are not approved V1 deliverables under the current decision.
- The backup feature is encrypted export/restore, not encryption-at-rest for the live browser database.
- The PRD's broad GST ambition is not the same as current automated legal determination. Use the constrained scenario review.
- PDF download/share implementation claims do not override the observed hosted-runtime failure. The defect remains open until root-caused and manually verified.
- The original docs/04 entity list is conceptual: `district`, `app_setting` and `audit_event` are not present in the inspected current SQLite/IndexedDB schema; `business_setting` exists in SQLite, and the original `payment` entity evolved into receipt/allocation/adjustment events.
- docs/06's broader layout controls are not all implemented. Current template customization is limited to protected sections/fields, labels/order/visibility, custom fields, brand colour, limited font choice and density; no unrestricted layout designer exists.
- docs/13's future-dated invoice and historical-import rules remain proposed and are not enforced by the inspected finalization path.
- docs/14's original implementation sequence is historical and superseded; docs/18–19 authoring-time test statements are superseded by current automated test evidence, while receipt print/PDF remains application-layer only without browser UI wiring.

## 5. Open reconciliation / evidence items

1. Record the qualified GST practitioner's identity/qualification, review date, sources/amendment cut-off, exact scope, findings and explicit approval. Until then, do not claim GST compliance sign-off.
2. Diagnose the hosted PDF module import failure using browser console/network evidence and the actual production build. Verify both download and share fallback.
3. Redesign and visually verify invoice output so the preview is a readable customer invoice, not a vertically stacked text dump; compare preview, PDF and print.
4. Complete real-browser/device testing for business setup, products, invoices, payments, backup/restore, PWA installation, offline use, update and recovery.
5. Resolve hosting ownership, public pilot versus commercial V1 scope, authentication/subscription requirements, support and operational ownership.
6. Preserve and test the narrow schema-v5-to-v6 backup compatibility conversion; define explicit conversion logic and tests for any future schema beyond v6.
7. Obtain founder approval of the final product name before any rename work.
8. Confirm and implement the proposed future-date/historical-import policy for GST invoices. Current finalization does not enforce future-date rejection or provide a dedicated historical-import workflow; see docs/13 and docs/40.
9. Resolve the legacy document status type/schema values `partial` and `paid`, which remain permitted even though payment settlement is required to be derived separately; see docs/31 and docs/40.
10. Resolve the SQLite/IndexedDB adapter gap for `logoReferenceSnapshot`: the SQLite document reader/writer omits the property while browser IndexedDB preserves it; see docs/38 and docs/40.

## 6. Change-control rule

A document is not current merely because it exists in the repository. When implementation or an owner decision changes:

- Update the relevant detailed specification.
- Update documents 31 and 38 when implementation status/evidence changes.
- Update document 34 when acceptance evidence or release gates change.
- Preserve historical records, but label superseded statements clearly.
- Record commit/PR, automated test evidence and manual evidence separately.
- Never convert an assumption, owner-reported fact, merged PR or passing unit test into a stronger claim than the evidence supports.

