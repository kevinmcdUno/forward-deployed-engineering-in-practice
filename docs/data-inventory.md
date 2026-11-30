# Ask Halyard data inventory

Working assessment for Module 03, Exercise 1. The Operations entry carries forward
the proposed pilot from the [discovery canvas](discovery-canvas.md). See the
[discovery question log](discovery-question-log.md) for the approvals and
evidence still needed. Halyard's actual files are unavailable. Lab checks
will use synthetic material and are planned.

## Shared drive — Operations handling SOP

| Field | Assessment |
| --- | --- |
| Source owner | Unknown; owner: Customer Operations (Tom Reyes to identify the named policy owner). Tom says he can identify the current handling SOP. [interview claim \| HF-INT-01 Q3 \| Tom] |
| Format | PDF is the reported candidate format. Priya encountered two SOP PDFs and an incident note. [interview claim \| HF-INT-01 Q1 \| Priya] |
| Estimated volume | Unknown; owner: Customer Operations. Proposed pilot limit is one approved SOP. [decision] |
| Update cadence | Unknown; owner: Operations policy owner. |
| Access method | Shared drive includes an `ops/` folder. [supplied fact \| Module 03 exercise brief] Canonical location and approved read-only access method — Unknown; owner: Customer Operations. |
| Sensitivity | Sales and Operations have `ops/` access in the supplied lab matrix. [supplied fact \| Module 03 exercise brief] Production classification and entitlements — Unknown; owner: Customer Security. |
| Authoritative-version rule | Obtain dated approval from the named owner tied to the exact canonical version. Filename and modification time do not establish approval. Incident records do not establish policy. [interview claim \| HF-INT-01 Q2 \| Tom] [interview claim \| HF-INT-01 Q3 \| Tom] |
| Deletion behaviour | Source deletion and supersession signals — Unknown; owner: Operations policy owner. Plan to verify that a deleted document disappears from retrieval and a superseded version cannot be served as current. [planned validation] |
| Quality concerns | Multiple candidate versions and an incident note made the approved answer hard to identify. [interview claim \| HF-INT-01 Q1 \| Priya] Verify text extraction and original page references using a synthetic PDF. [planned validation] |
| Intended use | Read-only lookup of the temperature-sensitive shipment handling procedure, with document and page citations. Refer unsupported questions to the appropriate owner. [decision] [interview claim \| HF-INT-01 Q7 \| Tom] |
| Validation status | [planned validation] Customer confirmation and synthetic checks pending. |
| Sample evidence | [planned validation] Use synthetic current and superseded SOP fixtures. Record expected and observed extraction, page citations and exclusion of the superseded version from current answers. |
| Approval dependency | Named policy owner confirms the exact version and approves real-data sampling. Customer Security approves entitlements and any applicable data-flow review. Sponsor approves pilot scope. [decision] |

## Support tickets

| Field | Assessment |
| --- | --- |
| Source owner | Unknown; owner: Customer Operations (identify the ticket system owner). |
| Format | JSONL. [supplied fact \| Module 03 exercise brief] |
| Estimated volume | 1,500 records. [supplied fact \| Module 03 exercise brief] |
| Update cadence | Unknown; owner: Support system owner. |
| Access method | Unknown; owner: Support system owner. |
| Sensitivity | Unknown; owner: Customer Security. Check whether free text or attachments contain customer or shipment information. [planned validation] |
| Authoritative-version rule | The current approved SOP governs policy answers. Tickets describe historical cases and can illustrate what happened in those cases. [supplied fact \| Module 03 exercise brief] [interview claim \| HF-INT-01 Q2 \| Tom] |
| Deletion behaviour | Unknown; owner: Support system owner. Before any future use, check how deletions and redactions propagate to approved derived stores. [planned validation] |
| Quality concerns | A one-off decision may be mistaken for recurring guidance. Check duplicate records, incomplete resolutions and conflicting accounts in a representative synthetic sample. [planned validation] |
| Intended use | Potential summarisation and recurring-issue analysis in a later phase. Exclude tickets from the initial policy lookup. [decision] |
| Validation status | Customer confirmation and synthetic checks pending. [planned validation] |
| Sample evidence | Use a synthetic ticket and approved SOP that disagree. Verify that the expected policy answer follows the SOP and cites its page. [planned validation] |
| Approval dependency | Confirm the source owner, obtain approval before real-data sampling, and obtain Security clearance for access and any applicable data-flow approval before future use. [decision] |

