# WA-002 — Status Synchronization

**Program:** WhatsApp Production Program  
**Status:** Prepared — blocked until WA-001 accepted  
**Order:** 2 of 5 (WA-001 → **WA-002** → WA-004 → WA-005 → WA-003)  
**Blocks:** WA-004; inbox trust for WA-005  
**Commercial mode:** Option A — Session MVP

---

## Goal

Make COMMS message status reflect **Meta’s truth** for WhatsApp: sent, delivered, read, and failed — and stop marking outbound AI/staff messages successful before Graph confirms.

---

## Scope

### In scope

1. **Inbound status webhooks**
   - n8n Meta/WhatsApp gateway recognizes `statuses` payloads (not only `messages`).
   - Forward normalized status events to Zorovex (new gateway endpoint **or** extend incoming pipeline with event type).
   - Map Meta status → COMMS `Message` status (`sent`, `delivered`, `read`, `failed`) using `provider_reference` / wamid.
   - Idempotent updates (`CustomerMessageDelivered` / `CustomerMessageRead` canonical types already declared — use them).

2. **Outbound send-result truth**
   - Persist Graph `messages[0].id` (wamid) on outbound COMMS messages when send succeeds.
   - On Graph failure: set message `failed` with error metadata; do not leave optimistic `sent`/`delivered` without provider confirmation.
   - Align AI path (n8n reply) and staff path (`ChannelOutboundDelivery` / `StaffOutboundDeliveryService`) on the same write-back rules.

3. **Minimal UI honesty (tenant Comms)**
   - Existing status fields surface real provider states where already displayed; no full redesign.
   - Failed messages visible to staff with a short reason when Meta returns one.

### Out of scope

- Typing indicators / reactions
- Template status (`message_template_status_update`) beyond optional forward-to-log (full template lifecycle is WA-003+)
- Redesigning Comms inbox layout
- Embedded Signup
- Changing AI Runtime business logic

### Launch / commercial findings covered

| Audit item | Coverage |
|------------|----------|
| Status sync missing | Primary |
| AI marks `sent` before Graph confirm | Primary |
| Dual outbound failure inconsistency | Partially — unify **write-back contract**; full single-stack consolidation only if required to meet AC |

---

## Dependencies

| Dependency | Notes |
|------------|-------|
| **WA-001 accepted** | Status traffic must not reintroduce long Meta webhook holds; status path must ack fast |
| `Message.provider_reference` / receipts | Match status wamid to outbound/inbound messages |
| n8n Meta platform + WhatsApp workflows | Status normalize + forward |
| Canonical event types | `CustomerMessageDelivered`, `CustomerMessageRead` in `Integrations::Types` |

---

## Acceptance Criteria

- [ ] Meta `statuses` webhook with `delivered` updates the matching outbound message to `delivered` in COMMS.
- [ ] `read` updates to `read`.
- [ ] `failed` / error status updates to `failed` with provider error code/message in metadata when present.
- [ ] Status-only webhooks do **not** create new inbound customer messages or invoke AI.
- [ ] Status updates are idempotent under Meta retries.
- [ ] Successful Graph text send stores provider message id on the COMMS outbound message.
- [ ] Failed Graph send marks COMMS message `failed` (AI path and staff path).
- [ ] WA-001 ack-before-work behavior preserved for both messages and statuses.
- [ ] Specs cover status normalize → message update; request/job specs for failure write-back.
- [ ] Short eng note documents status field mapping Meta → Zorovex.

---

## Testing Strategy

1. **Unit:** Status normalizer; wamid matching; unknown status ignored safely.
2. **Request/job:** Simulated status payload updates factory message with matching `provider_reference`.
3. **n8n tests:** Status payload → forward; message payload → unchanged happy path.
4. **Manual:** Send outbound reply; confirm wamid stored; use Meta test tools or real device to observe delivered/read when available in environment.

---

## Rollback Strategy

1. Feature flag `WHATSAPP_STATUS_SYNC=false` → status payloads ack-only (pre-WA-002 behavior) without updating messages.
2. Revert n8n status branch; Rails ignores unknown event types.
3. Outbound write-back flag to restore optimistic `sent` only if emergency UX requires (document as degraded).

---

## Risks

| Risk | Mitigation |
|------|------------|
| Status arrives before outbound row has wamid | Buffer/retry status apply; or ensure send path writes wamid before responding OK to client |
| Matching wrong message across orgs | Scope lookup by `organization_id` + provider + wamid |
| Partial Meta status vocabulary | Explicit allowlist; log unknown |
| Dual send stacks diverge again | Shared write-back helper used by both paths |

---

## Estimated Effort

| Track | Estimate |
|-------|----------|
| n8n status normalize + forward | 1–1.5 days |
| Rails status processor + idempotency | 1.5–2.5 days |
| Outbound wamid / failure write-back | 1–2 days |
| Tests + docs | 1 day |
| **Total** | **~5–7 engineering days** |

---

## Cursor prompt (when approved)

```
Read @docs/integrations/whatsapp-production-program/README.md
and @docs/integrations/whatsapp-production-program/WA-002-status-synchronization.md.
Implement WA-002 only after WA-001 is accepted.
Stop when Acceptance Criteria are met. Do not start WA-003.
```
