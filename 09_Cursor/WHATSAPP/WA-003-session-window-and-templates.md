# WA-003 — Session Window & Templates

**Program:** WhatsApp Production Program  
**Status:** Prepared — **deferred until after WA-005** (Option A)  
**Order:** 5 of 5 (WA-001 → WA-002 → WA-004 → WA-005 → **WA-003**)  
**Blocks:** Nothing for first commercial milestone  
**Commercial mode:** **Option A — Session MVP** — do not implement Meta templates before first live customer unless operational evidence proves they are required

---

## Goal

Enforce WhatsApp’s **24-hour customer-care window** for free-form text, and implement **Cloud API template (HSM) send** for approved proactive purposes — wiring existing `MetaMessagingWindow` and `WhatsappHsmCatalog` into the real delivery paths.

---

## Scope

### In scope

1. **Commercial mode (locked: Option A)**
   - Option A is recorded on the program README.
   - Implement Option A acceptance set unless a program amendment upgrades to Option B after WA-005 evidence.

2. **Session window enforcement**
   - Before free-form Graph text send (staff, AI session reply is in-window by definition if inbound just arrived; still guard proactive/staff paths), call `Comms::MetaMessagingWindow` (or equivalent single service).
   - If window closed: **do not** send free-form text; return clear error to API/UI (`messaging_window_closed`).

3. **HSM / template Graph send**
   - Implement WhatsApp Cloud API `type: template` send in the outbound delivery stack (Rails primary; n8n only if still on send path).
   - Resolve template name/language via `Comms::WhatsappHsmCatalog` for purposes:
     - `appointment_reminder`
     - `appointment_no_show`
   - Support org metadata override + ENV fallbacks already defined by the catalog.
   - Proactive / `OutboundIntent` / reminder flows that currently render plain text must use HSM when window closed (Option B) or skip/ defer with explicit reason (Option A).

4. **Minimal configuration surface**
   - Document how to set template names (credentials_metadata `whatsapp_hsm_templates` and/or ENV).
   - No full Meta template approval UI required (Product Maturity); mapping config is enough.

### Out of scope

- Meta template creation/approval inside Zorovex
- Interactive buttons/lists outbound
- Image/document outbound
- Marketing broadcast blasts / segment campaigns
- Embedded Signup
- Changing booking reminder *business* rules beyond channel delivery mechanism

### Launch blockers covered

| Audit ID | Coverage |
|----------|----------|
| L4 | Template Graph send (Option B required; Option A documents deferral) |
| L5 | 24h window enforcement |

---

## Dependencies

| Dependency | Notes |
|------------|-------|
| **WA-005 GO** (first live customer) | Required before starting WA-003 under Option A |
| **WA-001 / WA-002** | Hardened send + status truth |
| Operational evidence | Templates only if session-only ops prove insufficient |
| Existing `WhatsappHsmCatalog`, `MetaMessagingWindow` | Wire when this workstream starts |

---

## Acceptance Criteria

### Always (Option A or B)

- [ ] Free-form text send is blocked when `MetaMessagingWindow.open?` is false, with explicit error (no silent Graph failure).
- [ ] In-session customer reply (inbound within window) still sends free-form text successfully.
- [ ] Unit specs for window open/closed behavior on staff/proactive send paths.
- [ ] Docs updated: what staff can send when, and how template names are configured.

### Option A only (Session MVP)

- [ ] Product promise matrix states: no proactive WhatsApp outside 24h.
- [ ] Reminder/proactive WhatsApp either skipped with logged reason or not scheduled on WhatsApp channel when window closed.
- [ ] HSM send may exist behind flag but is **not** required for WA-005.

### Option B only (Templates included)

- [ ] Graph template payload send succeeds against Meta in staging with a real approved template name.
- [ ] `appointment_reminder` and `appointment_no_show` resolve via catalog and send as templates when used by reminder/proactive flows outside window.
- [ ] Template send failures mark message/intent failed (WA-002 contract).
- [ ] WA-005 cannot GO on Option B without at least one successful template delivery test on the live WABA.

---

## Testing Strategy

1. **Unit:** Window boundary (±1s around 24h); catalog resolve org/ENV; template body builder.
2. **Service:** Proactive outbound with closed window → HSM (B) or skip (A).
3. **Integration:** Mock Graph template + text endpoints.
4. **Manual staging:**  
   - Message in-window → text OK.  
   - Force closed window → text blocked.  
   - Option B: template send to allowlisted test number.

---

## Rollback Strategy

1. Flags: `WHATSAPP_ENFORCE_MESSAGING_WINDOW`, `WHATSAPP_HSM_SEND`.
2. Disable HSM → fall back to pre-WA-003 text-only (document as non-compliant for proactive).
3. Revert reminder wiring to plain text only in emergency (not for production customers on Option B).

---

## Risks

| Risk | Mitigation |
|------|------------|
| Template name mismatch / not approved | Ops checklist; fail with clear Meta error |
| Parameter ordering wrong for HSM | Fixture tests per template purpose; start with simple body templates |
| AI path assumes always-text | Session replies stay text; only proactive switches |
| Option A sold as full WhatsApp | WA-004 promise matrix must match |

---

## Estimated Effort

| Track | Estimate |
|-------|----------|
| Window enforcement on send paths | 1–1.5 days |
| Template Graph send + catalog wire | 2–3 days |
| Reminder / OutboundIntent integration | 1–2 days |
| Tests + docs + Option A/B branching | 1 day |
| **Total** | **~5–8 engineering days** (Option A may land at low end) |

---

## Cursor prompt (when approved)

```
Read @docs/integrations/whatsapp-production-program/README.md
and @docs/integrations/whatsapp-production-program/WA-003-session-window-and-templates.md.
Confirm Option A or B is recorded. Implement WA-003 only.
Stop when Acceptance Criteria for that option are met. Do not start WA-004.
```
