# WA-004 — Assisted Customer Onboarding

**Program:** WhatsApp Production Program  
**Status:** Prepared — blocked until WA-002 accepted  
**Order:** 3 of 5 (WA-001 → WA-002 → **WA-004** → WA-005 → WA-003)  
**Blocks:** WA-005 execution; sales/support honesty  
**Commercial mode:** Option A — Session MVP (promise matrix must say no templates required for launch)

---

## Goal

Package WhatsApp connect as a **white-glove assisted service** for non-technical business owners: clear promises, staff runbook, and owner-facing readiness language — **without** building Embedded Signup.

---

## Scope

### In scope

1. **Promise matrix (internal + customer-safe)**
   - Document what WhatsApp includes after WA-001–003 (session replies, statuses, templates per Option A/B, human takeover, etc.).
   - Explicit exclusions: Embedded Signup, DIY Phone Number ID self-serve, Coexistence, broadcasts (unless Option B scoped), interactive/media outbound if not shipped.

2. **Assisted onboarding runbook**
   - Single checklist for Zorovex onboarding staff: Meta steps (link existing playbooks), Zorovex platform wizard steps, entitlement, E2E test, handoff to owner.
   - SLA expectation (e.g. one scheduled session once Meta assets ready).
   - Cutover warning: Cloud API registration may log out WhatsApp Business app on that number.

3. **Owner-language readiness (product)**
   - Improve `/business/channels/whatsapp` (and/or Channel Connections) copy so owners see traffic-light readiness and **next action in plain language**.
   - Hide or de-emphasize raw Phone Number ID / n8n / App Secret concepts from tenant UI.
   - Do **not** move Meta credential vault out of platform admin in this workstream (assisted model keeps secrets with staff).
   - Optional: “Book setup / Contact Zorovex” CTA if support link exists; no fake DIY connect button.

4. **Staff tooling clarity**
   - Platform channel onboarding wizard labels: mark “Internal — staff only”; clarify Webhooks & n8n as usually already done.
   - Link to runbook from ops docs.

5. **Failure dictionary (short)**
   - Map common failures (`credentials_unavailable`, wrong org, no POST, OAuth 190, window closed) → one owner/staff sentence + what to check.

### Out of scope

- Meta Embedded Signup / OAuth
- Full self-serve credential entry by owners
- Rebuilding Meta playbooks from scratch (link + tighten)
- New billing SKUs (may *document* recommended packaging only)
- WA-005 live customer execution (this workstream prepares the package)

### Findings covered

| Readiness item | Coverage |
|----------------|----------|
| Assisted runbook + SLA (C7) | Primary |
| Promise matrix (C8) | Primary |
| Plain-language readiness (C6) | Primary |
| Persona gap (owner vs platform) | Primary |
| Embedded Signup | Explicitly deferred — CTA may say “we connect it for you” |

---

## Dependencies

| Dependency | Notes |
|------------|-------|
| **WA-001–002 accepted** | Promise matrix must match shipped behavior |
| Option A locked | Matrix: session replies; no HSM promise pre–WA-003 |
| Existing docs | `WHATSAPP-*-*.md`, `NEW-BUSINESS-CHANNEL-ONBOARDING.md`, WhatsApp Ops page |
| Frontend WhatsApp Ops / Channel Connections | Copy/UX only; no backend redesign required unless status fields need clearer mapping |

---

## Acceptance Criteria

- [ ] `PROMISE-MATRIX.md` (or section in program README) published: Includes / Excludes / Assisted requirements.
- [ ] `ASSISTED-ONBOARDING-RUNBOOK.md` published with step order, roles (Owner vs Zorovex staff), cutover warning, E2E gate pointing at WA-005.
- [ ] Tenant WhatsApp Ops (or Connections) shows plain-language status + next action; no n8n instructions in tenant UI.
- [ ] Platform wizard copy identifies staff-only credential steps.
- [ ] Failure dictionary covers at least: no inbound POST, wrong tenant, missing credentials, expired token, messaging window closed, signature/env mismatch.
- [ ] Promise matrix states Option A: session replies only; templates not part of first milestone.
- [ ] Sales/support reviewed matrix (checkbox sign-off in doc).
- [ ] No Embedded Signup implementation shipped under this ID.
- [ ] No Meta template implementation shipped under this ID.

---

## Testing Strategy

1. **UX review:** Walk persona “salon owner” through tenant WhatsApp surfaces — can they explain status without Meta jargon?
2. **Ops dry-run:** Staff follows runbook on a staging org (credentials fake/sandbox) — checklist completable without tribal knowledge.
3. **Copy QA:** Promise matrix vs actual WA-001–002 AC (+ Option A) — no contradictions.
4. **Light frontend tests** if components change (existing patterns).

---

## Rollback Strategy

1. Revert frontend copy PRs; restore prior WhatsApp Ops strings.
2. Docs can remain as draft/`deprecated` if commercial posture changes.
3. No data migration.

---

## Risks

| Risk | Mitigation |
|------|------------|
| Over-promising in matrix | Gate on WA-001–002 AC + Option A only |
| Owners still find Platform Admin | Access control + nav: credentials stay platform-only |
| Runbook drifts from Meta UI | Link canonical Meta playbooks; date the runbook |
| Support burden rises | Failure dictionary + clear “assisted only” marketing |

---

## Estimated Effort

| Track | Estimate |
|-------|----------|
| Promise matrix + runbook + failure dictionary | 1–2 days (product/eng/ops) |
| Tenant + platform copy/UX | 1–2 days |
| Review / sign-off | 0.5 day |
| **Total** | **~3–5 days** |

---

## Cursor prompt (when approved)

```
Read @docs/integrations/whatsapp-production-program/README.md
and @docs/integrations/whatsapp-production-program/WA-004-assisted-customer-onboarding.md.
Implement WA-004 only (docs + owner/staff copy). Do not implement Embedded Signup.
Stop when Acceptance Criteria are met. Do not start WA-005 execution without approval.
```
