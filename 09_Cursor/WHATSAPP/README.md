# WhatsApp Production Program

**Status:** WA-001 Architecture Review pending approval — **no implementation until Architecture Review is approved**  
**Source of truth:** Frozen implementation audit + Product Readiness Report (2026-08-02)  
**Product posture until WA-005 passes:** Assisted (white-glove) WhatsApp only — not DIY self-serve

---

## First commercial milestone (locked)

> **A real business can connect WhatsApp, receive customer messages, have AI reply reliably, and continue operations through Zorovex.**

Everything else is secondary (templates, broadcasts, Embedded Signup, multi-app scale, interactive/media outbound).

---

## Commercial decision (locked)

| Decision | Value |
|----------|--------|
| **Option** | **A — Session MVP** |
| **Meaning** | Free-form replies inside the customer-care session; no Meta template (HSM) requirement for first live customer |
| **Templates** | Do **not** implement Meta templates before the first live customer unless operational evidence proves they are required |
| **WA-003** | Deferred until **after** WA-005 |

---

## Purpose

Convert every Launch Blocker into ordered, approvable workstreams so Zorovex can take a first live WhatsApp customer to production without random fixes.

This program does **not** include Embedded Signup, Tech Provider, Coexistence, or multi-Meta-app scale. Those remain Platform Scale (post-program).

---

## Implementation order (locked)

| Order | ID | Title | Role for first milestone |
|-------|-----|-------|--------------------------|
| 1 | [WA-001](./WA-001-production-infrastructure.md) | Production Infrastructure | Reliable Meta edge + send hardening |
| 2 | [WA-002](./WA-002-status-synchronization.md) | Status Synchronization | Delivery/read/failed truth in COMMS |
| 3 | [WA-004](./WA-004-assisted-customer-onboarding.md) | Assisted Customer Onboarding | White-glove connect package |
| 4 | [WA-005](./WA-005-first-live-customer-validation.md) | First Live Customer Validation | GO/NO-GO on real number |
| 5 | [WA-003](./WA-003-session-window-and-templates.md) | Session Window & Templates | Post–first customer; Option A |

**WA-001 gate:** [Architecture Review](./WA-001-ARCHITECTURE-REVIEW.md) must be approved before code.

**Rule:** Do not start a workstream until the previous is accepted. Ops may prep Meta assets for WA-005 in parallel with eng, but validation execution waits for WA-004.

---

## Freeze rules

1. The audit findings are the **implementation specification**. Do not re-litigate scope inside a workstream.
2. Do not implement workstreams out of order.
3. Do not expand a workstream into Embedded Signup, interactive outbound, multi-number-per-org, multi-app secrets, or Meta templates (before WA-005) unless a program amendment is approved.
4. Implement only when Product/Eng approves the next ID **and** (for WA-001) Architecture Review is approved.

---

## How to run a workstream in Cursor

```
Read @docs/integrations/whatsapp-production-program/README.md
and the approved workstream file (e.g. WA-001).
For WA-001 also read WA-001-ARCHITECTURE-REVIEW.md (must be Approved).
Implement that workstream only.
Stop when Acceptance Criteria are met.
Do not start the next WA-00x without approval.
```

Canonical Cursor mirror (same files): `../zorovex-docs/09_Cursor/WHATSAPP/`  
(Also listed under WA prefix in `zorovex-docs/09_Cursor/START_HERE.md`.)

---

## Related docs (read-only context)

- `docs/integrations/CHANNEL-INTEGRATION-GUIDE.md`
- `docs/integrations/WHATSAPP-LIVE-PHONE-SETUP.md`
- `docs/integrations/WHATSAPP-DEDICATED-WABA-ONBOARDING.md`
- `docs/integrations/NEW-BUSINESS-CHANNEL-ONBOARDING.md`
- `docs/operations/WhatsApp.md`
- `zorovex-docs/00_ADR/ADR-013-Integration-Architecture.md`
- `zorovex-docs/09_Cursor/INTEGRATIONS/INTEGRATIONS-001.md`
- `zorovex-docs/09_Cursor/INTEGRATIONS/N8N-001.md`

---

## Program exit criteria

WhatsApp Production Program reaches the **first commercial milestone** when WA-005 is **GO** under Option A.

Full program (including WA-003) completes when session-window/template work is accepted **if/when** operational evidence requires it after go-live.
