# ENGINEERING TASK

ID

SMS-MARKETING-001

Sprint

Growth / COMMS

Title

SMS Marketing Channel — Foundation & Campaigns

Status

Phase 1–2 implemented in app (production send disabled)

Depends On

COMMS-001, Growth Broadcasts, Audience / Reusable Audiences, OutboundIntent lifecycle

---

# Objective

Add SMS Marketing as a channel inside the existing Growth Broadcasts experience, delivering exclusively through COMMS + `OutboundIntent`. Production promotional sending stays disabled until a real provider, sender registration, consent, country compliance, and billing are approved.

---

# Architecture audit findings

## Existing extension points (reuse)

| Area | Authority | Path |
|------|-----------|------|
| Campaign surface | Growth Broadcasts | `Broadcast`, `Broadcasts::*`, `/growth/broadcasts` |
| Audience | Audience run + membership editor | `Audience::Run`, `Audience::Eligibility`, segment/simulators |
| Delivery authority | `OutboundIntent` | `OutboundIntents::Scheduler` → `Lifecycle` → `Comms::ProactiveOutbound` |
| Thread/message ledger | COMMS | `CommunicationThread`, `Message` |
| Provider pattern | Integrations adapters | `Integrations::Providers::BaseAdapter`, `CredentialEncryptor` |
| Channel readiness | Identity eligibility | `Growth::IdentityEligibility::ChannelAssessment` |
| Feature gating | ENV + org entitlements | e.g. `FEATURE_GROWTH_BROADCASTS` |
| Contact consent (V1) | CRM | `contacts.marketing_consent`, `contact_channel_identities.opt_in` |

## Audit reconciliation (post Phase 1–2)

Independent audits ([Audit COMMS OutboundIntent](6f601e18-e0a5-4c53-99b1-98212effae1f), [Audit Growth Marketing CRM](5f180325-9564-41ba-9c48-306b499f76ff), [Audit billing metering](f666cf73-a4ef-4877-a7a4-a37fb921a6bb)) confirmed Broadcasts + OutboundIntent as the correct spine.

**Intentional deviation from COMMS audit “add sms to DELIVERABLE_CHANNELS + Twilio”:** SMS delivers through `Integrations::Sms::*` branched in `StaffOutboundDeliveryService`, not Meta `ChannelOutboundDelivery`. Keeps WhatsApp behaviour unchanged and avoids hard-coding Twilio as the production SMS provider.

**Billing:** `sms_marketing` (boolean) + `sms_segments` (quantity, default `0`) are in CapabilityRegistry / PlanBundles. Segment metering uses idempotent `sms_usage_records`. Commercial pack prices and default allowances are **not** invented — grant explicit quantities after approval.

**Audience accuracy follow-up:** SMS reachability requires normalized E.164 on the contact phone (identity alone insufficient). SMS-only audiences reuse `Sms::Audience::Evaluate` (consent, suppression, destination country). Destination country fails closed; never inferred from sender registration country.

## Gaps (must address; do not invent parallel systems)

1. **SMS not deliverable via Meta path** — `Integrations::ChannelOutboundDelivery::DELIVERABLE_CHANNELS` stays Meta-only; SMS uses dedicated adapter registry.
2. **No production SMS provider adapter** — Twilio adapter exists for **voice only**; must not become the hard-coded production SMS provider.
3. **Consent V1 too loose for promo SMS** — `Audience::Eligibility` treats `marketing_consent == null` as eligible. SMS promotional sends must **exclude unknown** consent and keep transactional separate.
4. **No SMS consent evidence / org suppression / STOP handling**.
5. **No sender identity / country registration model**.
6. **No SMS segmentation or configurable pricing** (provider cost vs customer charge vs margin).
7. **No message usage metering** for SMS (or Meta channels).
8. **Submitted vs delivered conflation** — `StaffOutboundDeliveryService` marks Meta accepts as `delivered`. SMS must record **submitted/sent** on accept and **delivered** only on provider callback. Do not change WhatsApp behaviour.
9. **No org-level SMS feature flag** — follow Broadcasts ENV pattern plus org readiness checks.

