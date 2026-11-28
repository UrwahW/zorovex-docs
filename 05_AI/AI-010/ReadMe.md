Before starting AI-010, I want to make one thing absolutely clear.

The AI Runtime has undergone significant stabilization since the original architecture was designed. Many production issues around workflow routing, booking, interruptions, dialogue state, requirement collection, entity extraction, customer enrichment, conversation memory, and deterministic execution have already been solved.

Treat the CURRENT codebase as the source of truth.

Do not assume that earlier architecture discussions still reflect the implementation.

==========================================================
PRIMARY OBJECTIVE
==========================================================

AI-010 is NOT a Runtime rewrite.

AI-010 is a controlled architectural evolution.

The objective is to make the Runtime progressively more industry-agnostic while preserving every existing production workflow exactly as it behaves today.

Regression prevention is more important than architectural purity.

==========================================================
IMPLEMENTATION RULES
==========================================================

Read these documents completely before writing any code:

- zorovex-docs/05_AI/AI-010-CATALOG-AWARE-INTENT-CLASSIFICATION.md
- zorovex-docs/09_Cursor/AI-010/PHASE-01.md
- zorovex-docs/09_Cursor/AI-010/PHASE-02.md
- zorovex-docs/09_Cursor/AI-010/PHASE-03.md
- zorovex-docs/09_Cursor/AI-010/PHASE-04.md
- zorovex-docs/09_Cursor/AI-010/ROLLBACK-PLAN.md

==========================================================
BEFORE WRITING CODE
==========================================================

Perform a complete impact analysis.

For every proposed change answer:

- Why is this change necessary?
- Which existing Runtime behaviour could it affect?
- Which existing workflows could regress?
- Which existing tests already cover it?
- Which new tests are required?

If any uncertainty exists:

STOP.

Do not change code.

Document the concern first.

==========================================================
ABSOLUTE RULES
==========================================================

Do NOT redesign:

- AI Runtime
- Workflow Engine
- Booking Workflow
- Business Catalog
- Business Brain
- CRM
- Conversation Intelligence
- Runtime Inspector
- Business Learning
- Dialogue State
- Requirement Engine
- Planner

Do NOT remove:

- SERVICE_ALIASES
- Existing heuristics
- Existing keyword lists
- Existing regex
- Existing deterministic routing

until an equivalent implementation has been proven.

Never delete or replace working logic simply because a cleaner architecture exists.

Production behaviour always takes priority.

==========================================================
PHASE EXECUTION
==========================================================

Implement ONE phase only.

Complete it.

Test it.

Provide an engineering review.

Commit the completed phase.

Then STOP.

Do NOT continue to the next phase until I explicitly approve it.

Each phase must be independently deployable and independently reversible.

==========================================================
BACKWARDS COMPATIBILITY
==========================================================

The current Runtime is the production baseline.

Every existing customer conversation that works today must continue working after AI-010.

This includes:

- Booking
- Reschedule
- Cancellation
- Human handoff
- FAQ
- Pricing
- Business hours
- Contact collection
- Requirement collection
- Entity extraction
- Dialogue state
- Customer enrichment
- Conversation memory
- Booking interruptions
- Resume after interruption
- Runtime Inspector
- Business Learning
- CRM synchronization

Any regression is unacceptable.

==========================================================
TESTING
==========================================================

Before finishing each phase, run:

- Existing Runtime tests
- Existing Booking tests
- Existing Workflow tests
- Existing Conversation tests
- Existing Integration tests

Then add any new tests required by that phase.

No phase is complete unless all existing behaviour has been verified.

==========================================================
GIT COMMITS
==========================================================

After each completed phase, create a separate commit.

Examples:

feat(ai-010): phase 1 - catalog vocabulary foundation

feat(ai-010): phase 2 - catalog-aware intent classification

feat(ai-010): phase 3 - runtime generalization

feat(ai-010): phase 4 - validation and cleanup

Never combine multiple phases into a single commit.

==========================================================
FINAL DELIVERABLE FOR EACH PHASE
==========================================================

Provide:

1. Architecture summary
2. Files changed
3. Services added
4. Tests added
5. Existing tests executed
6. Behaviour comparison (Before vs After)
7. Risk assessment
8. Regression assessment
9. Performance impact
10. Confirmation that no production workflows changed

If at any point AI-010 conflicts with existing production behaviour, preserve the production behaviour and explain the conflict instead of forcing the architectural change.

The objective is to improve the Runtime—not to replace it.

If you discover that the current implementation is already better than the original architecture specification, preserve the implementation and document the difference rather than forcing the code to match the older documentation.

When in doubt, choose the solution that minimizes regression risk and preserves the stability of the production Runtime.