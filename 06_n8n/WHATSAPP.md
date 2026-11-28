# WhatsApp (Phase 1 — Cloud self-serve)

> Status: Canonical for Cloud Embedded Signup. Coexistence is Phase 2 (not implemented).

## Customer onboarding (normal path)

Customer → **Connect WhatsApp** → Meta Embedded Signup → automatic setup → **Connected**

Flow:

1. Meta Embedded Signup (platform Tech Provider app)
2. Code exchange → encrypted token in Rails
3. Persist WABA / phone metadata
4. Subscribe WABA (`subscribed_apps`)
5. Cloud phone `/register` (PIN never logged or persisted)
6. Active `ChannelEndpoint` upsert (`phone_number_id` → organization)
7. Post-connect sync → Connected

Ownership: customer-owned Meta Portfolio / WABA / phone. Zorovex connects; it does not own the WhatsApp assets.

## Architecture

```
Customer-owned Meta assets
  → Meta Embedded Signup
  → Rails encrypted tenant credentials
  → ChannelEndpoint
  → phone_number_id → organization
  → ChannelOutboundDelivery

Inbound:
Meta → /webhook/meta → n8n transport → phone_number_id → Rails resolver → org-scoped processing
```

n8n is transport-only. It must never be the authority for customer WhatsApp credentials.

## Staff paste

**Platform-admin break-glass recovery only** (`WA_STAFF_PASTE_BREAK_GLASS=true` + reason + audit).  
Not a normal onboarding path. Disabled by default; API rejects when off.

## Not supported as architecture

- Per-customer Meta apps / WABAs created by Zorovex staff
- Per-customer Meta webhook URLs (`/webhook/whatsapp/:organizationId` as production Meta path)
- Customer WhatsApp tokens in n8n credential vault, ENV, or workflow config

## Outbound / Growth

- Outbound: `ChannelOutboundDelivery` (unchanged)
- Growth: `OutboundIntent` (unchanged)

## Phase 2 — Coexistence (implemented in app repo)

Second mode: **Connect & Keep WhatsApp Business App**

- Meta `featureType`: `whatsapp_business_app_onboarding`
- Session event: `FINISH_WHATSAPP_BUSINESS_APP_ONBOARDING`
- Skip Cloud `/register`
- Post-connect: `smb_app_data` → contacts then history (24h window)
- Webhooks: `history`, `smb_app_state_sync`, `smb_message_echoes` via `/webhook/meta`
- Still: phone_number_id → ChannelEndpoint → organization; Rails-owned tokens; ChannelOutboundDelivery / OutboundIntent unchanged

Canonical doc: `AI-CRM-Dashboard/docs/integrations/WHATSAPP-COEXISTENCE.md`