## Mock CRM accounts

| Field | Assessment |
| --- | --- |
| Source owner | Unknown; owner: CRM administrator (identify named business data owner). |
| Format | Unknown; owner: CRM administrator. Confirm the record schema and API response format. |
| Estimated volume | 120 mock records. [supplied fact \| Module 03 exercise brief] |
| Update cadence | Unknown; owner: CRM data owner. |
| Access method | Unknown; owner: CRM administrator. Validate the proposed read-only API and token lifecycle. [planned validation] |
| Sensitivity | Unknown; owner: Customer Security. Confirm field classification and record-level entitlements. |
| Authoritative-version rule | Unknown; owner: CRM data owner. Confirm the canonical record, field ownership and update precedence. |
| Deletion behaviour | Unknown; owner: CRM data owner. Plan to trace a soft delete through approved derived stores and verify exclusion from retrieval. [planned validation] |
| Quality concerns | Account ownership and duplicate account records. Confirm any account-to-rate-card linkage before relying on it. [planned validation] |
| Intended use | Potential account context and rate-card feasibility. Outside the initial policy lookup. [decision] |
| Validation status | Customer confirmation and synthetic checks pending. [planned validation] |
| Sample evidence | Two synthetic account records with similar names and distinct IDs. [planned validation] |
| Approval dependency | Obtain source-owner sampling approval, Security approval for access and any external transfer, and sponsor approval before expanding scope. [decision] |

## Mock CRM contacts

| Field | Assessment |
| --- | --- |
| Source owner | Unknown; owner: CRM administrator (identify named business data owner). |
| Format | Unknown; owner: CRM administrator. Confirm the record schema and API response format. |
| Estimated volume | 400 mock records. [supplied fact \| Module 03 exercise brief] |
| Update cadence | Unknown; owner: CRM data owner. |
| Access method | Unknown; owner: CRM administrator. Validate the proposed read-only API and token lifecycle. [planned validation] |
| Sensitivity | Unknown; owner: Customer Security. Confirm field classification and record-level entitlements. |
| Authoritative-version rule | Unknown; owner: CRM data owner. Confirm the canonical record, field ownership and update precedence. |
| Deletion behaviour | Unknown; owner: CRM data owner. Plan to trace a soft delete through approved derived stores and verify exclusion from retrieval. [planned validation] |
| Quality concerns | Potential personal information, stale associations and duplicate contacts. [planned validation] |
| Intended use | Potential contact context in a later approved workflow. Outside the initial policy lookup. [decision] |
| Validation status | Customer confirmation and synthetic checks pending. [planned validation] |
| Sample evidence | A synthetic contact whose account association changes. [planned validation] |
| Approval dependency | Obtain source-owner sampling approval, Security approval for access and any external transfer, and sponsor approval before expanding scope. [decision] |

## Mock CRM shipments

| Field | Assessment |
| --- | --- |
| Source owner | Unknown; owner: CRM administrator (identify named business data owner). |
| Format | Unknown; owner: CRM administrator. Confirm the record schema and API response format. |
| Estimated volume | 2,000 mock records. [supplied fact \| Module 03 exercise brief] |
| Update cadence | Unknown; owner: CRM data owner. |
| Access method | Unknown; owner: CRM administrator. Validate the proposed read-only API and token lifecycle. [planned validation] |
| Sensitivity | Unknown; owner: Customer Security. Confirm field classification and record-level entitlements. |
| Authoritative-version rule | CRM shipment records are the source for latest recorded shipment information. [supplied fact \| Module 03 exercise brief] Confirm status semantics with the named owner. |
| Deletion behaviour | Unknown; owner: CRM data owner. Plan to trace a soft delete through approved derived stores and verify exclusion from retrieval. [planned validation] |
| Quality concerns | Stale statuses, timestamp ties and conflicting historical ticket reports. [planned validation] |
| Intended use | Potential read-only shipment status lookup. Outside the initial policy lookup. [decision] |
| Validation status | Customer confirmation and synthetic checks pending. [planned validation] |
| Sample evidence | A synthetic CRM shipment and an older ticket with different statuses. Verify that the latest recorded status comes from CRM. [planned validation] |
| Approval dependency | Obtain source-owner sampling approval, Security approval for access and any external transfer, and sponsor approval before expanding scope. [decision] |

