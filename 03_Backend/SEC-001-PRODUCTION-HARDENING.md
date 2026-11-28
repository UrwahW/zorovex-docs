# SEC-001 — Production Security Hardening

**Status:** Approved

**Priority:** Critical (Before Production)

**Type:** Hardening Only

---

# Objective

This PR is **NOT** a feature PR.

This PR exists only to harden the production environment.

The goal is to increase security **without changing existing application behaviour**.

No business logic should change.

No workflows should change.

No AI Runtime behaviour should change.

No CRM behaviour should change.

No Booking behaviour should change.

No UI behaviour should change.

The platform should behave exactly the same after this PR.

Only security posture should improve.

---

# NON-NEGOTIABLE RULES

## Rule 1

Do NOT redesign authentication.

---

## Rule 2

Do NOT redesign AI Runtime.

---

## Rule 3

Do NOT redesign Gateway architecture.

---

## Rule 4

Do NOT redesign Conversation Intelligence.

---

## Rule 5

Do NOT redesign Business Brain.

---

## Rule 6

Do NOT redesign CRM.

---

## Rule 7

Do NOT redesign APIs.

---

## Rule 8

Do NOT change frontend behaviour.

---

## Rule 9

Do NOT introduce breaking database changes.

Only additive migrations are allowed.

---

## Rule 10

Backward compatibility is mandatory.

Every existing integration must continue working.

---

# Scope

Only implement the following items.

Nothing else.

---

# SEC-001A

## Remove Production Gateway Key Fallback

Current production must never silently fall back to:

development-channel-gateway-key

Requirements:

- Keep fallback for local development only.
- Production must fail closed.
- If the gateway key is missing in production:
  - Log an error.
  - Reject requests.
  - Never use a default key.

This must not affect development.

---

# SEC-001B

## Email Verification Enforcement

Current registration flow must remain unchanged.

Do NOT redesign registration.

Instead:

Prevent access to protected API endpoints for users whose email is not verified.

Exceptions:

- Verify Email
- Resend Verification
- Logout
- Login

Everything else should require a verified account.

Do not modify workflow logic.

Do not modify session handling.

---

# SEC-001C

## Global Rate Limiting

Introduce infrastructure-level rate limiting.

Do not modify controllers.

Use middleware.

Suggested limits:

Authentication:

10 requests/minute

Gateway:

60 requests/minute

AI Runtime:

Subscription-aware limits

General API:

300 requests/minute/IP

Return:

429 Too Many Requests

No business logic changes.

---

# SEC-001D

## SSL Enforcement

Production only.

Enable:

- force_ssl
- HSTS
- Secure Cookies

Development remains unchanged.

---

# SEC-001E

## Host Allowlist

Configure:

config.hosts

Production only.

Development unchanged.

---

# SEC-001F

## Security Headers

Add production-safe headers.

Examples:

- CSP
- X-Frame-Options
- X-Content-Type-Options
- Referrer Policy

Headers only.

No frontend changes.

---

# Explicitly Out of Scope

The following MUST NOT be implemented in this PR.

- PostgreSQL RLS
- MFA
- RS256 JWT migration
- New Authentication Service
- Gateway redesign
- New secrets architecture
- Field-level encryption
- Business Learning Engine
- Prompt Injection redesign
- AI Runtime redesign
- Conversation redesign
- Stripe
- WAF
- Cloudflare
- Infrastructure redesign

Those belong to future security milestones.

---

# Testing

Provide tests proving:

- Existing login still works.
- Existing refresh token flow still works.
- Existing AI Runtime still works.
- Existing Booking Engine still works.
- Existing CRM still works.
- Existing WhatsApp flow still works.
- Existing Meta integrations still work.
- Existing n8n integrations still work.

---

# Deliverables

Provide:

- Security changes made
- Files changed
- Tests added
- Risk assessment
- Regression assessment

Finally confirm:

No existing customer workflow changed.

No AI Runtime logic changed.

No Booking logic changed.

No CRM logic changed.

No frontend behaviour changed.

Only production security posture improved.