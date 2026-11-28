# AI-010 — Catalog-Aware Intent Classification

**Status:** Approved

**Priority:** High

**Type:** Architecture Refinement

**Depends On:**
- AI Runtime
- Business Catalog
- Workflow Engine
- Business Learning

---

# Objective

Implement Catalog-Aware Intent Classification without breaking any existing production behaviour.

The AI Runtime has undergone multiple production stabilization iterations.

The current implementation is considered the production baseline.

AI-010 exists to make the Runtime industry-agnostic while preserving every existing workflow.

This is a migration.

It is NOT a rewrite.

---

# Core Philosophy

The Business Catalog is the commercial source of truth.

The AI Runtime should understand businesses through their configured catalog instead of relying primarily on hardcoded business-specific vocabulary.

However:

Working production behaviour is more important than architectural purity.

If a change risks breaking existing workflows, the existing behaviour wins.

---

# Implementation Strategy

AI-010 will be implemented in four controlled phases.

Each phase must leave the platform production-ready.

No phase may introduce partial migrations.

No phase may require a later phase to restore correct behaviour.

Each phase must be independently deployable.

---

# Phase 1 — Catalog Vocabulary Foundation

## Goal

Create the infrastructure required for catalog-aware understanding.

## Scope

Create:

backend/app/services/ai_runtime/catalog_vocabulary.rb

Responsibilities:

- Read Business Catalog
- Normalize service names
- Extract business vocabulary
- Build phrase matcher
- Build token matcher
- Cache vocabulary per request
- Expose reusable API

Examples:

- service_names
- normalized_names
- phrase_matches()
- token_matches()

## Rules

Do NOT modify:

- IntentResolver
- WorkflowRouter
- WorkflowEngine
- BookingWorkflow
- SERVICE_ALIASES
- INTENT_TRIGGERS
- DialogueState
- Planner
- RequirementEngine

No runtime behaviour changes.

Regression Risk: Very Low

Deliverables:

- CatalogVocabulary
- Unit Tests
- Performance Notes

---

# Phase 2 — Catalog-Aware Intent Classification

## Goal

Allow IntentResolver to consume CatalogVocabulary.

## Scope

Introduce:

organization:

parameter into IntentResolver.

ExecutionPipeline passes organization.

Catalog contributes additional evidence only.

Existing heuristics remain unchanged.

Existing aliases remain.

Existing keyword lists remain.

Current behaviour must remain identical.

## Rules

Do NOT:

- Replace heuristics
- Remove aliases
- Remove keyword lists
- Change workflow routing
- Modify WorkflowEngine
- Modify BookingWorkflow

Regression Risk: Medium

Deliverables:

- IntentResolver integration
- Regression Tests
- Behaviour Comparison

---

# Phase 3 — Runtime Generalization

## Goal

Gradually reduce hardcoded business-specific assumptions.

## Scope

Audit remaining salon-specific runtime logic.

Move business vocabulary toward Business Catalog.

Expand support for additional industries.

Introduce confidence/evidence model where appropriate.

Existing heuristics remain as fallback.

## Rules

Never remove:

- SERVICE_ALIASES
- Existing regex
- Existing keyword lists

until complete behavioural parity has been proven.

Regression Risk: Medium-High

Deliverables:

- Runtime Audit
- Industry Compatibility Report
- Confidence Model
- Regression Report

---

# Phase 4 — Validation, Cleanup & Production Rollout

## Goal

Finalize AI-010 after production validation.

## Scope

Review:

- Dead runtime code
- Dormant mappings
- Legacy keyword paths
- Performance
- Documentation

Remove only what has been fully replaced.

## Rules

Nothing may be removed unless:

- Equivalent functionality exists
- Tests prove parity
- Behaviour is identical
- Architecture review approves removal

Regression Risk: High

Deliverables:

- Cleanup Report
- Performance Report
- Final Validation
- Production Readiness Report

---

# Absolute Rules

These rules override every implementation decision.

## DO NOT

- Redesign AI Runtime
- Redesign Workflow Engine
- Redesign Booking Workflow
- Redesign Business Catalog
- Redesign Business Brain
- Redesign CRM
- Redesign Conversation Intelligence
- Redesign Dialogue State
- Redesign Requirement Engine
- Redesign Planner
- Redesign Runtime Inspector
- Redesign Business Learning

---

# Backwards Compatibility

Current implementation is the production baseline.

Every existing workflow must continue working exactly as before.

Including:

- Booking
- Reschedule
- Cancellation
- Human Handoff
- FAQ
- Business Hours
- Pricing
- Contact Collection
- Requirement Collection
- Dialogue State
- Entity Extraction
- Customer Enrichment
- Conversation Memory
- Runtime Inspector
- Business Learning

Regression is unacceptable.

---

# Regression Protection

Before writing code:

Produce an Impact Analysis.

For every changed file identify:

- Existing behaviour
- Risk
- Existing tests
- Potential regressions

If uncertainty exists:

STOP.

Do not implement.

---

# Testing Requirements

Run all existing Runtime tests.

Run all Workflow tests.

Run Booking tests.

Run AI Runtime evaluation suite.

Run Business Learning tests.

Run Runtime Inspector tests.

Existing behaviour must remain identical.

---

# Deliverables

At completion provide:

- Architecture Summary
- Files Changed
- Services Added
- Tests Added
- Behaviour Comparison
- Regression Report
- Performance Notes
- Rollback Strategy

---

# Success Criteria

AI-010 is successful only if:

- Zero production regressions
- Zero workflow regressions
- Zero booking regressions
- Zero CRM regressions
- Zero Business Learning regressions
- Zero Runtime Inspector regressions

while simultaneously making the Runtime progressively less dependent on hardcoded business-specific vocabulary.

---

# Cursor Instructions

Before writing code:

1. Read the current codebase.
2. Treat the current implementation as the source of truth.
3. Do not assume previous architecture discussions still reflect the implementation.
4. Perform a complete impact analysis.
5. Identify all production fixes that must remain intact.
6. Implement one phase only.
7. Stop after the phase is complete.
8. Produce an engineering review before proceeding to the next phase.

No phase may begin until the previous phase has been reviewed and approved.