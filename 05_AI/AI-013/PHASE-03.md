# AI-013 — Phase 3
# SUL Assembler + DecisionTrace / Runtime Evidence

**Status:** Approved — Phase 3 complete  
**Parent:** AI-013 — Multilingual Semantic Runtime  

---

# Objective

Introduce the **Semantic Understanding Layer** as an Understanding-stage assembler that emits **`SemanticFrame`**, and route **DecisionTrace** + **Runtime Evidence** through that frame so explainability is language-independent.

Clarify pipeline boundaries:

```text
Understanding (SUL → SemanticFrame)
  → Grounding (Brain / catalog / needs / policies by ID)
  → Planning (workflows / dialogue — canonical IDs only)
  → Generation (Conversation Language)
```

SUL must **not** make business decisions.

---

# Why

Today IntentResolver, catalog evidence, and needs are re-consumed as raw language and English-biased structures. Without a single frame, DecisionTrace keys off surface matching and Grounding cannot be language-safe.

---

# Scope

Implement ONLY the following.

## 1. SUL assembler

Create:

```text
backend/app/services/ai_runtime/semantic_understanding_layer/assembler.rb
```

(or equivalent module path under `AiRuntime`)

Responsibility:

- Input: raw message, organization, channel, conversation/dialogue context, existing IntentResolver + CatalogIntentEvidence + need matches
- Output: `SemanticFrame`
- Understanding only — no workflow execution, no pricing, no LLM generation

Assembly rules (v1):

- Map current intent key → `intent_key`
- Map matched customer need → `customer_need_id` (use DB id; Phase 4 adds canonical key)
- Copy ID-resolved catalog matches into `catalog_evidence`
- Populate `workflow_evidence` with language-agnostic signals already computed (booking support, etc.) — do not invent new business outcomes
- Set `provenance` from match types (keyword, catalog, need phrase, …)
- Set `source_channel` from ingress metadata

## 2. ExecutionPipeline integration (flag-gated)

When SUL flag ON:

- Run Understanding assembly each turn after existing classification/evidence is available (prefer wrapping, not duplicating IntentResolver)
- Pass `SemanticFrame` forward in runtime context for Grounding/Planning consumers that are ready
- Still update Conversation Language (Phase 2)

When `SUL_SHADOW=true` (optional):

- Assemble and log/attach frame
- Do **not** change Planning outcomes vs flag-OFF path

## 3. DecisionTrace + Runtime Evidence

- Attach `semantic_frame` (serialized) to DecisionTrace
- Runtime Evidence assembler / providers: include or reference frame IDs so Inspector can explain **frame → grounding → plan**
- Surface language may appear in provenance for humans; **decision keys are frame fields**

Do not break AI-011 provider registration model — extend payloads, do not invent a parallel evidence bus.

## 4. Grounding by IDs (minimal)

Where KnowledgeRetriever / catalog knowledge inject already has catalog matches:

- Prefer IDs from `SemanticFrame.catalog_evidence` / need id over re-tokenizing raw message with `:latin`
- Flag-gated; English path must remain correct

## 5. Tests

- Assembler unit specs from fixture utterances → expected frame fields
- DecisionTrace includes `semantic_frame` when flag ON
- Shadow mode: Planning parity with flag OFF for a small English golden set
- Flag OFF: zero behavioural change in Planning
- Existing AI-011 / DecisionTrace specs updated, not deleted

---

# Out of scope

- Canonical need keys + multilingual alias packs (Phase 4)
- Full replacement of IntentResolver internals
- Embeddings / LLM structured extraction (may be stubbed as future provenance type only)
- Rewriting all Planning call sites in one PR — only safe Grounding consumers

---

# Acceptance Criteria

- [ ] SUL assembler emits `SemanticFrame` for flagged orgs
- [ ] Pipeline docs/comments state Understanding → Grounding → Planning → Generation
- [ ] DecisionTrace + Runtime Evidence carry frame (language-independent explainability)
- [ ] SUL does not execute bookings/pricing/policies
- [ ] Shadow mode available for safe rollout
- [ ] Flag OFF regression gates pass
- [ ] Minimal Grounding-by-ID path works for catalog/need-backed knowledge when flag ON

---

# Rollback

Disable `SEMANTIC_UNDERSTANDING_LAYER` (and `SUL_SHADOW`). Pipeline ignores assembler. See `ROLLBACK-PLAN.md`.
