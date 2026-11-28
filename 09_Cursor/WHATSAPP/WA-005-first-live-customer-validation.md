# WA-005 — First Live Customer Validation

**Program:** WhatsApp Production Program  
**Status:** Prepared — blocked until WA-004 accepted  
**Order:** 4 of 5 (WA-001 → WA-002 → WA-004 → **WA-005** → WA-003)  
**Type:** Ops + QA go/no-go (minimal code; fixes only if validation finds WA-001/002/004 defects)  
**Commercial mode:** Option A — Session MVP  
**Milestone:** Real business connects WhatsApp, receives messages, AI replies reliably, operates in Zorovex

---

## Goal

Prove one real business WhatsApp number works end-to-end on production infrastructure under the **assisted** model, then issue an explicit **GO / NO-GO** for WhatsApp production.

---

## Scope

### In scope

1. **Meta production configuration (L1)**
   - App mode Live (or documented exception).
   - WhatsApp product enabled; WABA subscribed to platform app (`subscribed_apps`).
   - Live phone Connected; display name noted (approved or pending).
   - System User never-expire token with `whatsapp_business_messaging` (+ management as needed).
   - Business verification status recorded (may be pending — note impact).

2. **Zorovex org wiring (L2)**
   - Organization created/selected; plan feature `whatsapp` enabled.
   - Public E.164 saved; Meta credentials saved (token, App Secret as webhook secret field per current model, Phone Number ID, WABA ID).
   - `GET gateway_credentials` + `resolve_organization` confirm routing.

3. **E2E acceptance (L7)**
   - Execute WA-004 runbook against the live number.
   - Inbound text → correct org Comms → AI or staff reply received on phone.
   - Status sync observed when Meta provides statuses (delivered/read) — per WA-002.
   - Window/template checks per Option A/B (WA-003).
   - Human takeover / return-to-AI smoke (existing COMMS ownership).

4. **Handoff artifact**
   - Completed handoff sheet (IDs, dates, pass/fail).
   - GO/NO-GO decision recorded in program README or `WA-005-RESULT.md`.

5. **Defect handling**
   - If validation fails due to WA-001–004 bugs: file fix under the owning workstream, re-test.
   - If failure is Meta/ops only: fix ops; no feature expansion.

### Out of scope

- Onboarding a second customer (repeat runbook after GO)
- Embedded Signup
- Expanding message types beyond what WA-001–003 shipped
- Performance/load testing at scale (note only)

### Launch blockers covered

| Audit ID | Coverage |
|----------|----------|
| L1 | Meta Live / WABA / System User / number |
| L2 | Org credentials + entitlement |
| L7 | E2E gate |

---

## Dependencies

| Dependency | Notes |
|------------|-------|
| **WA-001, WA-002, WA-004 accepted** | Non-negotiable for GO |
| Hosted n8n Active with WA-001 workflows | Production URL |
| First customer (or internal brand) number + Meta access | Ops |
| Option A | No template delivery required for GO |
| WA-004 runbook + promise matrix | Execution script |

**Parallelism:** Meta asset prep (L1) may start during WA-001–004 **engineering**, but **validation execution** and GO decision wait for WA-004 acceptance.

---

## Acceptance Criteria

### GO requires all of the following

- [ ] Handoff sheet complete (App ID, WABA ID, Phone Number ID, E.164, org UUID, token vault path, Live mode, verification status).
- [ ] Personal WhatsApp → live number creates **POST** execution on n8n (not only GET challenge).
- [ ] Thread appears in **correct** organization Comms.
- [ ] Customer receives reply on WhatsApp (`delivered: true` / Graph success + WA-002 status when available).
- [ ] Wrong-org check: message does not land on a different tenant.
- [ ] Signature reject still works on staging or controlled check (no production outage).
- [ ] Option A: in-session text reply demonstrated; no HSM/template requirement for GO.
- [ ] Promise matrix items claimed as “live” were demonstrated (session MVP only).
- [ ] Owner (or stand-in) can use Comms inbox without pasting Meta secrets.
- [ ] Written **GO** signed by Eng + Ops (+ Product).

### NO-GO if

- Any GO checkbox fails and cannot be fixed within agreed hotfix window, **or**
- Behavior contradicts promise matrix.

---

## Testing Strategy

1. Follow WA-004 assisted runbook exactly (treat as customer zero).
2. Use checklist tables in `WHATSAPP-DEDICATED-WABA-ONBOARDING.md` Phase 4 as secondary reference.
3. Capture evidence: n8n execution IDs, Comms thread URL, screenshots of phone reply, status timestamps.
4. Optional: voice note inbound if Option includes STT (non-blocking unless promised).

---

## Rollback Strategy

1. **NO-GO:** Keep WhatsApp commercially assisted/paused; disable org channel / entitlement if needed.
2. **Partial:** Disconnect live number from customer-facing use; revert to test number on sandbox org.
3. **Token leak / wrong secret:** Rotate System User token + App Secret; rebuild n8n workflows (WA-001 hygiene).
4. Do not “partial GO” for paying customers.

---

## Risks

| Risk | Mitigation |
|------|------------|
| Business verification pending limits quality/display | Record in handoff; set owner expectations |
| Number cutover downtime | Warn before OTP (runbook) |
| Env drift hosted vs local | Validate hosted n8n secrets, not laptop `.env` alone |
| Flaky AI reply ≠ channel failure | Separate channel E2E (staff reply) from AI quality |
| Pressure to GO despite missing statuses | Status soft-required if Meta doesn’t emit in test; document |

---

## Estimated Effort

| Track | Estimate |
|-------|----------|
| Meta + credential wiring | 0.5–1 day (+ Meta verification wait calendar days) |
| E2E execution + evidence | 0.5–1 day |
| Hotfixes if found | Variable (cap: return to owning WA-00x) |
| GO/NO-GO write-up | 0.5 day |
| **Total** | **~2–3 active days** (+ external Meta waits) |

---

## Cursor prompt (when approved)

```
Read @docs/integrations/whatsapp-production-program/README.md
and @docs/integrations/whatsapp-production-program/WA-005-first-live-customer-validation.md
and the WA-004 runbook.
Execute WA-005 validation only. Do not implement new features unless a GO blocker bug is found;
then fix under the owning workstream with explicit approval.
Record GO or NO-GO in WA-005-RESULT.md.
```

---

## Result template (create when executing)

Create `WA-005-RESULT.md` at execution time with:

- Customer / org name  
- Date  
- Option A/B  
- Checklist pass/fail  
- Evidence links  
- Decision: **GO** | **NO-GO**  
- Sign-off names  
