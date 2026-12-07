# Architecture evolution: SQLite foundation to browser-first PWA

**Document ID:** ARCH-EVOL-001  
**Version:** 1.0  
**Status:** Reconciled architecture record  
**Prepared:** 7 December 2026  
**Repository:** `Rajangenzales/fledge-billing`  
**Related specifications:** `03-architecture.md`, `04-database-design.md`, `09-technology-stack.md`, `22-w1-browser-compatibility-and-repository-audit.md`, `23-w1a-async-repository-and-transaction-contract.md`, `24-w1c-browser-safe-entry-and-bundle-guard.md`, `29-w1h-final-async-boundary-audit.md`, `30-w2-indexeddb-foundation-and-local-setup.md`, `33-m10-pwa-lifecycle.md`, `36-m9-backup-recovery.md`

## 1. Purpose

The original architecture documents describe the initial application foundation and its SQLite persistence path. Subsequent implementation work added asynchronous repository contracts, a browser-safe application entry, IndexedDB persistence and an installable PWA.

This document explains that evolution. It does not erase or rewrite the original design history, and it does not claim that the SQLite and browser adapters have identical operational characteristics.

## 2. Architectural direction that remains unchanged

The following principles continue across both execution environments:

- Domain rules and financial calculations remain outside UI components.
- Application use cases coordinate domain operations and persistence through repository boundaries.
- Persistence-specific details stay inside adapters.
- Financial writes that must succeed together use transaction boundaries.
- Finalized documents and receipt-time identity snapshots preserve historical values.
- Payment balances and status are derived from source events and allocations.
- Templates control presentation, not financial calculations.
- GST calculations remain in the domain engine and use explicit, versioned rule structures.
- Network services are not hidden dependencies for routine local billing.

## 3. Original SQLite-backed foundation

The initial architecture and database design establish SQLite as the persistence implementation for the Node application shell.

At the repository level, the principal areas are:

- `packages/domain`: money, billing, GST, product, customer and template rules.
- `packages/application`: use cases, document/payment workflows and PDF generation.
- `packages/persistence`: SQLite database access, migrations and repositories.
- `packages/app`: Node application shell and command-line entry.

The SQLite implementation and its migration history remain part of the repository. The browser transition does not authorize deleting or silently replacing this path.

## 4. Browser architecture added later

The browser work introduced a separate runtime and persistence path:

- `packages/web`: React/Vite browser application, browser persistence, backup and PWA lifecycle.
- IndexedDB stores browser-local business profiles, customers, products, saved GST rates, documents, templates, receipts, payment/allocation/reversal events and logo assets.
- Browser-facing repository operations are asynchronous.
- The web entry point uses browser-safe application modules and is guarded against accidental inclusion of Node-only dependencies.
- The PWA service worker caches the application shell and selected static assets; business records remain in IndexedDB.

The browser implementation reuses platform-independent domain and application logic where the dependency graph permits it. It does not use SQLite as the browser's live record store.

## 5. Persistence boundary and transaction expectations

The asynchronous repository and transaction contracts are the seam between application workflows and persistence adapters.

The browser adapter must preserve the same business invariants expected by the application layer, while respecting IndexedDB's transaction lifetime and atomicity rules. A transaction must not be treated as interchangeable with a SQLite transaction merely because both expose repository operations.

The two adapters therefore require their own persistence tests:

| Concern | SQLite path | Browser path |
|---|---|---|
| Storage engine | SQLite | IndexedDB |
| Runtime | Node application shell | Browser PWA |
| Schema evolution | Explicit SQLite migrations | IndexedDB versioned upgrade path |
| Transaction semantics | SQLite transaction boundary | IndexedDB transaction lifetime and completion/abort |
| Durability risks | Local database/file lifecycle | Browser storage clearing, eviction, quota and device loss |
| Recovery | Database-level operational procedures | Encrypted export and validated restore |
| Verification | Repository and migration tests | Browser repository, upgrade, reload and real-browser tests |

Do not infer that a test against one adapter proves the other adapter's behavior.

## 6. V1 distribution decision

The approved V1 distribution is PWA-only.

- Users install through a supported browser while online.
- The first successful online load and required asset caching are prerequisites for the documented offline shell behavior.
- Core local billing is intended to work offline after successful initial asset caching.
- First-load offline installation is not supported.
- Desktop installers and cloud synchronization are deferred and require separate approval.
- SQLite remains preserved in the repository; its continued role in the Node shell must not be confused with the browser PWA's IndexedDB persistence.

The detailed PWA lifecycle, supported browser/OS matrix and release gates remain in `33-m10-pwa-lifecycle.md`.

## 7. Data protection boundary

M9 backup encrypts the exported backup file using AES-GCM-256 with a PBKDF2-SHA-256-derived key. It does not encrypt live IndexedDB records. Browser storage may be cleared or evicted, so independent backups remain necessary.

Backup format version 1 currently records IndexedDB schema version 6 and eleven stores. Restore also accepts the specific schema-v5 legacy payload that lacks `logoAssets`, adding that empty store during validation. Other schema mismatches are rejected. This is a narrow compatibility conversion, not a general migration mechanism.

See `36-m9-backup-recovery.md` for the user-facing procedure and compatibility limits.

## 8. Constraints and unresolved verification

This architecture record does not establish:

- That the two persistence adapters have complete feature parity.
- That every browser transaction/upgrade failure mode has been manually tested.
- That live IndexedDB data is encrypted at rest by the backup mechanism.
- That production hosting, artifact signing or operational ownership is complete.
- That every supported browser/OS combination has passed installation, offline, update and recovery acceptance.
- That the application is production-ready.

These claims require implementation inspection and the acceptance evidence defined by `34-v1-acceptance-runbook.md`.

## 9. Change-control rule

Future changes must preserve the separation between domain/application logic and runtime-specific adapters. Any proposal to remove SQLite, introduce cloud synchronization, package a desktop installer, or change the PWA-only V1 decision requires an explicit architecture/product decision and corresponding migration, security and acceptance analysis.
