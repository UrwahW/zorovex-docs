# AI-010 — Phase 1
# Catalog Vocabulary Foundation

**Status:** Approved

**Parent Initiative:** AI-010 — Catalog-Aware Intent Classification

**Priority:** High

**Risk:** Very Low

**Type:** Foundation

---

# Objective

Create the foundational infrastructure required for Catalog-Aware Intent Classification.

This phase introduces a new CatalogVocabulary service that exposes normalized, read-only business vocabulary from the Business Catalog.

This phase does **NOT** change runtime behaviour.

This phase does **NOT** change workflow routing.

This phase does **NOT** change AI Runtime decisions.

This phase builds infrastructure only.

---

# Why

The current AI Runtime already performs deterministic workflow selection successfully.

Business-specific vocabulary is one of the last remaining areas that still relies on hardcoded heuristics.

Before we can improve intent classification, we need a reusable vocabulary service that understands a business's configured catalog.

This service will become the foundation for future phases.

---

# Scope

Implement ONLY the following.

## New Service

Create:

```text
backend/app/services/ai_runtime/catalog_vocabulary.rb
```

Responsibilities:

- Read Business Catalog
- Read published services
- Normalize names
- Build vocabulary index
- Extract distinctive tokens
- Build phrase matcher
- Build token matcher
- Cache results per request

The service must be completely read-only.

It must not modify the Business Catalog.

---

# Vocabulary Sources

Use only:

- Business Services
- Service Categories (if already available)
- Active services
- Published services

Future support for Products, Staff, Resources, etc. is explicitly out of scope.

---

# Normalization

Normalize consistently.

Examples:

Hair Cut

↓

hair cut

↓

haircut

Deluxe Room

↓

deluxe room

Teeth Cleaning

↓

teeth cleaning

Normalization must never invent synonyms.

Only normalize formatting.

---

# Matching Rules

Support:

- Exact phrase matching
- Normalized phrase matching
- Distinctive token matching

Do NOT match generic words.

Examples of generic words that must never become standalone matches:

- room
- service
- class
- package
- treatment
- appointment
- session

Instead:

```
Deluxe Room

↓

Deluxe Room (highest confidence)

↓

Deluxe (medium confidence)

↓

Room (ignored)
```

---

# Public API

Expose methods similar to:

- service_names
- normalized_names
- distinctive_tokens
- phrase_matches(message)
- token_matches(message)

Do not expose workflow logic.

Do not expose intent logic.

This is a vocabulary utility only.

---

# Caching

Vocabulary should be generated once per request.

Reuse it through existing request-scoped caching mechanisms.

Avoid repeated database queries.

---

# Out of Scope

Do NOT:

- Modify IntentResolver
- Modify WorkflowRouter
- Modify WorkflowEngine
- Modify BookingWorkflow
- Modify DialogueState
- Modify Planner
- Modify RequirementEngine
- Modify Business Learning
- Modify Business Brain
- Modify Conversation Intelligence
- Modify Runtime Inspector

Do not touch:

- SERVICE_ALIASES
- INTENT_TRIGGERS
- Workflow routing
- Existing regex
- Existing heuristics

No runtime behaviour may change.

---

# Regression Protection

This phase must produce zero behavioural changes.

All existing tests should continue passing unchanged.

This PR should introduce infrastructure only.

---

# Required Tests

Create dedicated unit tests covering:

- Empty catalog
- Single service
- Multiple services
- Duplicate service names
- Multi-word services
- Unicode service names
- Phrase matching
- Token matching
- Generic token rejection
- Performance
- Request caching

---

# Deliverables

Provide:

- CatalogVocabulary implementation
- Unit tests
- Public API documentation
- Performance notes

---

# Verification

Confirm:

- No runtime behaviour changed.
- No workflow behaviour changed.
- No booking behaviour changed.
- No intent classification changed.
- No Business Learning changes.
- No Business Brain changes.
- No AI Runtime decision changes.

This phase is complete only if it is entirely additive and introduces zero regressions.

---

# Cursor Instructions

Before implementing:

1. Review the current AI Runtime.
2. Treat the current implementation as the production baseline.
3. Build CatalogVocabulary as a completely isolated service.
4. Do not integrate it into IntentResolver.
5. Do not wire it into ExecutionPipeline.
6. Do not modify any existing runtime logic.
7. Add comprehensive unit tests.
8. Stop after Phase 1 is complete.

At the end provide:

- Files added
- Tests added
- Performance considerations
- Confirmation that runtime behaviour remains unchanged.