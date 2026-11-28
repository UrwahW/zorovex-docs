# Architecture Clarification Review

**Status:** Pre-Implementation Architecture Review

**Purpose:**
Before implementing fixes based on recent QA reports, security reviews, and engineering reviews, we must verify the current architecture.

The objective of this review is **not** to redesign the platform.

The objective is to eliminate assumptions.

If the existing architecture already satisfies a requirement, we should extend it rather than introducing parallel systems.

No implementation should begin until these questions are answered.

---

# 1. Conversation Lifecycle

## Objective

Understand the canonical lifecycle of a conversation.

### Questions

- What is the complete lifecycle of a conversation/thread?
- What are all possible conversation states?
- Which service owns each state transition?
- Which domain events are emitted?
- Which existing subscribers consume those events?

Examples:

- Open
- Waiting for Customer
- Waiting for Business
- Active
- Resolved
- Closed
- Archived
- Inactive
- Abandoned
- Expired

For each state provide:

- State owner
- Transition source
- Transition destination
- Event emitted
- Existing subscribers

---

# 2. Business Learning Event Trigger

## Objective

Verify AI-009's event integration.

### Questions

Business Learning currently subscribes to:

ConversationClosed

Please explain:

- Why was ConversationClosed selected?
- Does ConversationClosed represent every completed conversation?
- Are there conversations that complete without emitting this event?
- Would ConversationArchived, ConversationResolved, or ConversationInactive ever be more appropriate?

If ConversationClosed is already the canonical terminal event, explain why no further changes are required.

---

# 3. Business Catalog Integration

## Objective

Understand how AI Runtime currently discovers business services.

### Questions

Please trace the complete execution flow.

Show:

Business Catalog

↓

AI Runtime

↓

Intent Resolution

↓

Workflow

↓

Booking

Explain:

- Where service names originate
- Whether Runtime queries Business Catalog
- Whether SERVICE_ALIASES are still required
- Which code paths still bypass Business Catalog
- Why aliases still exist

No fixes.

Current architecture only.

---

# 4. Business Type Usage

## Objective

Understand how business_type influences platform behaviour.

### Questions

List every place where business_type is currently used.

For each usage classify it as:

- Presentation
- Prompt Generation
- Runtime Routing
- Workflow Selection
- Catalog Defaults
- AI Context
- Reporting
- Other

Explain whether business_type is:

- Active architecture
- Optional metadata
- Legacy implementation
- Future placeholder

---

# 5. Workflow Routing

## Objective

Understand the exact workflow selection pipeline.

### Questions

Please document the execution flow.

Intent

↓

Goal

↓

Workflow Selection

↓

Execution

Explain:

- WorkflowRouter
- IntentResolver
- WorkflowEngine
- GOAL_WORKFLOW_MAP

The QA report suggests GOAL_WORKFLOW_MAP exists but is not actually used.

Confirm whether this is true.

If multiple routing paths exist, document each one.

---

# 6. Informational Interrupt Architecture

## Objective

Verify how interruptions currently work.

### Questions

Explain how interruption-safe information is handled today.

Examples:

- Business Hours
- Policies
- FAQs
- Parking
- Business Information
- Preparation Instructions

Describe:

- Existing architecture
- Current implementation
- Presentation layer
- Resume behaviour

Can pricing become another informational interrupt without introducing pricing-specific logic?

---

# 7. Service APIs

## Objective

Clarify ownership of service endpoints.

### Questions

Explain why the platform currently exposes multiple service APIs.

For each endpoint:

- Owner
- Purpose
- Consumers
- Source of Truth
- Planned Future

Examples:

- Business Setup Services
- Business Catalog Services
- Operations Services

Is this:

- Intentional architecture
- Migration layer
- Legacy compatibility
- Temporary implementation

No consolidation yet.

---

# 8. Booking Workflow Architecture

## Objective

Review long-term maintainability.

### Questions

Provide metrics for BookingWorkflow.

Include:

- Total Lines of Code
- Public Methods
- Private Methods
- Responsibilities
- Complexity (if available)

Identify responsibilities that could eventually become standalone services.

This is an architectural review only.

Do not refactor.

---

# 9. AI Runtime Vocabulary

## Objective

Verify whether Runtime itself is salon-specific.

### Questions

Identify every remaining business-specific term inside AI Runtime.

Examples:

- Haircut
- Stylist
- Barber
- Facial
- Manicure
- Salon

Classify every occurrence as:

- Runtime Logic
- Prompt Generation
- Seed Data
- Tests
- Demo Data
- Documentation
- UI Copy

Determine whether the Runtime itself is industry-specific or whether surrounding assets create that impression.

---

# 10. Business Learning Tenant Isolation

## Objective

Verify multi-tenant safety.

### Questions

Trace the complete execution path.

Conversation Event

↓

Subscriber

↓

Background Job

↓

Learning Pipeline

↓

Storage

↓

API

↓

Frontend

Show:

- organization_id propagation
- validation points
- authorization
- isolation guarantees

Confirm it is impossible for Business Learning to analyze conversations belonging to another organization.

---

# 11. AI Runtime Industry Generalization

## Objective

Verify whether the current architecture supports a fully multi-industry AI Runtime.

### Questions

Please identify every remaining place where business-specific assumptions exist.

Examples:

- Service matching
- Staff vocabulary
- Intent keywords
- Workflow prompts
- Clarification questions
- Booking language
- Presentation layer

For each assumption explain:

- Why it exists
- Whether it should come from Business Catalog
- Whether it should come from Business Type
- Whether it is temporary
- Whether it is architectural debt

Do not propose fixes yet.

Document the current architecture only.

---

# 12. Architecture Summary

Finally provide a summary containing:

## Already Correct

List architectural areas that should remain unchanged.

---

## Needs Refactoring

List implementation details that should eventually be improved.

---

## Needs Immediate Attention

List production blockers.

---

## Future Architecture

Identify architectural initiatives that deserve their own implementation tasks instead of incremental fixes.

Examples:

- AI-010 — Industry-Agnostic Runtime
- SEC-002 — Gateway Security
- QA-001 — Production Stabilization

---

# Important Instructions

This review is **documentation only**.

Do **not** modify any code.

Do **not** refactor.

Do **not** redesign the platform.

Do **not** implement fixes.

The goal is to understand the existing architecture before making implementation decisions.

Architectural continuity is more important than introducing new solutions.