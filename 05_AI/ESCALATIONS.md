# Escalations & Conversation Ownership

> Status: Authoritative (PLATFORM-RELIABILITY-RELEASE-READINESS-002)

Deterministic human handoff and thread ownership rules for Zorovex Communications.

## Principles

1. **Ownership is a business decision**, not an LLM decision.
2. **AI Runtime** may request escalation; **Channels/Comms** own ownership state.
3. A customer-visible **staff reply establishes durable human ownership**.
4. A **timer must never independently return AI** while a staff claim is active.
5. A **timer must never convert a promised full handoff** into notify-only / AI-resume.
6. Hybrid means **AI may answer while staff are notified** — not dual simultaneous responders after a staff claim.

## Two customer-facing contracts

### A. Full human handoff (`handoff_mode: :full`)

Customer is told a human **will take over**.

Required:

- Durable `ownership=human` with hard control mode
- AI generation suppressed (`AiOutboundGate` blocks provider dispatch)
- No silence-based automatic resumption
- Survives refresh / reconnect (server ownership)
- Explicit authorised return to AI
- Staff notification + assignee / waiting-human session where applicable
- Audit: `HumanHandoffTriggered` with `mode=full`

Customer template (canonical):

> A team member will take over this conversation…

### B. Notify-only / Hybrid (`handoff_mode: :notify`)

Customer may be told a team member **has been notified**, but AI **may continue** routine help.

Required:

- `ownership=hybrid` (AI still eligible)
- Staff notification recorded
- Customer wording must **not** promise immediate human takeover
- A subsequent staff customer-visible reply upgrades to full human ownership

### C. Soft pause (`handoff_mode: :soft`) — non-commitment only

Temporary soft claim after a reply that did **not** promise takeover. May silence-resume for non-staff vias.

Must never be used when customer wording commits to a human handoff (e.g. off-topic second strike).

**Presentation:** Soft automatic pauses are **not** human responsibility. UI must show **AI paused** (not Human Active). Serializer escalation state: `ai_paused`.

### Delivery semantics (customer-visible outbound)

Provider HTTP accept / message id ⇒ CRM `sent` (`accepted_by_provider`).  
Recipient delivery / read ⇒ status webhooks ⇒ CRM `delivered` / `read`.  
Never invent delivery confirmation.

## Ownership values

| Value | Meaning |
|-------|---------|
| `ai` | AI may generate customer-visible replies |
| `human` | AI must not generate customer-visible replies |
| `hybrid` | AI may generate; staff are notified / watching |

## Staff claim vias (never auto-resume)

- `staff_outbound`
- `whatsapp_business_app`
- `facebook_page_inbox` / `instagram_business_inbox`

Hard claim when `FEATURE_COMMS_DURABLE_STAFF_OWNERSHIP` is ON **and** org is allowlisted (default OFF; empty allowlist = none).

## Feature flags

- `FEATURE_COMMS_DURABLE_STAFF_OWNERSHIP` — default **OFF**; empty org allowlist ⇒ no orgs
- `FEATURE_COMMS_META_CUSTOMER_PROFILE_ENRICH` — default **OFF** until staging Graph proof

## Related code

- `AiRuntime::EscalationContract`
- `AiRuntime::HumanHandoffService`
- `AiRuntime::EscalationEngine`
- `Channels::ThreadAiControl`
- `Channels::AiOutboundGate`
- `Channels::OutboundMessageLifecycle`
- `Channels::ConversationService#apply_post_send_escalation!`
