# AI-010 — Rollback & Deployment Strategy

**Status:** Approved

**Parent Initiative:** AI-010 — Catalog-Aware Intent Classification

**Purpose:**
Ensure AI-010 can be deployed safely without jeopardizing the production AI Runtime.

The AI Runtime is a production-critical system.

Every phase of AI-010 must be independently deployable, independently testable, and independently reversible.

---

# Core Principle

No deployment should require faith.

Every deployment must have a rollback path.

If any production behaviour changes unexpectedly, rollback must be immediate.

---

# Deployment Strategy

AI-010 will be deployed in controlled phases.

```
Phase 1

↓

Review

↓

Phase 2

↓

Regression Validation

↓

Phase 3

↓

Production Validation

↓

Phase 4

↓

Final Approval
```

No phase may begin until the previous phase has been approved.

---

# Feature Flag

Catalog-aware intent classification must be protected by a feature flag.

Example:

```
catalog_aware_intent_classification
```

Default:

```
false
```

The existing Runtime remains the default behaviour.

Enabling the flag should activate the new classification path.

Disabling the flag must immediately restore the previous behaviour.

No deployment should require code rollback to restore Runtime behaviour.

---

# Runtime Comparison Mode

During rollout, execute both classifiers when the feature flag is enabled for testing environments.

```
Message

↓

Legacy Classifier

↓

Intent A

Message

↓

Catalog Classifier

↓

Intent B

↓

Comparison
```

Only the legacy classifier should determine workflow execution until behavioural parity has been demonstrated.

The catalog-aware classifier should operate in observation mode.

---

# Behaviour Comparison

Record:

- Legacy intent
- Catalog-aware intent
- Differences
- Supporting evidence

Examples:

```
Message

↓

Book haircut tomorrow

Legacy:

Booking

Catalog:

Booking

Result:

Match
```

```
Message

↓

Tell me about the deluxe room

Legacy:

Unsupported

Catalog:

Services

Result:

Difference
```

Differences should be reviewed before enabling production execution.

---

# Rollback Triggers

Immediately disable the feature flag if any of the following occur:

- Incorrect workflow selection
- Booking regression
- Cancellation regression
- Reschedule regression
- Human handoff regression
- Dialogue state regression
- Requirement collection regression
- Contact collection regression
- Customer enrichment regression
- Conversation Memory regression
- Runtime Inspector regression
- Business Learning regression

Rollback should occur before attempting fixes.

---

# Rollback Procedure

If regressions are detected:

1.

Disable:

```
catalog_aware_intent_classification
```

2.

Verify:

Legacy Runtime resumes.

3.

Run regression suite.

4.

Review logs.

5.

Identify root cause.

6.

Fix in a new PR.

Never hotfix production Runtime without understanding the regression.

---

# Regression Gates

Every deployment must pass:

✓ Runtime tests

✓ Workflow tests

✓ Booking tests

✓ Conversation tests

✓ Integration tests

✓ Business Learning tests

✓ Runtime Inspector tests

✓ Multi-industry tests

No phase proceeds if any regression fails.

---

# Production Monitoring

Monitor:

- Intent distribution
- Workflow selection
- Booking success
- Booking abandonment
- Human handoff rate
- Unsupported intent rate
- Runtime latency
- Catalog lookup latency

Unexpected changes should trigger investigation.

---

# Safe Deployment Order

Environment order:

Development

↓

QA

↓

Internal Testing

↓

Production Canary

↓

Full Production

Never deploy directly to all production organizations.

---

# Canary Rollout

Initially enable the feature for:

- Internal organizations
- Test organizations
- Sandbox tenants

Only after validation:

Enable for production tenants incrementally.

---

# Success Metrics

AI-010 is considered successful when:

- Runtime behaviour matches legacy implementation.
- Multi-industry understanding improves.
- No workflow regressions occur.
- Booking accuracy remains unchanged.
- Runtime latency remains acceptable.
- Production monitoring shows stable behaviour.

---

# Failure Criteria

Immediately rollback if:

- Booking accuracy decreases.
- Workflow routing changes unexpectedly.
- Existing conversations regress.
- Customer support incidents increase.
- Runtime errors increase.
- Regression suite fails.

---

# Final Approval

Before removing the feature flag, provide:

- Behaviour comparison report.
- Regression report.
- Production monitoring summary.
- Performance report.
- Rollback verification.
- Architecture review.

Only after approval may the catalog-aware implementation become the default Runtime path.

---

# Cursor Instructions

Treat the existing AI Runtime as the production baseline.

Do not replace it.

Introduce AI-010 incrementally behind a feature flag.

Every phase must be independently reversible.

When uncertain:

Prefer stability over architectural optimization.

The objective is to evolve the Runtime safely, not rewrite it.