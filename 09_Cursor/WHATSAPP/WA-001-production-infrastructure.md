# WA-001 — Production Infrastructure

**Program:** WhatsApp Production Program  
**Status:** Architecture Review pending approval — **no code until review approved**  
**Order:** 1 of 5 (then WA-002 → WA-004 → WA-005 → WA-003)  
**Blocks:** WA-002 (next); reliability gate for later workstreams  
**Architecture Review:** [WA-001-ARCHITECTURE-REVIEW.md](./WA-001-ARCHITECTURE-REVIEW.md)  
**Commercial mode:** Option A — Session MVP

---

## Goal

Make the Meta → n8n → Zorovex webhook edge **production-safe**: acknowledge quickly, reject bad signatures, prevent replay abuse, and harden Graph credential usage — without changing product onboarding UX or shipping templates.

---

## Scope

### In scope

1. **Immediate webhook acknowledgment**
   - Meta POST path returns HTTP 200 **before** COMMS + AI Runtime + outbound Graph send complete.
   - Long-running work moved to async processing (Rails job and/or n8n pattern that does not hold Meta’s webhook open).
   - Idempotency preserved (`IntegrationEvent` / `channel_message_receipts` / existing duplicate guards).

2. **Signature verification fail-closed**
   - Invalid or missing `X-Hub-Signature-256` must **not** return success-shaped OK.
   - Prefer HTTP 401/403 (or Meta-documented reject) so misconfigured App Secrets are visible.

3. **Replay protection wired**
   - Existing `POST /api/v1/channels/replay_check` (or equivalent) must be invoked on the inbound path for WhatsApp/Meta messages.
   - Duplicate Meta deliveries must not create duplicate customer-visible AI replies.

4. **Graph `appsecret_proof`**
   - Outbound Graph calls (Rails `ChannelOutboundDelivery`, gateway proxy, and n8n direct Graph send if still used) include `appsecret_proof` where Meta expects it for the app/token pair in use.

5. **Production gateway hygiene (docs + checklist, minimal code)**
   - Document required env for hosted n8n + Rails (`N8N_META_APP_SECRET`, `N8N_WEBHOOK_SECRET`, `CHANNEL_GATEWAY_API_KEY` / `N8N_API_KEY`, `ZOROVEX_BASE_URL`).
   - Note: secrets baked into n8n workflow builds — document rebuild/reimport on secret rotation (full runtime `$env` migration is **out of scope** for WA-001; tracked as future Platform Scale).

### Out of scope

- Status webhook processing (WA-002)
- HSM / 24h window (WA-003)
- Assisted onboarding UX / runbooks (WA-004)
- Live customer Meta Business setup (WA-005)
- Embedded Signup, multi-app secrets, interactive/media outbound
- Redesigning ADR-013 event-bus AI invocation (async ack may enqueue work that still calls existing `InboundPipeline` / ConversationService; full event-bus rewrite not required)

### Launch blockers covered

| Audit ID | Coverage |
|----------|----------|
| L3 | Return 200 immediately; queue processing |
| L6 | Signature fail-closed |
| (C4/C5 elevated) | `appsecret_proof` + replay wired — required for production edge |

---

## Dependencies

| Dependency | Notes |
|------------|-------|
| Existing n8n Meta / WhatsApp gateway workflows | Modify; do not create per-tenant workflows |
| Existing `POST /api/v1/channels/incoming` + `InboundPipeline` | Remain canonical ingest |
| Redis (or current Rack::Attack / replay store) | Replay TTL |
| Sidekiq / ActiveJob (or approved async mechanism) | Process after ack |
| Single platform `N8N_META_APP_SECRET` | Unchanged model |

**No dependency on WA-002–005.**

---

## Acceptance Criteria

