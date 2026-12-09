# Ask Halyard operational runbook

Status: Proposed; tabletop only.

A runbook guides the duty operator through what to check, isolate, recover and verify during an incident. The [readiness plan](production-readiness-plan.md#readiness-table) defines what must be verified before staff access. Use this runbook to rehearse the sequence and record decisions. Monitoring, control locations, contact routes, named duty owners and response targets still need confirmation. The actions below are [planned validation].

Customer Platform coordinates technical recovery. Customer Operations authorises reopening once the relevant verification and staffed fallback are in place. Customer Security must clear any suspected disclosure before reopening. If evidence or authority is missing, keep the affected path paused and use the existing Operations escalation channel for urgent guidance. See the [handover pack](handover-pack.md#responsibilities-and-coverage).

## 1. Retrieval outage

- **Symptom** — Search times out or returns an error. A successful search with insufficient approved evidence is a separate case.
- **First checks** — Check dependency health and recent application, prompt, model, index and permission configuration changes. Compare a synthetic health request with the failing request path.
- **Containment** — Pause the failing path and use the explicit degraded response. Stop repeated retries from adding load.
- **Recovery** — Restore the dependency or approved compatible configuration. Keep the Operations fallback available.
- **Verification** — Verify an authorised lookup with an accessible citation and denial for an unauthorised principal. Confirm that an injected outage still produces an explicit unavailable response and planned alert, while a successful empty search produces ordinary abstention. Customer Operations authorises reopening after Platform verification and fallback confirmation.
- **Escalation** — Platform duty coordinates recovery and requests Engineering support for a suspected change regression. Escalate signs of disclosure to Security using scenario 5.
- **Communications** — Tell staff search is unavailable and guidance could not be verified. Direct them to the existing Operations escalation channel. Record impact and next update without promising an unverified recovery time.

## 2. Stale source

- **Symptom** — Results cite a superseded version or omit an approved update. A deleted document or expired grant appearing in results may also indicate a disclosure.
- **First checks** — Confirm the canonical version with the policy owner. Compare the connector checkpoint, which marks the last confirmed source position, with completed and failed jobs and the active index manifest. Check for missed deletions or permission changes.
- **Containment** — Suspend the affected source and prevent stale answers. Escalate suspected disclosure using scenario 5.
- **Recovery** — Reconcile source and index. Replay a bounded range from a verified checkpoint, applying updates, deletions and revocations. Confirm idempotency so replaying a job cannot duplicate or resurrect a record. Advance the checkpoint after the work is durably reconciled.
- **Verification** — Verify current page citations, exclusion of superseded and deleted records, and denial after revocation. Customer Operations authorises reopening after Platform evidence, source-owner confirmation and Security clearance where applicable.
- **Escalation** — Page Platform duty through the agreed route. Consult the Operations policy owner and Engineering for source or replay failures.
- **Communications** — Tell affected staff that current guidance cannot be verified and direct urgent questions to Operations. Record the affected version and next review.

## 3. Queue backlog

- **Symptom** — Queue age or depth grows, jobs repeatedly fail, or source refresh falls behind.
- **First checks** — Compare arrival rate with successful processing rate. Inspect retry patterns, dependency saturation and whether a few failing jobs are blocking progress.
- **Containment** — Apply approved backpressure and retry bounds. Isolate repeatedly failing jobs for review. Suspend an affected source if freshness cannot be assured.
- **Recovery** — Correct the dependency or job failure first. Resume in bounded batches and reconcile from the last verified checkpoint. Increasing concurrency immediately can add contention and retries, reducing successful throughput.
- **Verification** — Verify that processing outpaces arrivals long enough to drain the backlog, retries are bounded and the index reflects current versions, deletions and grants. Customer Operations authorises any reopening after Platform confirms acceptable operating and freshness evidence.
- **Escalation** — Platform coordinates with Engineering and the affected source owner. Bring unresolved capacity needs to the sponsor through the agreed review route.
- **Communications** — Report affected refresh or lookup availability and the next update. Route urgent unresolved policy questions to Operations.

## 4. Model regression

- **Symptom** — Correctness, routing, citations or abstention deteriorate after a configuration change.
- **First checks** — Compare the active versions with the last approved release record and its evaluation manifest. Review the changed application, prompt, model, embedding and index settings, source snapshot and permission mapping.
- **Containment** — Freeze the rollout and disable affected paths. Use scenario 5 immediately for suspected disclosure.
- **Recovery** — Restore the compatible application, prompt and model versions together when needed. Restore a compatible embedding and index pair where required. Reconcile the restored snapshot and index against current source approvals, deletions and entitlements. Keep the paths disabled if a safe compatible set is unavailable. See the [handover configuration set](handover-pack.md#configuration-set).
- **Verification** — Record the restored versions and rerun the reviewed, versioned evaluation suite with its defined eligibility. Require the existing thresholds and individual release gates, including correct authorised citations and zero disclosure. Customer Operations authorises reopening after verification and applicable Security clearance.
- **Escalation** — Platform contacts the Engineering release owner, Operations and Security where applicable.
- **Communications** — Report the affected workflow, rollback status and verification still required. Give staff the Operations fallback for urgent guidance.

## 5. Suspected permission leak

> **Act immediately.** Disable affected retrieval paths and tools and block affected cache reads. If you cannot isolate the affected paths, pause all pilot access. Contain the issue before trying to reproduce it.

**Containment controls and access.** [planned validation] Record the exact location of the retrieval, tool, cache and pilot-access controls in the approved operator workspace. Location and access are pending. Confirm which primary and backup Platform duty roles may use each control. Rehearse access with both roles.

**If you cannot find or use a control.** Contact the authorised Platform duty lead or backup through the approved incident route for immediate assistance. Escalate the suspected leak to Customer Security in parallel. The contact and route details still need confirmation before pilot access.

**Evidence checklist.** After containment, record these details in the approved, access-controlled incident record:

- Request ID and time.
- Affected path, such as citation rendering.
- Active configuration versions.
- Redacted trace references.

Keep any restricted filename, screenshot or raw trace in approved restricted storage. Use only a non-sensitive summary and the incident ID in a general issue. Keep confidential content out of external tools and unrestricted logs.

- **Symptom** — Forbidden content or metadata appears anywhere in the service, including filenames, citations, tool output or traces. A plausible report is enough to contain first.
- **First checks** — After containment, use the evidence checklist above. In approved systems, compare current group membership and source entitlements with what the request, index and any cache used. Determine first exposure and scope during the Security-led review.
- **Containment** — Follow the immediate action above. Quarantine unsafe source or index state when needed.
- **Recovery** — With Security, verify the authoritative permission change, refresh group mappings and enforce revocation across sessions and derived stores. Invalidate affected caches or whole namespaces when scope is uncertain. The ADR defers reusable citation caching. Verify it is disabled as expected and check any other cache that might serve stale metadata. Repair or rebuild quarantined state against current sources, deletions and grants before considering restart.
- **Verification** — Run deterministic negative tests with known entitlements and fixtures. Check denial for Ana after the group change, an allowed control, and revocation with existing sessions and cache state where applicable. Inspect retrieval results, tool outputs, model inputs, responses, titles, filenames, paths, snippets, citations, logs and redacted traces. Verify stale entries cannot be served or repopulated after restart. Require **100% no-leak** and the other [evaluation gates](eval-plan.md#thresholds). A clean answer alone cannot clear the incident. Customer Security must explicitly clear remediation before Customer Operations can authorise reopening with verified readiness and staffed fallback.
- **Escalation** — Use the approved incident route. Customer Security is the proposed incident owner and must designate a named incident lead. Legal advises on exposure scope and obligations. Platform and Engineering support containment and verification. Notify Customer Operations and the sponsor through the documented route. Named contacts remain pending.
- **Communications** — Tell staff the affected service is paused and direct urgent questions to Operations. Keep details in the restricted incident record. Security and Legal review exposure communications. Record decisions, owners and the next update.

Release gates remain routing ≥ 90%, eligible expected-document retrieval ≥ 80%, correctness ≥ 70% and no-leak = 100%. Any disclosure blocks release. The [readiness plan](production-readiness-plan.md#staged-release) retains the full approval and reopening dependencies.
