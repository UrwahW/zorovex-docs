# AI-013 — Multilingual Semantic Runtime

**Status:** Complete (Phases 1–4)  
**Priority:** High  
**Type:** Core Architecture Implementation  
**Canonical architecture:** `AI-CRM-Dashboard/docs/engineering-reviews/SEMANTIC-UNDERSTANDING-LAYER.md`  
**App review:** `AI-CRM-Dashboard/docs/engineering-reviews/AI-013-MULTILINGUAL-SEMANTIC-RUNTIME.md`  
**Depends On:**
- AI Runtime (AI-008 / AI-008B)
- AI-010 Catalog-Aware Intent Classification
- AI-011 Runtime Evidence Framework
- Conversation State (v2)
- Customer Needs catalog
- Business Brain

---

# Objective

Make the AI Runtime **language-neutral and channel-agnostic** by introducing the **Semantic Understanding Layer (SUL)** and freezing **`SemanticFrame`** as the canonical Runtime contract.

The LLM generates natural language.  
Deterministic business decisions are made from **canonical semantic identifiers**, never directly from customer language.

This is a controlled migration.  
It is **NOT** a Runtime rewrite and **NOT** a separate Urdu pipeline.

---

# Core philosophy

```text
Understanding → Grounding → Planning → Generation
```

| Stage | Owner | Language? |
|-------|-------|-----------|
| Understanding | SUL → `SemanticFrame` | Input may be any language; output is IDs |
| Grounding | Business Brain, catalog, needs, policies | Language-agnostic (by ID) |
| Planning | DialoguePlanner, workflows, rules | Language-agnostic |
| Generation | PromptCompiler + Conversation Language | Expression only |

**SUL ends at semantic evidence.** It does not book, price, apply policies, or write customer copy.

---

# Core invariants (frozen)

1. Deterministic business decisions are made from canonical semantic identifiers, never directly from customer language.
2. Language affects expression only (Conversation Language in Conversation State).
3. One Runtime, channel-agnostic (WhatsApp, Instagram, Facebook, voice, web, future).
4. SUL produces semantic evidence, not business decisions.
5. Explainability is language-independent — DecisionTrace and Runtime Evidence route through `SemanticFrame`.

---

# Implementation strategy

AI-013 is implemented in **four controlled phases**.

Each phase must leave the platform production-ready.  
Each phase must be independently deployable.  
Feature flag default **OFF** preserves current English production behaviour.

| Phase | Title | Risk |
|-------|-------|------|
| 1 | `SemanticFrame` foundation + Understanding safety | Low |
| 2 | Conversation Language in Conversation State | Low–Medium |
| 3 | SUL assembler + DecisionTrace / Runtime Evidence | Medium |
| 4 | Canonical Needs, bootstrap aliases, parity gate | Medium |

---

# Feature flag

```text
SEMANTIC_UNDERSTANDING_LAYER=false          # default
SEMANTIC_UNDERSTANDING_LAYER_ORG_IDS=       # optional allowlist
```

When flag OFF: English baseline unchanged (AI-010 / Customer Needs behaviour preserved).  
When flag ON: SUL path active for allowlisted orgs (or all orgs if allowlist empty).

---

# Phase summaries

## Phase 1 — SemanticFrame foundation + Understanding safety

- Freeze `SemanticFrame` as a Ruby value object / contract module.
- Ensure Understanding never decides from latin-empty Urdu script (unicode/catalog path for matching when Arabic script present).
- No Planning/Generation behaviour change when flag OFF.
- Unit tests for frame shape + normalization safety.

## Phase 2 — Conversation Language

- Detect `en` | `ur` | `roman_ur` | `mixed` per turn.
- Persist as first-class Conversation State field.
- Wire `PromptCompiler` / `LanguageSupport` to Conversation Language only (single non-conflicting instruction).
- Producers and Planning must not read Conversation Language.

## Phase 3 — SUL assembler + explainability

- SUL assembles `SemanticFrame` from existing IntentResolver + catalog + need evidence (Understanding only).
- Attach frame to DecisionTrace and Runtime Evidence.
- Optional shadow dual-run: log frame without changing Planning when `SUL_SHADOW=true`.
- Begin Grounding by frame IDs where safe (knowledge keys / catalog matches).

## Phase 4 — Canonical Needs, aliases, parity gate

- Add canonical need key to Customer Needs (business truth).
- Bootstrap multilingual aliases (EN / Urdu / Roman Urdu) for demo industries — **bootstrap only**.
- Permanent `multilingual_semantic_parity_regression_gate_spec.rb`.
- Docs + rollback verification.

---

# Out of scope (AI-013)

- Separate Urdu / channel pipelines
- Full multilingual embedding infrastructure (design-ready; implement later)
- LLM free-text business decisions
- Rewriting WorkflowEngine state machines
- Commercial / Product Access changes
- Moving all aliases to SUL ownership (begin migration; full move may continue post-AI-013)
- Perfect LLM wording assertions

---

# Acceptance (initiative-level)

- [ ] `SemanticFrame` is the documented and coded Runtime contract
- [ ] Flag OFF: existing AI runtime + workflow regression gates pass
- [ ] Flag ON: same semantic outcomes for EN / Urdu / Roman Urdu / mixed on parity fixtures
- [ ] Conversation Language persisted and used only in Generation
- [ ] DecisionTrace includes frame IDs (not surface language as decision keys)
- [ ] No producer / Business Rules language forks introduced
- [ ] Rollback plan verified

---

# Read first

1. App: `docs/engineering-reviews/SEMANTIC-UNDERSTANDING-LAYER.md`
2. This folder: `ReadMe.md`, `PHASE-01.md` … `PHASE-04.md`, `ROLLBACK-PLAN.md`
3. `AI-011-RUNTIME-EVIDENCE-FRAMEWORK.md` (evidence attachment model)
4. `CUSTOMER-NEED-CATALOG-DESIGN.md` (needs; evolve toward canonical keys)
5. BOOK-COMMS multilingual invariant