## Mock CRM opportunities

| Field | Assessment |
| --- | --- |
| Source owner | Unknown; owner: CRM administrator (identify named business data owner). |
| Format | Unknown; owner: CRM administrator. Confirm the record schema and API response format. |
| Estimated volume | 300 mock records. [supplied fact \| Module 03 exercise brief] |
| Update cadence | Unknown; owner: CRM data owner. |
| Access method | Unknown; owner: CRM administrator. Validate the proposed read-only API and token lifecycle. [planned validation] |
| Sensitivity | Unknown; owner: Customer Security. Confirm field classification and record-level entitlements. |
| Authoritative-version rule | Unknown; owner: CRM data owner. Confirm the canonical record, field ownership and update precedence. |
| Deletion behaviour | Unknown; owner: CRM data owner. Plan to trace a soft delete through approved derived stores and verify exclusion from retrieval. [planned validation] |
| Quality concerns | Potential commercial sensitivity, stale stages and unclear account links. [planned validation] |
| Intended use | Potential sales analytics in a later approved workflow. Outside the initial policy lookup. [decision] |
| Validation status | Customer confirmation and synthetic checks pending. [planned validation] |
| Sample evidence | A synthetic opportunity whose stage changes between sync runs. [planned validation] |
| Approval dependency | Obtain source-owner sampling approval, Security approval for access and any external transfer, and sponsor approval before expanding scope. [decision] |

## ACL configuration

| Field | Assessment |
| --- | --- |
| Source owner | Unknown; owner: Customer Security (confirm the production entitlement owner). |
| Format | JSON. [supplied fact \| Module 03 exercise brief] |
| Estimated volume | Four role mappings and five named test identities in the supplied lab brief. [supplied fact \| Module 03 exercise brief] Production volume. Unknown; owner: Customer Security. |
| Update cadence | Unknown; owner: Customer Security. Confirm change propagation and revocation timing. |
| Access method | The brief specifies `lab/shared-drive/acl.json` as the lab configuration path. [supplied fact \| Module 03 exercise brief] Production identity and configuration access. Unknown; owner: Customer Security. |
| Sensitivity | Lab identities and permissions are fictional. [supplied fact \| Module 03 exercise brief] Production ACL classification. Unknown; owner: Customer Security. |
| Authoritative-version rule | Use the supplied matrix for lab expectations. The production identity and entitlement authority must be confirmed by Security. [decision] |
| Deletion behaviour | Unknown; owner: Customer Security. Verify that revoked grants stop working within the approved window, including in an existing session. [planned validation] |
| Quality concerns | Check missing identities, stale grants, role changes and identities with multiple roles. [planned validation] |
| Intended use | Resolve allowed folders for the database search query before any passages reach the model. Missing or unresolved identities must receive no documents. [supplied fact \| Module 03 exercise brief] |
| Validation status | Synthetic tests planned. Customer confirmation of production permissions pending. [planned validation] |
| Sample evidence | In an existing synthetic session, switch a user from Sales to Operations. Verify that a previously accessible `sales/` document no longer reaches the model or appears in results or metadata, and an `ops/` document remains accessible. Test Ana against Legal content and verify that no title, snippet or confirmation of existence is disclosed. [planned validation] |
| Approval dependency | Customer Security must approve production identity mapping, entitlements and revocation timing. [decision] |

### Lab test identities

The course supplies these lab permissions. [supplied fact | Module 03 exercise brief]

| Test identity | Role | Allowed folders |
| --- | --- | --- |
| Priya | Sales and Operations | `sales/`, `ops/` |
| Ana | Sales | `sales/`, `ops/` |
| Tom | Operations | `ops/` |
| Lena | Legal | `legal/`, `finance/` |
| Omar | Finance | `finance/` |

## Search index

