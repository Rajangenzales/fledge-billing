# Current implementation status and evidence register

**Document ID:** IMPL-STATUS-001  
**Version:** 1.0  
**Status:** Evidence-based working baseline, not release sign-off  
**Prepared:** 7 December 2026  
**Repository:** `Rajangenzales/fledge-billing`  
**Authority:** Read alongside Product Completion PRD V1.1, the implementation backlog, GST supported-scenarios review and V1 acceptance runbook.

## 1. Purpose and evidence rules

This document consolidates the current implementation picture so that product planning, code verification and founder handover use the same baseline.

Status labels mean:

- **Implemented (automated evidence):** Relevant implementation and automated tests are recorded in the repository.
- **Implemented (manual verification pending):** Code exists, but required browser/device acceptance is not complete.
- **Partial / constrained:** Only a defined subset is implemented; limitations must remain visible.
- **Not implemented:** The repository documents the capability as absent.
- **Unverified:** Available evidence is insufficient to claim completion.

A merged feature, passing unit test, successful deployment status or visible screen is not by itself proof of end-to-end product acceptance.

## 2. Current baseline

The repository contains a domain/application foundation, a SQLite-backed Node path and a browser PWA path using IndexedDB. The browser workflows for business setup, customers, products, billing documents, templates and payments have implementation and automated-test coverage recorded in the project documents.

The local engineering baseline previously run by the project owner passed:
- `pnpm install --frozen-lockfile`
- `pnpm test` (45 test files, 246 tests at that baseline)
- `pnpm typecheck`
- `pnpm build`
- `pnpm web:build`

That baseline predates the latest documentation-only synchronization and is not a substitute for re-running validation after code changes.

During the 7 December 2026 documentation reconciliation, GitHub Actions CI passed on multiple documentation-only commits. One intermediate run failed at the test step after dependency installation; a subsequent run on a later documentation-only commit passed. The failed run's detailed log was not available through the connected repository view, so no root cause is assigned. The latest documentation changes still require a completed green CI run on the final reconciliation commit before baseline freeze.

## 3. Capability status

| Capability | Status | Evidence / remaining proof |
|---|---|---|
| Domain money and GST calculation engine | Implemented (automated evidence), constrained scope | Exact financial arithmetic and GST scenario tests exist. Legal classification and transaction-specific determinations remain outside the engine's verified scope. |
| Business setup and sector presets | Implemented (manual verification pending) | Browser UI and IndexedDB workflows are documented; verify setup, edit, reload, ownership and validation in real browser. |
| Customer management | Implemented (manual verification pending) | Browser persistence workflow exists; verify create/edit/deactivate/retrieve/reload and business scoping. |
| Products and saved GST rates | Implemented (manual verification pending) | Browser persistence workflow exists; verify editing, inactive states, rate references and reload. |
| Billing drafts and finalization | Implemented (automated evidence), manual verification pending | Draft/edit/finalize, date-based numbering, retries and snapshots are covered in code/tests; complete full browser journey and edge cases. |
| GST supported calculations | Partial / constrained | Explicit user-entered rate and selected place of supply. HSN/SAC rate classification, legal place-of-supply determination, RCM applicability, cess and several cross-border/transaction-specific cases are not automated. Practitioner review details are not fully evidenced in the record. |
| Templates and revisions | Implemented (manual verification pending) | Browser persistence, safe customization, custom fields, revisions and preview are recorded; verify realistic outputs and historical rendering. |
| Issued-document preview | Implemented, output quality incomplete | Canonical render model and preview exist. Current browser observation shows a linear text-like output with stacked labels and a pipe-delimited item row rather than a polished invoice table. |
| PDF download and share | Defect observed / unresolved | In the owner's browser session, both actions displayed a dynamic-import module fetch error referencing `packages/application/dist/pdf.js` on the hosted workspace origin. This is a runtime observation, not yet a root-cause diagnosis. |
| Browser print | Partially verified | Native print dialog opened with A4 portrait settings. Actual printed/PDF page layout and multipage correctness still need comparison. |
| PDF generation library | Implemented (automated evidence), font constraint | PDF tests cover A4, totals, tax breakdown, logo, long descriptions, pagination and snapshots. Built-in Helvetica may not cover Indian-language/special characters; visual/browser verification remains open. |
| Historical logo snapshot across SQLite/IndexedDB | Partial / confirmed adapter-parity gap | BillingDocument and browser IndexedDB preserve logoReferenceSnapshot, but inspected SQLite readDocument/writeDocument mappings omit it. A SQLite-saved issued document can lose its logo reference after reload; no SQLite regression test covers it. Track for Phase 2 code verification. |
| Receipts, advances, allocations, refunds/reversals | Implemented (automated evidence), manual verification pending | Browser payment event stores and financial-invariant tests are recorded. Verify complete user journeys, reload, retries and customer balances. |
| Customer payment activity | Implemented (manual verification pending) | Snapshot/read-model work is recorded; verify presentation and balances against source events. |
| Encrypted backup and restore | Implemented (automated evidence), manual verification pending | AES-GCM/PBKDF2 export and validated atomic restore cover eleven business-owned stores in current IndexedDB schema v6, with a narrow schema-v5 legacy compatibility conversion. Live IndexedDB records are not encrypted by this backup feature. |
| PWA install/offline shell | Implemented (automated evidence), manual verification pending | Manifest, service worker, shell caching and update flow exist. Real-browser/device installation and offline acceptance remain open. |
| PWA update lifecycle | Partial / release gates open | Compatibility and artifact hash checks are implemented; development version remains `0.0.0-dev`, production hosting/signing ownership and platform verification remain open. |
| Production hosting and release | Unverified / not release-ready | Deployment URL and deployed commit require direct verification. Previous hosting status is not proof of a working public app. |
| Authentication, subscriptions, payment gateway, Admin Control Centre | Not implemented | Must be explicitly scoped for private pilot versus public/commercial V1. |
| Desktop installer | Deferred from V1 | PWA-only V1 decision is recorded in issue #59 and acceptance runbook. Desktop packaging requires separate approval. |
| Cloud sync/cloud backup | Not implemented / deferred | Local encrypted file backup exists; cloud synchronization and account recovery are not part of the current V1 baseline. |