## Non-negotiable decisions

1. SMS campaigns are **Broadcasts with `primary_channel = sms`** — no parallel campaign aggregate.
2. Delivery creates `OutboundIntent` rows (`producer: growth_broadcasts` or `sms_marketing`, purpose by category).
3. SMS delivery goes through a **dedicated** `Integrations::Sms::*` path invoked from COMMS; Meta Graph path untouched.
4. Production send requires `FEATURE_SMS_MARKETING`, `FEATURE_SMS_PRODUCTION_SEND`, approved sender for country+category, configured non-mock provider, consent/suppression pass, and usage limits.
5. Business decisions (consent, eligibility, pricing, delivery) are **deterministic** — no LLM.
6. Mock provider is the only send path until a provider is selected and approved.

---

# Domain model

## Tables

- `sms_sender_identities` — org, country, sender_id/number, provider_key, message_category, registration_status, approval metadata, active
- `sms_consent_records` — org, contact, status (granted/revoked/unknown), source, evidence, timestamps, message_category scope
- `sms_suppression_entries` — org-scoped phone/contact suppression with reason + timestamps
- `sms_provider_configs` — org provider readiness; credentials via ciphertext (CredentialEncryptor); never returned to frontend
- `sms_pricing_rates` — optional configurable provider_cost / customer_charge by country (+ optional network); no hard-coded sell prices
- `sms_usage_records` — idempotent metering per intent/provider_message_id

## Broadcast extensions

- `primary_channel` (nullable; `sms` for SMS campaigns)
- `message_category` (`promotional` | `transactional`)
- `sms_sender_identity_id`
- `archived_at`

---

# Delivery path

```
Broadcasts::Send (SMS gate)
  → OutboundIntents.schedule! (idempotency broadcast:id:contact:id)
  → Comms::DeliverOutboundIntentJob
  → OutboundIntents::Lifecycle.deliver!
  → Comms::ProactiveOutbound (frozen channel=sms)
  → Comms::StaffOutboundDeliveryService (sms branch)
  → Integrations::Sms::OutboundDelivery
  → ProviderRegistry → MockProvider | (future real adapter)
  → callbacks → status + Sms::Usage::Recorder (idempotent)
```

---

# Phases

| Phase | Scope | Prod send |
|-------|-------|-----------|
| 1 | Contract, models, consent/suppression, mock provider, segmentation, COMMS hook, tests | Disabled |
| 2 | Campaign CRUD/duplicate/archive, audience, composer, estimate, test-send, UI | Disabled |
| 3 | Real provider adapter + callbacks + usage | Flag-gated |
| 4 | Scheduling polish, analytics, ops monitoring | Flag-gated |

---

# Acceptance (Phase 1–2)

- [x] Contract documented; gaps listed
- [x] Feature flag off by default; production send separate flag
- [x] Mock provider only; no real SMS in tests
- [x] Consent unknown excluded for promotional
- [x] Suppression + STOP keyword processing
- [x] GSM-7 / UCS-2 segment estimation
- [x] Cost estimate only when pricing rates configured
- [x] OutboundIntent used for campaign send intents
- [x] WhatsApp / Meta delivery behaviour unchanged (SMS branched separately in StaffOutboundDelivery)
- [x] Org-scoped APIs and records

Automated tests (2026-11-01): `bundle exec rspec spec/services/sms spec/services/integrations/sms` — **25 examples, 0 failures**.

---

# Still required before production

1. Select and approve a real SMS provider (do not hard-code Twilio/Vonage/Telnyx).
2. Implement provider adapter + register in `Integrations::Sms::ProviderRegistry`.
3. Country-specific sender registration workflows (PK vs AE differ).
4. Configure `sms_pricing_rates` (provider cost + customer charge); never invent prices.
5. Enable `FEATURE_SMS_PRODUCTION_SEND` only after compliance/billing sign-off.
6. Wire tracked links / conversions if product requires them.
7. Phase 4 ops monitoring dashboards.