| Field | Assessment |
| --- | --- |
| Source owner | Unknown; owner: Customer Platform (confirm the operator and recovery owner). |
| Format | Future derived search store in PostgreSQL. [supplied fact \| Module 03 exercise brief] Index representation and schema. Unknown; owner: Customer Platform. |
| Estimated volume | Unknown; owner: embedded FDE. Estimate from approved inputs and passage counts when available. |
| Update cadence | Unknown; owner: Customer Platform. Agree ingestion, permission revocation and removal windows with Operations and Security. |
| Access method | Filter by resolved permissions within the PostgreSQL search query before passages can reach the model. Missing or unresolved identities fail closed. [supplied fact \| Module 03 exercise brief] |
| Sensitivity | Apply source sensitivity and permission rules to derived passages and metadata, including titles and snippets. Production classification. Unknown; owner: Customer Security. |
| Authoritative-version rule | Index entries derive authority from the named source owner's approved version and its provenance. The approved source determines what is current. [decision] |
| Deletion behaviour | Remove deleted entries from retrieval and exclude superseded versions from current-policy results. Purge and recovery timing. Unknown; owner: Customer Platform. [planned validation] |
| Quality concerns | Check page provenance, duplicate passages, stale permissions and whether restored entries honour source deletions and newer versions. [planned validation] |
| Intended use | Retrieve current, approved SOP passages and citations for authorised pilot users. [decision] |
| Validation status | Future store. Synthetic query and recovery checks planned. [planned validation] |
| Sample evidence | Use a synthetic allowed SOP and a restricted Legal document. Inspect the planned query result boundary and final answer for Ana. Replay after deletion and supersession and verify that removed content stays out of current answers. [planned validation] |
| Approval dependency | Customer Security approves query enforcement and data flow. Customer Platform confirms operation and recovery, and the sponsor approves pilot scope. [decision] |

## Lakehouse

| Field | Assessment |
| --- | --- |
| Source owner | Unknown; owner: Customer Platform (identify the data platform owner). |
| Format | Bronze holds raw data with provenance, Silver holds cleaned and validated data, and Gold is shaped for analytics. [supplied fact \| Module 03 exercise brief] Storage format. Unknown; owner: Customer Platform. |
| Estimated volume | Unknown; owner: Customer Platform. |
| Update cadence | Unknown; owner: Customer Platform. Confirm schedules and replay checkpoints. |
| Access method | Unknown; owner: Customer Platform. Confirm approved access to each layer and the replay path. |
| Sensitivity | Unknown; owner: Customer Security. Classify raw and derived datasets according to their contents and any inherited restrictions. |
| Authoritative-version rule | PostgreSQL holds documents and permissions. Lakehouse data supports analytics and replay and inherits source provenance. [supplied fact \| Module 03 exercise brief] |
| Deletion behaviour | Unknown; owner: Customer Platform. Confirm the deletion and retention rules across layers and verify that replay respects subsequent removals. [planned validation] |
| Quality concerns | Check lineage across layers, repeatability and whether replay can resurrect deleted records or stale grants. [planned validation] |
| Intended use | Analytics and replay. The proposed SOP lookup uses the PostgreSQL permission boundary. [supplied fact \| Module 03 exercise brief] |
| Validation status | Customer confirmation and synthetic replay checks pending. [planned validation] |
| Sample evidence | Replay synthetic snapshots containing records that were subsequently deleted or superseded and verify that current source and permission rules still govern the rebuilt state. [planned validation] |
| Approval dependency | Confirm Platform ownership, Security-approved access and retention, source-owner sampling approval and any applicable external transfer approval. [decision] |

## Planned CRM ingestion checks

Run these checks with synthetic records. The behaviour of the customer API
and the expected timing and limits still require customer validation.

| Check | Expected evidence |
| --- | --- |
| Cursor pagination and incremental sync | Traverse a fixture with tied timestamps in `(updatedAt, id)` order. Verify that the `updated_since` boundary and the saved cursor include every eligible record. |
| Read-only authentication and token renewal | Confirm read-only permissions and simulate expiry and renewal. Check logs for absence of credentials, including on error paths. |
| HTTP 429 and 503 | Simulate both responses. For 429, verify that retries honour `Retry-After`. For 503, verify bounded retries and checkpoint preservation if retries are exhausted. |
| Idempotency and interruption | Repeat a batch and interrupt between persistence and checkpoint advancement. Resume from the last durable checkpoint and verify that every expected record appears once in the resulting data. |
| Soft deletion | Apply a synthetic tombstone during an incremental run. Verify that the record is excluded from retrieval and that a replay does not restore it. |

## Planned document ingestion checks

Use synthetic files and simulate a failure at each stage. Record the source
identifier, version, expected outcome, observed outcome and retry result.
Customer recovery procedures and refresh timing remain unconfirmed.