## 4. GST scope boundary

The current GST calculation engine uses the rate entered by the user and the explicitly selected place of supply. It calculates supported tax components from supplier jurisdiction and the selected place of supply.

It does not:
- Determine the legally applicable place of supply from the transaction facts.
- Validate HSN/SAC-to-rate pairings against an authoritative rate catalogue.
- Determine reverse-charge eligibility or exceptions.
- Calculate cess.
- Automate exports, imports, SEZ treatment or all cross-border/transaction-specific rules.
- Establish GST registration status or provide a complete statutory compliance determination.
- Enforce the proposed future-dated GST invoice rejection or provide a dedicated historical-import workflow; the current document finalization path does not establish these controls.

The supported-scenarios review remains the reference for this boundary. Do not describe the product as fully GST-compliant or a statutory tax adviser on the basis of calculation tests alone.

## 5. Document-output defect record

The project owner's manual browser run completed a synthetic GST invoice with:
- Quantity 2
- Unit rate ₹1,000
- User-entered GST rate 18%
- Tax amount ₹360
- Total ₹2,360
- An issued invoice number and saved customer/business snapshots

The browser preview displayed the invoice content as a narrow, vertically stacked text sequence. Item fields appeared as a single pipe-delimited line. When the owner clicked the PDF download/share actions, the page displayed a failed dynamic import for the PDF module at the hosted workspace origin. The native print action opened the system print dialog and offered A4 portrait output.

The owner also reported that a GSTIN value they believed was correctly formatted was rejected during business/customer setup, and they could not locate an explicit place-of-supply selector during that session. The exact GSTIN test value, validation message and browser build/commit were not retained, so neither observation can yet be diagnosed. Record them as unresolved owner-observed UI findings, not proof that all valid GSTINs are rejected or that the place-of-supply field is absent from the code. A later source inspection found an explicit place-of-supply field in the document workflow; the user-facing discoverability and actual hosted build still require manual verification.

**Current conclusion:** The invoice lifecycle reached finalization and print-dialog invocation in this test. PDF download/share are not accepted as working in this environment. Print layout is not yet accepted because the rendered page output has not been inspected.

**Not yet established:** Whether the PDF import failure is caused by an incorrect build artifact, missing hosted file, stale package output, workspace URL rewriting, deployment configuration or another runtime issue. Diagnose from browser console/network evidence and the actual production build before changing code.

## 6. Release blockers and acceptance gates

The following remain open before a V1 release claim:

1. Diagnose and repair the PDF module loading failure; verify download and share fallback.
2. Improve and visually verify invoice preview/PDF/print layout, including table structure, pagination, fonts and logos.
3. Complete business, customer, product, billing and payment manual acceptance using synthetic records.
4. Complete encrypted backup/restore acceptance in a clean browser profile.
5. Complete PWA installation, offline billing, update and recovery acceptance on the declared browser/OS matrix.
6. Resolve product-owner decisions still open in the acceptance runbook, including hosting, business-profile scope, support ownership and commercial/account scope.
7. Record qualified GST-practitioner review evidence and keep unsupported statutory determinations outside the accepted scope.
8. Verify production deployment URL and commit identity.
9. Resolve security and release requirements applicable to the approved release scope.
10. Run automated checks on the exact release-candidate commit and retain results.

## 7. Execution discipline

This register is an evidence index, not permission to fix every gap immediately. Implementation work should follow the approved execution plan and issue dependencies. During the current reconciliation and verification phase, record defects and their evidence; do not silently expand scope or start unrelated feature work.

Update this document when a capability's implementation or evidence status changes. Include the commit/PR, test evidence and manual acceptance reference where available.
