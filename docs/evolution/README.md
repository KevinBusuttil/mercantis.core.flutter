# Atlas evolution — Core responsibilities

**Current priority — 31 December 2026:** Team app/backend delivery first.
Follow the [Team delivery plan](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/team/TEAM_FIRST_DELIVERY_PLAN.md); Team RC/GA precede deferred
Solo release work. Preserve shared correctness and Solo's independent/offline,
non-finance-user requirements. This priority change does not complete any
release or device/pilot gate.

The canonical documents now live in the integrated Atlas Solo application, with an identical versioned copy in Atlas Team:

- [Architecture revision 0.9](https://github.com/KevinBusuttil/neuradix.atlas.solo.flutter/blob/main/docs/evolution/BTL_Rust_ERP_Architecture_v0_1.md)
- [Implementation plan revision 1.7 — M0 and P0–P7](https://github.com/KevinBusuttil/neuradix.atlas.solo.flutter/blob/main/docs/evolution/Neuradix_Atlas_Evolution_Implementation_Plan.md)
- [Retained accounting baseline and ACC cases](https://github.com/KevinBusuttil/neuradix.atlas.solo.flutter/blob/main/docs/evolution/ACCOUNTING_BASELINE_CASES.md)
- [Claude Code Phase 0 prompt](https://github.com/KevinBusuttil/neuradix.atlas.solo.flutter/blob/main/docs/evolution/CLAUDE_CODE_PHASE_0.md)

Maintain the shared documents in Solo and port them to Team; do not introduce independent copies here. The existing [Core architecture](../../ARCHITECTURE.md) describes the implementation baseline. The new shared Rust core and native bridge are targets to validate incrementally, not already implemented replacements.

## Revised application ownership — 31 December 2026

Each new edition repository contains one complete Flutter app, including the
former Core engine/UI and Hub application source:

- [Atlas Solo](https://github.com/KevinBusuttil/neuradix.atlas.solo.flutter): independent local/offline app for owners without finance training.
- [Atlas Team](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter): distinct business, accountant and CFO interfaces with the existing server authority.
- [Consolidation evidence](https://github.com/KevinBusuttil/neuradix.atlas.solo.flutter/blob/main/docs/evolution/CONSOLIDATION_STATUS.md): exact source revisions, implementation and validation limits.

Solo must be operable without a finance person, including setup, corrections and
preparing reports for an external accountant. Team's fuller financial language
must remain approachable. UI simplification never weakens accounting integrity.
The Rust evolution and complete owner-usability acceptance remain separate work.

This repository retains the historical framework source and Git history. New runtime/UI changes belong in `lib/platform/core` and `lib/platform/core_ui` in both edition apps. The inventory responsibilities below apply to those integrated locations; consult this repository to establish provenance and compatibility.

## Phase 0 responsibilities

Inventory DocTypes/metadata, custom fields and property setters, lifecycle commands, permissions, workflow/expression rules, local SQLite schemas and migrations, numbering, audit, sync, backup/restore and generated UI. Map these to current tests and the integrated apps' actual usage. Capture version/persistence contracts and known limitations.

Include the retained accounting baseline's ACC-01–ACC-09 cases: local physical/financial links, cost provenance, count cutoff/differences, write-downs, stock-to-GL reporting and historical import contracts. Record actual behaviour and gaps separately. Future accounting controls must execute locally with the same simple Solo journeys; P0 does not implement new postings, reports or an importer.

Contribute current Team-first evidence to Team's `docs/evolution/phase-0/` catalogue with exact integrated-app revisions. Put runtime fixtures in each app's `test/platform` when appropriate; link it from the canonical evidence. Existing test outcomes, static inspection and real-device observations must be distinguishable.

Capture whether physical/financial cost bases and individual dated adjustments survive with UI detail hidden, local restart and offline backup/restore. Their internal retention is mandatory for applicable new paths; the ordinary cost view remains simple and detail is optional.

Include R01–R15, M01–M06 and C01–C10 with N1–N5 from plan revision 1.7. Capture local line identities, signed quantities, independent goods/credit/payment progress, return limits, cost lineage and current user labels. Positive sale and negative return lines must remain on one normal sales order; net totals cannot erase gross work or make expected returns available stock.

For the closing target, capture local canonical value entries, original movement/source links, exact GL allocations, run/batch identity and effective/recorded report bases. Posted zero-quantity adjustments must appear in the ordinary ledger with reproducible before/adjustment/after values. N5 keeps 12 units and changes stock value €116 → €136. Record actual behaviour and gaps; later P2.6/P3.7/P4.8/P6.6 implement the new contract. Original rows, atomic adjustment batches, retries, exports and offline restore remain protected.

P0.4–P0.7 also contribute source-neutral adoption contracts, a core/capability/adapter/extension map and familiar accounting vocabulary. Use synthetic independent book profiles; customer mappings and migration handover plans remain separate.

## Requirements throughout the evolution

- Preserve existing functioning metadata, customisation, UI and local-runtime features.
- Use familiar receipt/delivery, invoice/credit, payment and cost-adjustment language. Internal stage flags must not become extra choices in ordinary user workflows.
- Keep Solo simple, standalone and fully usable offline. Installed rules, definitions and required assets remain local; no backend, container, cloud account or periodic online validation becomes necessary for bookkeeping.
- Keep Flutter and existing simple journeys. Optional complexity follows the business workflow, not an edition upgrade.
- Adopt embedded Rust components gradually after native packaging and offline parity checks. P0 does not implement that bridge or a schema conversion.
- Preserve historical totals, IDs/numbers, attachments, customisations and recoverable backups. New algorithms must not silently rederive posted history.
- Use targeted baseline checks. Do not change dependency pins, runtime code or CI configuration merely to execute P0.
