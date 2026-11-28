# WA-001 Architecture Review

**Program:** WhatsApp Production Program  
**Workstream:** WA-001 Production Infrastructure  
**Status:** Awaiting Architecture Review approval — **no implementation until approved**  
**Date:** 2026-08-02  
**Commercial mode:** **Option A — Session MVP** (locked)  
**First commercial milestone:** A real business can connect WhatsApp, receive customer messages, have AI reply reliably, and continue operations through Zorovex.

---

## 1. Decision summary (for approvers)

| Topic | Recommendation |
|-------|----------------|
| Async Meta ack | **Pattern A — Early respond in n8n**, then continue Forward → Rails → Graph send |
| Rails ingest | Keep **synchronous** `POST /channels/incoming` for AI reply in WA-001 |
| Rails-owned async job + Rails Graph for AI | **Defer** (Pattern B) — not required for Session MVP milestone |
| Signature | Fail-closed HTTP **401/403** |
| Replay | Wire existing `replay_check` before Forward / before AI reply |
| `appsecret_proof` | Add on Rails Graph send + gateway proxy; prefer proxy for n8n sends when possible |
| Templates / 24h HSM | **Out of WA-001**; Option A defers WA-003 until after first live customer |
| ADR-013 event-bus rewrite | **Out of scope**; document known drift, do not expand |

**Approve this review → then implement WA-001 only.**

---

## 2. Philosophy validation

### Product philosophy (Session MVP)

| Principle | WA-001 alignment |
|-----------|------------------|
| First milestone = receive + AI reply + operate in Zorovex | Infrastructure must make that loop **reliable**, not feature-complete |
| Option A — no Meta templates before first live customer | WA-001 must not ship HSM or depend on WA-003 |
| Assisted connect | WA-001 does not change owner onboarding UX |
| Consistency over cleverness | Prefer smallest change that meets Meta ack + security ACs |

### Platform philosophy (ADR-013 / N8N-001)

| Principle | Today | WA-001 |
|-----------|-------|--------|
| n8n = gateway only (verify, normalize, forward) — no business/AI in n8n | Mostly held; AI runs in Rails | **Preserve** — do not move AI into n8n |
| Verify + signature + replay at edge | Signature soft-acks; replay unwired | **Fix** — fail-closed + wire replay |
| Canonical path → COMMS → AI | Sync inside `ConversationService` (event-bus drift) | **Preserve path**; do not rewrite to pure event-bus in WA-001 |
| Provider adapters own verification | Rails `SignatureVerifier` unused; n8n verifies | Keep verify in **n8n** (Meta edge); Rails library optional for future direct webhooks |
| Outbound is transport | Dual stacks (n8n AI send / Rails staff send) | Harden both with `appsecret_proof`; do not unify stacks in WA-001 |

### Philosophy verdict

**WA-001 is philosophically valid** if it:

1. Closes the Meta HTTP response before long work (provider responsibility).
2. Leaves COMMS + AI Runtime in Rails (business domain).
3. Does not invent templates, Embedded Signup, or event-bus redesign to “look cleaner.”

**Known accepted drift (do not fix in WA-001):** AI invoked synchronously in channel pipeline rather than solely via platform event bus subscribers. Documented in audit; rewriting it is not a Launch Blocker for Session MVP.

---

## 3. Recommended design — Pattern A

### Target Meta POST sequence

```
Meta Cloud API
  → n8n Provider Webhook (POST)
  → Verify X-Hub-Signature-256
       ├ invalid → HTTP 401/403 (fail-closed)  [STOP]
       └ valid
  → Normalize (messages only; status-only → quick 200, no AI — unchanged intent)
  → Replay check (n8n → Rails replay_check OR local+gateway)
       ├ replay → HTTP 200, no Forward / no second reply  [STOP]
       └ new
  → Respond to Webhook HTTP 200          ← Meta connection closed HERE
  → Forward To Zorovex (POST /channels/incoming)  ← may run long (COMMS + AI)
  → Build + Send Provider Reply (Graph text / gateway_proxy + appsecret_proof)
  → End execution
```

### Why Pattern A (not Pattern B) for Session MVP

| | Pattern A (recommended) | Pattern B (Rails job owns AI + send) |
|--|-------------------------|-------------------------------------|
| Meta 200 before AI | Yes (early Respond node) | Yes |
| AI reply path change | Minimal | Large (job + outbound ownership) |
| Risk to commercial milestone | Lower | Higher |
| Matches current n8n→Rails→reply contract | Yes | Breaks until Rails sends Graph for AI |
| Fits “everything else secondary” | Yes | Over-scopes WA-001 |

