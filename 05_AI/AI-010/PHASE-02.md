# AI-010 — Phase 2
# Catalog-Aware Intent Classification

**Status:** Approved

**Parent Initiative:** AI-010 — Catalog-Aware Intent Classification

**Priority:** High

**Risk:** Medium

**Type:** Runtime Enhancement

---

# Objective

Introduce Catalog-Aware Intent Classification while preserving 100% backward compatibility.

The CatalogVocabulary service created in Phase 1 will now participate in intent classification.

This phase does **NOT** replace the existing heuristics.

It augments them.

Current production behaviour remains the baseline.

---

# Guiding Principle

The Business Catalog provides additional evidence.

It never overrides deterministic runtime behaviour.

The Runtime remains deterministic.

The Catalog improves understanding.

It does not make decisions.

---

# Scope

Implement only the following.

---

# IntentResolver Integration

Allow:

```ruby
IntentResolver.classify(
  message:,
  context:,
  organization: nil
)
```

organization remains optional.

When organization is nil:

Runtime behaviour must be identical to today.

This is a strict backwards compatibility requirement.

---

# ExecutionPipeline

ExecutionPipeline may pass:

```ruby
organization:
```

into IntentResolver.

No other caller should be modified unless absolutely required.

Evaluation tools should continue operating without organization.

---

# Catalog Evidence

CatalogVocabulary should contribute evidence only.

It should never directly choose an intent.

Current heuristics continue to execute.

Examples:

Current

```
Regex

↓

Intent
```

Phase 2

```
Regex

+

Catalog Evidence

↓

Intent
```

---

# Matching Rules

CatalogVocabulary may contribute evidence for:

- Service mentions
- Category mentions
- Package mentions

Do NOT:

- Detect booking intent from catalog alone
- Detect cancellation from catalog
- Detect reschedule from catalog
- Detect handoff from catalog

Intent continues to come from customer language.

---

# Booking Safety

Booking intent must continue to require explicit booking signals.

Examples:

- book
- schedule
- reserve
- appointment
- availability

Catalog service names must never create booking intent by themselves.

Example:

```
Deluxe Room
```

must never automatically become:

Booking Intent

Likewise:

```
Keratin
```

must not imply booking.

Catalog only enriches understanding.

---

# Existing Heuristics

Retain completely.

Do NOT modify:

- SERVICE_ALIASES
- INTENT_TRIGGERS
- Existing regex
- Existing booking detection
- Existing pricing logic
- Existing cancellation logic
- Existing reschedule logic
- Existing interruption logic

Nothing is removed.

---

# Existing Production Fixes

Protect all current production fixes.

Including:

- Booking interruptions
- Pricing interruptions
- Requirement collection
- Contact collection
- Dialogue state
- Human handoff
- Active booking behaviour
- Booking resume
- Entity extraction
- Customer enrichment

No regression is acceptable.

---

# Evidence Model

Catalog evidence should remain lightweight.

Examples:

```
Customer:

"I want keratin."

↓

Catalog Match

Keratin

↓

Evidence

+

Existing Heuristics

↓

Services Intent
```

Do not implement a complete confidence engine yet.

Future phases may extend this.

---

# Regression Protection

For every modified file provide:

- Existing behaviour
- New behaviour
- Existing tests
- New tests
- Risk assessment

If any behaviour changes unexpectedly:

STOP.

Do not continue.

---

# Required Tests

Regression tests:

- All existing IntentResolver tests
- All Runtime tests
- Booking tests
- Workflow tests
- Conversation tests

New tests:

✓ Salon organization

✓ Hotel organization

✓ Dental organization

✓ Restaurant organization

✓ Empty catalog

✓ Unknown services

✓ Mixed catalog

✓ Duplicate services

✓ Multi-word services

✓ Existing salon behaviour unchanged

---

# Out of Scope

Do NOT:

- Replace heuristics
- Remove aliases
- Remove regex
- Modify WorkflowEngine
- Modify BookingWorkflow
- Modify Planner
- Modify RequirementEngine
- Modify DialogueState
- Modify Business Learning
- Modify Business Brain
- Modify Runtime Inspector

No workflow routing changes.

No deterministic execution changes.

---

# Deliverables

Provide:

- Updated IntentResolver
- Integration tests
- Regression report
- Behaviour comparison
- Files changed
- Risk assessment

---

# Verification

Confirm:

✓ Booking unchanged

✓ Reschedule unchanged

✓ Cancellation unchanged

✓ Human handoff unchanged

✓ Dialogue State unchanged

✓ Requirement collection unchanged

✓ CRM unchanged

✓ Business Learning unchanged

✓ Runtime Inspector unchanged

✓ Existing Runtime behaviour preserved

---

# Stop Condition

After Phase 2 completes:

STOP.

Do not begin Runtime Generalization.

Wait for architectural approval before continuing.

---

# Cursor Instructions

Implement Phase 2 only.

Treat the current production Runtime as the source of truth.

CatalogVocabulary augments the Runtime.

It does not replace the Runtime.

Maintain complete backwards compatibility.

If any workflow changes unexpectedly, stop immediately and document the regression instead of attempting to fix it automatically.

No phase beyond Phase 2 may begin without explicit approval.