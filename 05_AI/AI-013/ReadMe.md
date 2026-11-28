Before starting AI-013, treat these rules as absolute.

==========================================================
PRIMARY OBJECTIVE
==========================================================

AI-013 is NOT a Runtime rewrite.
AI-013 is NOT a separate Urdu (or channel) pipeline.

AI-013 implements the frozen **Semantic Understanding Layer (SUL)** architecture:

- Canonical contract: **`SemanticFrame`**
- Pipeline: **Understanding → Grounding → Planning → Generation**
- SUL ends at semantic evidence — not business decisions
- Deterministic decisions use canonical IDs — never raw customer language
- Conversation Language is expression-only (Conversation State)
- DecisionTrace / Runtime Evidence route through `SemanticFrame`
- SUL is the semantic gateway into the Business Brain
- Channel-agnostic: WhatsApp, Instagram, Facebook, voice, web, future

Regression prevention is more important than architectural purity on the English baseline.

==========================================================
READ FIRST (COMPLETELY)
==========================================================

1. `AI-CRM-Dashboard/docs/engineering-reviews/SEMANTIC-UNDERSTANDING-LAYER.md`
2. `zorovex-docs/05_AI/AI-013/AI-013-MULTILINGUAL-SEMANTIC-RUNTIME.md`
3. `zorovex-docs/05_AI/AI-013/PHASE-01.md` (then only the phase you are implementing)
4. `zorovex-docs/05_AI/AI-013/ROLLBACK-PLAN.md`
5. Relevant: AI-010, AI-011, Conversation State contract, Customer Needs design

==========================================================
BEFORE WRITING CODE
==========================================================

Impact analysis required for every change:

- Why is this change necessary?
- Which existing Runtime behaviour could it affect?
- Which workflows could regress?
- Which tests already cover it?
- Which new tests are required?

If uncertain: STOP. Document the concern. Do not change code.

==========================================================
ABSOLUTE RULES
==========================================================

Do NOT:

- Build a language-specific or channel-specific IntentResolver / WorkflowEngine / SUL
- Branch producers, Business Rules, or Planning on language or channel
- Let SUL book, price, apply policies, or generate customer copy
- Key DecisionTrace decisions off raw customer language
- Translate entire transcripts to English as the primary architecture
- Treat phrase-pack coverage as the long-term success metric
- Redesign WorkflowEngine, BookingWorkflow, commercial entitlements, or Business Brain storage
- Break flag-OFF English production behaviour

Do:

- Feature-flag SUL (`SEMANTIC_UNDERSTANDING_LAYER`, default false)
- Keep each phase independently deployable
- Prefer additive wrappers over invasive rewrites
- Assert SemanticFrame parity across EN / Urdu / Roman Urdu / mixed — not LLM wording
- Update docs when behaviour changes

==========================================================
FEATURE FLAG
==========================================================

```text
SEMANTIC_UNDERSTANDING_LAYER=false
SEMANTIC_UNDERSTANDING_LAYER_ORG_IDS=
```

Optional shadow (Phase 3+):

```text
SUL_SHADOW=false   # assemble + log frame without changing Planning
```

==========================================================
PHASE ORDER
==========================================================

1. PHASE-01 — SemanticFrame + Understanding safety — **Complete**  
2. PHASE-02 — Conversation Language — **Complete**  
3. PHASE-03 — SUL assembler + explainability — **Complete**  
4. PHASE-04 — Canonical Needs, aliases, parity gate — **Complete**  

AI-013 initiative is complete behind `SEMANTIC_UNDERSTANDING_LAYER` (default OFF).
Follow-ups: alias ownership → SUL; embeddings; expanded parity matrix.

==========================================================
DONE MEANS
==========================================================

Every item in that phase’s Acceptance Criteria is verified.
Existing AI runtime / workflow regression gates still pass with flag OFF.
Rollback steps for that phase are documented and feasible.