**Pattern B** remains a valid future hardening step after WA-005 if n8n execution timeouts or dual-stack pain become operational evidence.

### GET challenge (unchanged)

```
GET → hub.mode=subscribe + verify_token OK → return hub.challenge
    → else 403
```

---

## 4. Components affected

### n8n (`integrations/n8n`)

| Component | Change |
|-----------|--------|
| `scripts/build-workflows.mjs` | Reorder: Respond OK earlier; wire replay; reject signature node status codes |
| `workflows/meta-platform-gateway.workflow.json` | Regenerated |
| `workflows/whatsapp-gateway.workflow.json` | Regenerated |
| `shared/verify-meta.js` | No philosophy change; ensure callers fail closed |
| `shared/zorovex-client.js` | Call `replay_check`; optionally prefer `gateway_proxy` for send |
| `shared/normalizers/whatsapp.js` | `buildWhatsappReply` — pass through proxy; proof if direct Graph remains |
| `tests/gateway.test.js` | Signature reject, replay, early-ack sequencing assertions where testable |
| Hosted n8n | Rebuild + reimport workflows after merge |

Instagram/Facebook gateways: apply **same signature fail-closed + early ack pattern** if they share the Meta webhook builder (avoid WhatsApp-only footgun on `/webhook/meta`). Do not expand IG/FB product scope.

### Rails (`backend`)

| Component | Change |
|-----------|--------|
| `Integrations::ChannelOutboundDelivery` | Add `appsecret_proof` query/body param when App Secret available |
| `Channels::GatewayProxyService` | Same for `whatsapp_send_message` |
| `Channels::GatewayCredentialsService` / connection credentials | Expose or resolve App Secret (webhook_secret field today) for proof generation — **do not** return raw App Secret to n8n if using proxy-only send |
| `Channels::ReplayCheckController` / `GatewayReplayCheckService` | Confirm contract; may tighten responses for WA-001 |
| Optional: `WHATSAPP_ASYNC_INGEST` / `WHATSAPP_REQUIRE_APPSECRET_PROOF` flags | Rollback / emergency omit proof |
| Incoming pipeline / ConversationService / AI Runtime | **No behavioral redesign** in Pattern A |

### Docs

| Doc | Change |
|-----|--------|
| `docs/integrations/whatsapp-production-program/WA-001-OPS-CHECKLIST.md` (new at implement time) | Env + rebuild/reimport |
| This Architecture Review | Frozen after approval |
| Program README | Order + Option A (updated with this decision pack) |

### Explicitly not touched in WA-001

- COMMS domain model, ownership, shared inbox UI  
- AI Runtime internals  
- HSM catalog / messaging window enforcement (WA-003, post–first customer)  
- Status webhook processors (WA-002)  
- Platform channel onboarding UX (WA-004)  
- Meta Live customer wiring (WA-005)  
- DB migrations for new tables (none expected)

---

## 5. ADR impact

| ADR / task | Impact | Action |
|------------|--------|--------|
| **ADR-013** | Reinforces verify/replay/idempotency at provider edge; n8n responsibilities unchanged | **No ADR amendment required**. Optional Architect Note: “Meta HTTP ack may complete before Canonical processing finishes; processing remains idempotent.” |
| **N8N-001** | Aligns with gateway-only; early respond is transport, not business logic | Compliant |
| **INTEGRATIONS-001** | Signature + replay called out as required; status events still later (WA-002) | Compliant for WA-001 slice |
| **ADR-015** (Proposed) | None | No change |
| Event-bus purity | Existing drift remains | Explicit non-goal |

**Verdict:** WA-001 is an **implementation hardening** of accepted architecture, not a new ADR.

---

## 6. Event sequence

### 6.1 Happy path — inbound customer text (after WA-001)

| Step | Actor | Event / action | Meta HTTP |
|------|-------|----------------|-----------|
| 1 | Meta | POST webhook `messages` | Open |
| 2 | n8n | Verify signature | Open |
| 3 | n8n | Normalize → supported message | Open |
| 4 | n8n/Rails | Replay register (`external_message_id`) | Open |
| 5 | n8n | **Respond 200** | **Closed** |
| 6 | n8n | `POST /api/v1/channels/incoming` | — |
| 7 | Rails | `InboundPipeline` → IntegrationEvent (idempotent) | — |
| 8 | Rails | COMMS thread + incoming Message + receipt | — |
| 9 | Rails | `AiRuntime::ExecutionPipeline` (if ai/hybrid) | — |
| 10 | Rails | Persist AI outgoing Message; return `reply` JSON | — |
| 11 | n8n | Graph/proxy text send (+ `appsecret_proof`) | — |
| 12 | Customer | Receives WhatsApp text | — |

### 6.2 Invalid signature