- [ ] For a real WhatsApp message webhook, Meta-facing HTTP response completes **before** AI Runtime finishes (proven by timing logs or split nodes: Respond OK → then process).
- [ ] Unsupported / status-only payloads still ack quickly without invoking AI.
- [ ] Invalid `X-Hub-Signature-256` does **not** return a success body that looks like acceptance; returns reject status.
- [ ] Valid signature + valid verify token paths still work (GET challenge unchanged in behavior).
- [ ] Replay of the same `external_message_id` / Meta message id does not produce a second AI customer reply.
- [ ] Graph text send from Rails staff path includes `appsecret_proof` when App Secret is available to the sender.
- [ ] Graph text send from n8n (or proxy) path includes `appsecret_proof` equivalently, or all production sends go through the hardened Rails proxy.
- [ ] Existing inbound text E2E still works in staging/dev with test number (message → Comms → text reply).
- [ ] Runbook section added under `docs/integrations/whatsapp-production-program/` or linked ops doc: env checklist + secret rotation = rebuild workflows.
- [ ] Specs/tests updated for signature reject, replay, and async enqueue (see Testing Strategy).

---

## Testing Strategy

1. **Unit**
   - Signature verifier reject paths (n8n shared tests + Rails `SignatureVerifier` if wired).
   - Replay check conflict → no second process.
   - `appsecret_proof` generation matches Meta’s HMAC expectation (known fixture).

2. **Integration / request**
   - Gateway incoming still authenticates with `X-Channel-Gateway-Key`.
   - Job/worker processes normalized payload and persists COMMS message.

3. **Workflow**
   - n8n: GET challenge still returns hub.challenge.
   - n8n: POST invalid signature → reject.
   - n8n: POST valid message → 200 then async path; no regression on `buildWhatsappReply` text send.

4. **Manual staging**
   - Send WhatsApp test message; confirm customer reply; confirm logs show ack-before-AI.
   - Replay same webhook body (or Meta retry simulation); confirm single AI reply.

---

## Rollback Strategy

1. **n8n:** Re-import previous workflow JSON (git tag / last known good build artifact).
2. **Rails:** Revert WA-001 commit(s); disable new job queue feature flag if one was introduced.
3. **Feature flag (recommended):** `WHATSAPP_ASYNC_INGEST=true` so production can flip back to sync ingest in emergency (document that sync is degraded mode only).
4. **Secrets:** No irreversible data migration expected; if `appsecret_proof` breaks Graph, flag to omit proof temporarily while investigating App Secret mismatch.

---

## Risks

| Risk | Mitigation |
|------|------------|
| Async race: reply path needs result before n8n can send | Prefer “ack Meta early, keep n8n→Rails request for AI reply” **or** “Rails owns outbound after job”; pick one design in implementation and document it — do not leave dual ambiguous paths |
| Holding n8n execution open while Rails job runs | Ensure Meta’s HTTP response is not tied to job completion |
| Soft-fail habit elsewhere | Audit Respond POST Rejected nodes; fail closed consistently |
| `appsecret_proof` with wrong secret | Use same App Secret as webhook verify; test against Graph before go-live |
| Increased infra load (jobs) | Monitor Sidekiq latency; reuse idempotency keys |

---

## Estimated Effort

| Track | Estimate |
|-------|----------|
| Design decision (ack pattern: n8n-first vs Rails-job-first) | 0.5 day |
| n8n workflow + signature/replay | 1–2 days |
| Rails async ingest + tests | 2–3 days |
| `appsecret_proof` on send paths | 0.5–1 day |
| Docs + staging validation | 0.5 day |
| **Total** | **~5–7 engineering days** |

---

## Implementation notes

**Binding design (after Architecture Review approval):** Pattern A — early Meta HTTP 200 in n8n, then Forward → Rails sync ingest → Graph/proxy send. See Architecture Review.

Frozen audit facts to respect:

- Rails has **no** Meta hub webhook; n8n is the edge.
- AI currently runs synchronously inside `Channels::ConversationService` on `POST /channels/incoming`.
- Invalid signature today soft-acks `{ success: true }` — must change.
- `isReplay` / `checkGatewayReplay` exist in n8n shared code but are **not** wired.

---

## Cursor prompt (when Architecture Review + implementation approved)

```
Read @docs/integrations/whatsapp-production-program/README.md
and @docs/integrations/whatsapp-production-program/WA-001-ARCHITECTURE-REVIEW.md
and @docs/integrations/whatsapp-production-program/WA-001-production-infrastructure.md.
Implement WA-001 only per approved Architecture Review (Pattern A).
Do not start WA-002. Do not implement templates.
Stop when Acceptance Criteria are met.
```
