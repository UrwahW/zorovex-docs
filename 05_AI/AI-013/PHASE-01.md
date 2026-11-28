# AI-013 — Phase 1
# SemanticFrame Foundation + Understanding Safety

**Status:** Approved — Phase 1 complete  
**Parent:** AI-013 — Multilingual Semantic Runtime  
**Priority:** High  
**Risk:** Low  
**Type:** Foundation  

---

# Objective

Freeze **`SemanticFrame`** as the canonical Runtime contract and stop Understanding from deciding on **latin-empty Urdu script**.

This phase builds contract + safety infrastructure.  
It must **not** change Planning, workflows, or Generation behaviour when `SEMANTIC_UNDERSTANDING_LAYER=false`.

---

# Why

Audit finding: `:latin` normalization strips Urdu script, so intent/need/catalog/knowledge paths see blank text. Without a frozen `SemanticFrame`, later phases have no stable contract. Phase 1 establishes both.

---

# Scope

Implement ONLY the following.

## 1. SemanticFrame contract

Create:

```text
backend/app/services/ai_runtime/semantic_frame.rb
```

Frozen fields (canonical contract — not illustrative):

```text
SemanticFrame
  intent_key
  customer_need_id          # canonical need id/key or nil
  entities[]                # grounded refs { type, id, name?, source }
  catalog_evidence          # ID-resolved matches / rankings (hash)
  workflow_evidence         # language-agnostic workflow signals (hash)
  confidence
  provenance                # how meaning was derived (alias | keyword | catalog | …)
  source_channel            # transport metadata only — not a decision fork
```

Requirements:

- Immutable / value-object style (Struct or equivalent)
- `#to_h` / `#as_json` suitable for DecisionTrace
- Factory for empty / unsupported frame
- Document field meanings in code comments referencing SUL core doc

Do **not** yet wire SemanticFrame into ExecutionPipeline Planning (that is Phase 3).

## 2. Feature flag module

Create:

```text
backend/app/services/ai_runtime/semantic_understanding_layer.rb
```

Mirror AI-010 / Conversation State flag pattern:

- `SEMANTIC_UNDERSTANDING_LAYER` (default false)
- `SEMANTIC_UNDERSTANDING_LAYER_ORG_IDS` allowlist

## 3. Understanding safety (flag-gated)

When SUL flag **ON** for the organization:

- Intent / catalog / need matching paths that currently use only `:latin` must also (or preferentially) use `:unicode` / `:catalog` when the raw message contains Arabic-script letters (`\p{Arabic}`)
- Never treat a latin-empty normalization of an Arabic-script message as “no content” for Understanding

When flag **OFF**:

- Preserve exact current normalization call sites and English behaviour

Allowed minimal shared fix (only if tests prove zero English delta): prefer documenting it and keeping it flag-gated unless the team explicitly accepts a global safety fix.

## 4. Tests

- `semantic_frame_spec.rb` — shape, empty frame, serialization
- `semantic_understanding_layer_spec.rb` — flag / allowlist
- Normalization safety specs: Urdu script message is not Understanding-blank when flag ON
- Existing `unified_text_matching_regression_gate_spec` + AI runtime specs still pass with flag OFF

---

# Out of scope

- Conversation Language persistence
- SUL assembler in ExecutionPipeline
- DecisionTrace attachment
- Canonical need keys / alias packs
- Multilingual parity gate
- PromptCompiler language instruction rewrite
- Embeddings / LLM extraction

---

# Acceptance Criteria

- [ ] `SemanticFrame` exists with frozen fields documented as the Runtime contract
- [ ] Feature flag module exists; default OFF
- [ ] Flag OFF: no intentional behaviour change; AI runtime regression gates pass
- [ ] Flag ON: Arabic-script utterances are not treated as empty for Understanding matching paths touched in this phase
- [ ] No workflow / booking / Planning code changes beyond optional organization plumbing already present
- [ ] Phase docs / code comments point to `SEMANTIC-UNDERSTANDING-LAYER.md`

---

# Rollback

Disable flag. Remove or leave dark the new modules. See `ROLLBACK-PLAN.md`.
