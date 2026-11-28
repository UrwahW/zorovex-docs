# AI-013 — Rollback Plan

**Parent:** AI-013 — Multilingual Semantic Runtime  

---

# Principle

Every phase must be reversible by **feature flag** without data loss and without requiring a hotfix rewrite of workflows.

English production baseline (flag OFF) is the recovery target.

---

# Global kill switch

```bash
# Immediate
SEMANTIC_UNDERSTANDING_LAYER=false
SUL_SHADOW=false

# Optional: empty allowlist while diagnosing
SEMANTIC_UNDERSTANDING_LAYER_ORG_IDS=
```

Related flags that may be required for parity scenarios but are independent:

```text
CATALOG_AWARE_INTENT_CLASSIFICATION   # AI-010 — do not disable unless necessary
CATALOG_CUSTOMER_NEED_MATCHING        # Customer Needs — independent
CONVERSATION_STATE_V2                 # Conversation State — independent
```

Prefer disabling **only** `SEMANTIC_UNDERSTANDING_LAYER` first.

---

# Phase-specific rollback

## Phase 1 — SemanticFrame + Understanding safety

| Action | Notes |
|--------|-------|
| Set flag OFF | Understanding safety paths inactive |
| Code | `SemanticFrame` / flag module can remain dark |
| Data | None |

**Verify:** AI runtime + unified text matching gates green.

## Phase 2 — Conversation Language

| Action | Notes |
|--------|-------|
| Set flag OFF | Detector unused; PromptCompiler prior path |
| State | `conversation_language` field may remain in dialogue_state JSON — ignored |
| Code | Revert PromptCompiler instruction only if flag-OFF path was altered |

**Verify:** `language_support_spec`, prompt compiler specs, conversation state specs.

## Phase 3 — SUL assembler + evidence

| Action | Notes |
|--------|-------|
| Set flag OFF + `SUL_SHADOW=false` | Assembler not consulted for Planning |
| DecisionTrace | Older traces may contain `semantic_frame` — read-only historical |
| Evidence | Providers must tolerate missing frame |

**Verify:** Planning parity on English golden set; AI-011 specs; DecisionTrace specs.

## Phase 4 — Canonical needs + aliases + parity gate

| Action | Notes |
|--------|-------|
| Set flag OFF | Parity gate skips or runs flag-OFF expectations only |
| Data | `canonical_key` + alias rows are additive — **do not delete** in emergency rollback |
| Seeders | Safe to leave |

**Verify:** Legacy customer need matching (English phrases) still works with needs flag as before.

---

# Org-scoped rollback

If only some tenants misbehave:

```text
SEMANTIC_UNDERSTANDING_LAYER=true
SEMANTIC_UNDERSTANDING_LAYER_ORG_IDS=<good-org-ids-only>
```

Remove the affected org from the allowlist.

---

# What never to do in rollback

- Do not drop `customer_needs` or phrase tables
- Do not disable AI-010 globally to “fix” SUL unless evidence proves coupling
- Do not introduce language-specific emergency forks (`if urdu?`)
- Do not force-push destructive migrations that remove canonical keys without a forward fix

---

# Post-rollback checklist

- [ ] Flag OFF confirmed in the failing environment
- [ ] AI runtime regression gate green
- [ ] Workflow / booking smoke path green
- [ ] Incident note: phase, org ids, symptom, frame samples if any
- [ ] File follow-up before re-enabling allowlist
