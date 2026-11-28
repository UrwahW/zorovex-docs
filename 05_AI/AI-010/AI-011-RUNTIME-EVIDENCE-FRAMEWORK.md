# AI-011 — Runtime Evidence Framework

**Status:** Approved

**Priority:** Critical

**Depends On:**

- AI Runtime
- AI-010 Catalog-Aware Intent Classification
- Runtime Inspector
- Decision Trace

**Architecture:** Core Runtime Infrastructure

**Purpose:** Establish the Runtime Evidence architecture that all future Runtime capabilities will extend.

---

# Executive Summary

The AI Runtime has evolved into a deterministic orchestration engine.

As new Runtime capabilities are introduced (Catalog Awareness, Conversation Intelligence, Customer Context, Pricing Decisions, Availability Decisions, Policy Decisions, etc.), the Runtime must avoid accumulating direct integrations with every bounded context.

AI-011 introduces the **Runtime Evidence Framework**.

This framework standardizes how deterministic evidence is collected, assembled, traced, and consumed during every Runtime execution.

It introduces **zero behavioural changes**.

It is purely architectural infrastructure.

---

# Vision

The Runtime should never directly depend on dozens of independent services.

Instead, every Runtime capability contributes deterministic Runtime Evidence.

The Runtime consumes one object.

Future capabilities plug into the framework rather than modifying the Runtime.

---

# Problem Statement

Current Runtime integrations continue growing.

Examples include:

- Catalog Awareness
- Workflow Session
- Dialogue State
- Conversation Memory
- Customer Context
- Pricing
- Policies
- Availability
- Future AI capabilities

Without a common contract the Runtime gradually becomes tightly coupled to every bounded context.

Long-term maintainability decreases.

---

# Architectural Principles

The Runtime must remain:

- Deterministic
- Stateless
- Explainable
- Extensible
- Industry Agnostic

The Runtime should orchestrate.

It should never become the owner of business logic.

---

# Architecture

```
Customer Message

↓

ExecutionPipeline

↓

RuntimeEvidenceAssembler

↓

RuntimeEvidenceBundle

↓

IntentResolver

↓

TopicGuard

↓

Planner

↓

Workflow Engine

↓

LLM
```

The Runtime consumes Runtime Evidence.

Not individual providers.

---

# Runtime Evidence

Runtime Evidence represents deterministic information available during one Runtime execution.

Runtime Evidence is:

- computed
- immutable
- synchronous
- traceable
- disposable after execution

It is never persisted.

---

# Runtime Evidence Categories

## Signal Evidence

Describes observations.

Examples:

- Catalog Evidence
- Conversation Evidence
- Workflow Evidence
- Customer Evidence
- Memory Evidence

Signal Evidence never performs business decisions.

---

## Decision Evidence

Describes deterministic business decisions.

Examples:

- Pricing Decision
- Promotion Decision
- Availability Decision
- Policy Decision
- Eligibility Decision
- Deposit Decision
- Scheduling Decision

Decision Evidence is produced by deterministic domain services.

Never by the Runtime.

---

# RuntimeEvidenceBundle

AI-011 introduces a single immutable RuntimeEvidenceBundle.

Example structure:

```text
RuntimeEvidenceBundle

Signal Evidence
    Catalog
    Conversation
    Workflow
    Customer

Decision Evidence
    Pricing
    Availability
    Policy
    Eligibility
```

Consumers interact only with the bundle.

---

# RuntimeEvidenceAssembler

AI-011 introduces the RuntimeEvidenceAssembler.

Responsibilities:

- Execute registered providers.
- Assemble RuntimeEvidenceBundle.
- Validate provider output.
- Populate Decision Trace.
- Return immutable Runtime Evidence.

The assembler contains no business logic.

---

# RuntimeEvidenceProvider Contract

Every Runtime Evidence Provider must implement the same deterministic interface.

Required responsibilities:

- Unique identifier
- Applicability check
- Deterministic evidence collection
- Decision Trace generation
- Version metadata

Providers must:

- be stateless
- be deterministic
- never mutate Runtime state
- never execute workflows
- never own persistent data

---

# Existing Providers

Current Runtime capabilities remain unchanged.

Examples:

AI-010 Catalog Awareness

↓

CatalogEvidenceProvider

No migration occurs during AI-011.

Existing implementations remain untouched.

---

# Future Providers

Examples:

ConversationEvidenceProvider

PricingDecisionProvider

AvailabilityDecisionProvider

PolicyDecisionProvider

CustomerEvidenceProvider

RelationshipEvidenceProvider

PreferenceEvidenceProvider

ComplianceEvidenceProvider

These are future AI tasks.

AI-011 introduces only the framework.

---

# Runtime Inspector

Runtime Inspector should display Runtime Evidence.

Example:

```
Runtime Evidence

Signal Evidence

Catalog

Conversation

Workflow

Customer

Decision Evidence

Pricing

Availability

Policy

Eligibility

↓

Decision Trace
```

Inspector becomes the primary debugging interface.

---

# Decision Trace

Decision Trace should expose Runtime Evidence.

Every provider contributes its own deterministic trace.

This improves:

- Debugging
- Explainability
- Production Support
- QA
- Business Learning

---

# Business Learning

Business Learning should consume Runtime Evidence.

It should never reconstruct deterministic decisions from conversations.

The Runtime already knows why decisions were made.

Business Learning should observe those decisions.

---

# AI-010 Relationship

AI-010 remains unchanged.

Catalog Awareness continues operating exactly as implemented.

Future migration:

CatalogEvidenceProvider

↓

Runtime Evidence Framework

No behavioural changes.

---

# AI-012 Relationship

AI-012 will introduce:

ConversationEvidenceProvider

This provider plugs into RuntimeEvidenceAssembler.

No Runtime redesign required.

---

# Out of Scope

AI-011 does NOT:

- Change Runtime behaviour.
- Change IntentResolver.
- Change TopicGuard.
- Change Workflow Engine.
- Change Booking Workflow.
- Change Dialogue State.
- Change Conversation Memory.
- Change Business Learning.
- Change CRM.
- Change Business Catalog.
- Introduce Conversation Intelligence.
- Introduce Pricing Decisions.

Infrastructure only.

---

# Migration Strategy

Phase 1

Introduce:

- RuntimeEvidenceBundle
- RuntimeEvidenceAssembler
- RuntimeEvidenceProvider Contract

No providers.

No behaviour changes.

---

Phase 2

Wire Runtime Evidence into Decision Trace.

Still no behaviour changes.

---

Phase 3

Allow providers to register.

Existing Runtime continues using legacy paths.

Providers are unused.

---

Phase 4

Future AI tasks migrate one provider at a time.

Examples:

AI-010

↓

CatalogEvidenceProvider

AI-012

↓

ConversationEvidenceProvider

Each migration must preserve complete backwards compatibility.

---

# Success Criteria

AI-011 is complete when:

✓ RuntimeEvidenceBundle exists.

✓ RuntimeEvidenceAssembler exists.

✓ RuntimeEvidenceProvider contract exists.

✓ Decision Trace exposes Runtime Evidence.

✓ Runtime Inspector can display Runtime Evidence.

✓ No Runtime behaviour changes.

✓ Existing tests continue passing.

✓ AI-010 continues functioning without modification.

✓ No provider migration has occurred.

---

# Cursor Instructions

Treat AI-011 as infrastructure only.

Do not migrate existing Runtime services.

Do not introduce Conversation Intelligence.

Do not introduce Pricing Decisions.

Do not redesign the Runtime.

Do not modify Runtime behaviour.

Implement only the framework.

Every change must be independently testable and completely backwards compatible.

The Runtime Evidence Framework becomes the extension model for every future Runtime capability.

No existing production flow may change.