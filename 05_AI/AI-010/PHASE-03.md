# AI-010 — Phase 3
# Runtime Generalization

**Status:** Approved

**Parent Initiative:** AI-010 — Catalog-Aware Intent Classification

**Priority:** High

**Risk:** Medium–High

**Type:** Runtime Evolution

---

# Objective

Phase 3 is where the AI Runtime begins evolving from an industry-aware implementation into a truly industry-agnostic runtime.

This phase builds upon the infrastructure created in Phases 1 and 2.

The objective is **not** to replace the Runtime.

The objective is to progressively reduce hardcoded business assumptions while preserving deterministic behaviour.

The Runtime must continue behaving exactly as it does today.

---

# Vision

Current Runtime

```
Customer Message

↓

Intent Resolver

↓

Hardcoded Business Vocabulary

↓

Workflow
```

Target Runtime

```
Customer Message

↓

Intent Resolver

↓

Generic Intent Detection

+

Catalog Vocabulary

+

Conversation Context

+

Workflow Context

↓

Deterministic Workflow
```

The Runtime understands the business through configuration rather than assumptions.

---

# Guiding Principles

## Business nouns belong to Business Catalog.

Examples:

Salon

- Haircut
- Keratin
- Facial

Hotel

- Deluxe Room
- Executive Suite

Restaurant

- Buffet
- Table Reservation

Clinic

- Root Canal
- Teeth Cleaning

The Runtime should not need hardcoded knowledge of these services.

---

## Generic actions remain Runtime responsibilities.

Examples:

- Book
- Cancel
- Reschedule
- Ask
- Compare
- Change
- Confirm
- Accept
- Decline

These remain deterministic Runtime concepts.

---

# Scope

Review remaining Runtime components for business-specific assumptions.

Examples:

- Intent classification
- Clarification prompts
- Service understanding
- Requirement collection
- Entity interpretation
- Context interpretation

Where safe:

Replace business-specific assumptions with catalog-derived understanding.

---

# Confidence-Based Evidence

Avoid introducing more OR conditions.

Instead allow Runtime decisions to accumulate evidence.

Example:

Customer:

"I'd like keratin tomorrow."

Evidence:

Booking verb

+

Catalog match

+

Date detected

↓

Booking Workflow

The evidence model must remain deterministic.

Do NOT introduce probabilistic routing.

---

# Runtime Responsibilities

The Runtime continues to own:

- Intent detection
- Workflow selection
- Conversation state
- Requirement collection
- Deterministic execution

Business Catalog contributes vocabulary.

It does not own Runtime decisions.

---

# Existing Behaviour

Protect every existing production fix.

Examples:

✓ Booking interruptions

✓ Pricing interruptions

✓ Requirement collection

✓ Active booking state

✓ Resume after interruption

✓ Human handoff

✓ Contact collection

✓ Customer enrichment

✓ Entity extraction

✓ Conversation summaries

Nothing may regress.

---

# Multi-Industry Validation

Validate against multiple industries.

Examples:

Salon

Dental

Clinic

Restaurant

Hotel

Spa

Fitness

Automotive

Professional Services

Retail

Every industry should reach the same Runtime through configuration rather than code branches.

---

# Explicitly Out of Scope

Do NOT:

- Rewrite WorkflowEngine
- Rewrite BookingWorkflow
- Rewrite Planner
- Rewrite DialogueState
- Rewrite Business Learning
- Rewrite Business Brain
- Rewrite CRM
- Rewrite Runtime Inspector

Do not replace deterministic execution.

---

# Regression Gates

Before merging:

Verify:

- Booking unchanged
- Cancellation unchanged
- Reschedule unchanged
- Handoff unchanged
- Requirement collection unchanged
- Existing Runtime unchanged

Run full Runtime regression suite.

No production workflow may change.

---

# Required Tests

Existing Runtime suite.

Existing Booking suite.

Existing Workflow suite.

Existing Conversation suite.

New multi-industry tests.

Golden conversation tests.

Cross-industry regression tests.

---

# Deliverables

Provide:

- Runtime audit
- Multi-industry validation report
- Evidence model documentation
- Files changed
- Regression report
- Performance report

---

# Success Criteria

The Runtime no longer depends primarily on hardcoded business nouns.

Business understanding increasingly comes from Business Catalog.

Existing deterministic behaviour remains unchanged.

No customer-visible regressions occur.

---

# Cursor Instructions

This phase modifies Runtime internals only where absolutely necessary.

Do not redesign the Runtime.

Do not remove existing heuristics.

Do not remove SERVICE_ALIASES.

Do not remove keyword lists.

Prefer augmentation over replacement.

Every Runtime change must demonstrate that production behaviour remains unchanged.

If uncertainty exists, preserve the existing implementation.

Regression prevention takes precedence over architectural purity.