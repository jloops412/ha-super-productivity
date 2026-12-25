# Lean engineering workflow — v1

This supplements, never overrides, the existing project mandate, safety, privacy, review and release gates. Use it proportionally; it is a way to deliver, not a demand for paperwork.

## A — Durable project context (AStack-inspired)
Before editing, read the authoritative current status/decisions, backlog or issue, release/rollback record, and applicable scope-specific docs. Record the exact working base and evidence for the claimed live/released state; if unknown, say unknown. Keep decisions and status in their existing canonical places, cite receipts and update meaningful changes on completion. Never put private user/customer data, keys or unredacted logs in repository records.

## M — Engineering discipline (MStack-inspired)
Write short, observable acceptance criteria. Reproduce a bug before fixing it where feasible; isolate the smallest failing path, make a minimal maintainable change and add a focused regression test. Prefer existing architecture and actual entry-point behavior over speculative abstractions or mocks. Distinguish simulator checks from real integration.

## P — Scoped execution (PStack-inspired)
A named integration owner tracks each bounded lane, base, files, dependencies and acceptance. Delegate only truly independent work on isolated branches/worktrees, not a shared dirty checkout; preserve other agents' changes and recheck the integration base before handoff. Budget work by risk, avoid repeated checks, and require independent review for high-risk changes when available; identify any missing review rather than claiming one occurred.

## G — Review and release evidence (GStack-inspired)
Review scope, diff and risk. Run the smallest appropriate checks through the actual user entry point and gather higher-risk, integration, security or device evidence as needed. Distinguish prepared/staged, built, merged, deployed/released, and verified. A passed build or a merged PR never proves production acceptance. Record exact commands, relevant check results, known limitations, commit/tag, release receipt and exact known-good rollback for a release. Do not trigger paid or external production actions without authorization. If checks/approval are unavailable, explicitly hold the affected gate and preserve a reversible path.

## Fast lane and handoff
- Small, low-risk changes: issue or task → acceptance → narrow diff → relevant check → concise evidence; no unnecessary branch ceremonies, ADR or build.
- Higher-risk changes (public releases, physical hardware, live data, auth/security, payments, migration): explicit owner, plan/risks, test environment, review, authorization and rollback plus actual-entry-point verification before reporting completion.
- At handoff: issue/task; base/head; changed scope; acceptance and commands/results; current release state; open limitation or decision; next action/owner. Keep this concise and link existing canonical evidence instead of duplicating project status.

## Project source of truth and acceptance
- Start with [README](../README.md), current GitHub issues/PRs, implementation under `custom_components` / `sp-plugin`, and release/tag history. Treat packaged ZIP, source and installed versions separately.
- For HA integration changes verify setup/reload, task read and bounded test-task actions, polling plus webhook reconciliation (including duplicates/reconnects), unavailable SP recovery, and stable entity mappings. For SP plugin changes verify installed desktop plugin against a disposable HA setup: theme, rule filters, settings, service handling, token migration and only intended action delivery. For documentation-only changes inspect the actual links and scope instead.
- Do not publish access tokens, task text, private IPs, webhook identifiers or household automation/device logs. Use synthetic tasks and stub services first; no household device action, live task mutation, network configuration change, HACS upgrade or release without authorization. Verify real path in an approved test environment, not just a mocked API. Keep generated ZIP and source in sync for a release; record previous known-good versions.