| Step | Result |
|------|--------|
| Verify fails | HTTP 401/403; **no** Forward; **no** success JSON masquerading as OK |

### 6.3 Replay / Meta retry after success

| Step | Result |
|------|--------|
| Same `wamid` / external_message_id | 200 to Meta (avoid retry storms) **or** 409 per replay API — choose one and document; **must not** second AI reply |
| COMMS | Existing receipt / IntegrationEvent idempotency remains backstop |

### 6.4 Status-only webhook (pre–WA-002)

| Step | Result |
|------|--------|
| Normalize unsupported / no message | Early 200; no AI; no status persistence yet |

### 6.5 Staff outbound (unchanged ownership, hardened send)

```
Comms UI → StaffOutboundDeliveryService → ChannelOutboundDelivery
  → Graph text + appsecret_proof
```

---

## 7. Migration risk

| Risk | Severity | Notes |
|------|----------|-------|
| Early Respond breaks n8n `responseMode` wiring | Medium | Must regenerate workflows carefully; test GET+POST on staging before production import |
| Hosted n8n still runs old soft-ack workflows | High | Deploy = code merge **and** workflow reimport |
| Replay too aggressive → drop legitimate messages | Medium | Key on Meta message id; TTL align with existing 24h replay service |
| `appsecret_proof` with wrong secret → outbound 400 | High | Use same secret as `N8N_META_APP_SECRET` / org `webhook_secret`; flag to disable proof |
| Early 200 + later Rails failure → customer sees no reply; Meta will not retry | Medium | **Accepted for Pattern A**; mitigate with logging/alerts + COMMS visibility; Pattern B later if needed |
| Dual Meta apps / secrets | Low for now | Single secret model unchanged; document Choice A from Meta app guide |
| No DB migration | Low | Schema unchanged under Pattern A |

### Data / config migration

- **None** for Postgres.  
- **Operational migration:** rebuild n8n workflows; update hosted env if secrets rotated; feature flags default safe (proof on in staging first).

---

## 8. Rollback strategy

Ordered rollback (fastest first):

1. **Feature flags**
   - Disable `appsecret_proof` requirement if Graph rejects.
   - If a “defer respond until end” emergency flag exists, use only as last resort (reintroduces Meta timeout risk).

2. **n8n workflow**
   - Reimport last-known-good workflow JSON from git tag / previous build artifact.
   - Confirm GET challenge + POST signature behavior.

3. **Rails**
   - Revert WA-001 commits or disable proof helper.
   - Incoming path Pattern A requires no job drain.

4. **Comms / customer impact**
   - No message table migration to reverse.
   - Duplicate-reply bugs: rely on idempotency; pause AI ownership to human if needed.

5. **Success criteria for rollback**
   - Inbound text → Comms → reply works on prior sync-ack behavior (degraded but known).

---

## 9. Alignment to revised program order

| Order | ID | Role relative to milestone |
|-------|-----|----------------------------|
| 1 | **WA-001** | Reliable edge + send hardening |
| 2 | **WA-002** | Status truth (trust in inbox; secondary to first reply loop but next) |
| 3 | **WA-004** | Assisted onboarding package for real business connect |
| 4 | **WA-005** | First live customer GO/NO-GO |
| 5 | **WA-003** | Session window + templates — **after** first live customer; Option A |

**WA-001 success bar for the commercial milestone:**  
Staging/dev proof that Meta ack is early, signatures fail closed, replays do not double-reply, and text AI/staff send still completes with `appsecret_proof`.

---

## 10. Open points for Architecture Review approval

Resolve these in the approval note (defaults in brackets):

1. **Replay HTTP to Meta on duplicate:** 200 empty vs 409 — **[default: 200 + no Forward]** to suppress Meta retries.  
2. **n8n send path:** force `gateway_proxy` only vs allow direct Graph with proof — **[default: prefer proxy in production; proof on both]**.  
3. **Apply early-ack + fail-closed to Instagram/Facebook Meta workflows in same PR?** — **[default: yes for shared `/webhook/meta` builder]**.  
4. **Pattern B backlog ticket?** — **[default: yes, post–WA-005 if ops evidence]**.

---

## 11. Approval gate

| Role | Sign-off |
|------|----------|
| Architecture | ☐ Approve Pattern A + scope |
| Engineering | ☐ Ready to implement WA-001 |
| Product | ☐ Confirms Option A + order WA-001→002→004→005→003 |

**Until Architecture Review is approved: no WA-001 code changes.**

---

## Related

- [Program README](./README.md)  
- [WA-001 workstream](./WA-001-production-infrastructure.md)  
- ADR-013, N8N-001, INTEGRATIONS-001  