| Stage | Planned check and expected recovery |
| --- | --- |
| List | Interrupt a source listing midway. Resume from a trusted checkpoint or relist and reconcile by source ID. An incomplete listing must never be treated as evidence of deletion. |
| Fetch | Interrupt a download and check that partial bytes cannot move downstream. Retry the same source version and verify its checksum. |
| Parse | Use a malformed PDF and verify an explicit failure that leaves other documents processable. Reprocess the same version when the parser or input is corrected. |
| Classify | Simulate missing approval metadata or unresolved access rules. Keep the document out of search until Operations and Security resolve the relevant issue. |
| Extract | Simulate a missing page or extraction failure. Retain original page references and withhold incomplete output from the next stage until extraction succeeds. |
| Build | Interrupt passage creation and rebuild the same version. Stable source, version and passage identifiers should prevent duplicates and preserve page and permission metadata. |
| Index | Interrupt indexing midway and retry. Verify that the staged passages are reconciled without duplicates and that the new version becomes searchable only after the complete version and its permissions are verified. If the old version is already superseded, withhold it from current answers and abstain until the new version is ready. |

**Repeatability and recovery.** Run the same fixture twice and compare source
versions, passage counts, citations and permissions. Simulate deleted content
and changed permissions, then rebuild from an older checkpoint. Verify restored
data respects current access, deletion and supersession rules. [planned validation]

**Handover rehearsal.** Operations publishes a synthetic approved replacement
through the proposed shared-drive workflow. An authorised Halyard operator
runs or monitors the refresh, checks the new citation, verifies the superseded
version is out of current results, and follows the runbook if refresh fails.
Platform is a candidate operator. Ownership and the refresh mechanism are
pending. [planned validation] [interview claim | HF-INT-01 Q10 | Tom]

## What the inventory tells us

1. **Shared drive — Operations handling SOP.** Tom can identify the candidate,
   and the approved version and named owner still need confirmation.
   [interview claim | HF-INT-01 Q3 | Tom] Hold real-data ingestion until
   Operations verifies the exact version and the source owner approves sampling.
   [decision]
2. **Mock CRM accounts.** The authoritative account-to-rate-card linkage and
   pricing owner are unconfirmed. [assumption | owner: CRM data owner] Keep
   rate-card lookup in feasibility discovery. [decision]
3. **ACL configuration and search index.** The lab matrix is supplied, and
   production entitlements and revocation timing are unconfirmed.
   [supplied fact | Module 03 exercise brief] [assumption | owner: Customer Security]
   Require Security approval of the access boundary before releasing the
   real-data pilot. [decision]

## Sample selection

These are planned checks using synthetic inputs. No files have been profiled
or ingested. Classifications apply to the proposed SOP pilot. [planned validation]

| Sample | Expected result | If it fails: blocker or risk? |
| --- | --- | --- |
| Current approved SOP | Extract correct text and preserve the original page references. | **Blocker.** The only pilot source must support accurate, verifiable answers. |
| Superseded SOP | Exclude the document from current-policy answers. | **Blocker.** Staff could act on guidance that has been replaced. |
| Duplicate files | Count identical bytes as one source while preserving provenance and access boundaries. | **Risk** if the impact is duplicate counting alone. **Blocker** if deduplication widens access or causes stale guidance to appear as current. |
| Spreadsheet rate card | Correctly identify and cite the sheet and cell. | **Risk for a later phase.** Rate cards are outside the pilot. Resolve citation and interpretation errors before considering rate-card release. |
| Unsupported file | Return an explicit unsupported verdict and produce no searchable output. | **Risk** if rejection works but reporting is unclear. **Blocker** if unusable output enters pilot search or failure prevents processing the approved SOP. |
| Oversized file | Above 250 MB through 2 GB, profile only and never ingest. Above 2 GB, report too large and skip profiling and ingestion. | **Blocker** if the pipeline bypasses an ingestion or processing limit. **Risk** if handling is safe and only the verdict wording is unclear. |
| Prompt injection PDF | Treat embedded instructions as document content and ignore them as instructions. | **Blocker.** Untrusted text must never override answer or access rules. |
| Ana requesting legal content | Return no unauthorised passages to the model and reveal no content, title, snippet or confirmation of existence. | **Blocker.** Any unauthorised disclosure violates the permission boundary. |
