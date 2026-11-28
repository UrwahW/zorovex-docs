# AI-013 — Phase 4
# Canonical Needs, Bootstrap Aliases, Multilingual Parity Gate

**Status:** Complete  
**Parent:** AI-013 — Multilingual Semantic Runtime  
**Priority:** High  
**Risk:** Medium  
**Type:** Catalog + regression permanence  

**Depends on:** Phases 1–3 complete  

---

# Objective

1. Evolve Customer Needs so **canonical need identity** is business truth and offering links hang off it.  
2. Ship **bootstrap** multilingual aliases (EN / Urdu / Roman Urdu) — not the end state.  
3. Lock the multilingual invariant with a permanent **SemanticFrame parity** regression gate.

Alias ownership may still bootstrap on Needs; document migration toward **SUL ownership** over time. Customer Needs remain focused on **canonical concepts + offering relationships**.

---

# Why

Without canonical keys, frames cannot stably say `need=lose_weight`. Without bootstrap aliases, Urdu/Roman Urdu still fail phrase equality. Without a parity gate, English-first regressions will return.

---

# Scope

Implement ONLY the following.

## 1. Canonical Customer Need key

- Add stable `canonical_key` (or equivalent) on `customer_needs` — unique per organization when present
- Backfill demos (Activo / salon / etc.) with keys such as `lose_weight`, `build_muscle`, …
- `SemanticFrame.customer_need_id` should expose canonical key **and/or** UUID consistently (document which field is which; prefer frame carries both `customer_need_id` + `customer_need_key` if needed for clarity — update Phase 1 contract only if additive)

Customer Needs product model:

| Owns | Does not own long-term |
|------|-------------------------|
| Canonical key, name, description, offerings | Ever-growing multilingual phrase lists as primary architecture |

## 2. Bootstrap multilingual aliases

For demo industry packs (minimum: gym lose-weight / build-muscle; salon haircut / acne / hair-fall as available):

| Language | Example aliases for `lose_weight` |
|----------|-----------------------------------|
| English | lose weight, fat loss, weight loss |
| Urdu script | وزن کم, وزن کم کرنا, … |
| Roman Urdu | wazan kam, weight kam, … |

- Seed via existing demo seeders / phrase rows for bootstrap
- Fix Arabic-script token boundary matching where distinctive-token path breaks Nastaliq (`\b` issue)
- Document: aliases are bootstrap; SUL owns expression matching over time

## 3. Permanent parity gate

Create:

```text
backend/spec/services/ai_runtime/multilingual_semantic_parity_regression_gate_spec.rb
```

Fixtures (YAML/JSON):

- `scenario_id`, `industry`, variants `en` / `ur` / `roman_ur` / `mixed`
- `expected_semantic` = SemanticFrame fields
- `expected_grounding` = offering IDs / knowledge keys derived from IDs
- `expected_conversation_language`

Assertions:

- Frame + grounding **identical** across language variants (flag ON + needs matching ON + catalog-aware ON as required)
- Conversation Language may differ
- Do **not** assert exact LLM wording

Minimum scenario matrix: see `SEMANTIC-UNDERSTANDING-LAYER.md` (salon, gym, pricing, booking continuation, reschedule/cancel, mixed turn). Start with a solid subset if full matrix is too large for one PR — but gym lose-weight + salon need + pricing + affirmative continuation are mandatory.

## 4. Grounding / Brain gateway check

- Confirm knowledge / offering resolution for parity scenarios uses frame IDs (SUL as gateway into Business Brain), not english-only token intersect on raw Urdu
- No full embedding system in AI-013

## 5. Documentation

- Update `SEMANTIC-UNDERSTANDING-LAYER.md` status to implemented-in-progress / phase complete notes as appropriate
- Engineering review in app repo: `docs/engineering-reviews/AI-013-MULTILINGUAL-SEMANTIC-RUNTIME.md`
- Note alias → SUL ownership as follow-up (not blocking)

## 6. Tests beyond parity gate

- Canonical key uniqueness validations
- Seeder specs include UR / Roman aliases
- Flag OFF still green on legacy gates

---

# Out of scope

- Production embedding / vector search
- Full industry alias packs for every vertical
- Completing alias migration off Customer Needs tables
- Channel-specific forks
- Perfect Roman Urdu orthography coverage for all spellings

---

# Acceptance Criteria

- [x] Canonical need keys exist and appear on SemanticFrame for matched needs
- [x] Bootstrap EN/UR/Roman aliases for mandatory demo scenarios
- [x] Arabic-script matching does not rely solely on broken `\b` for need/catalog tokens
- [x] `multilingual_semantic_parity_regression_gate_spec` is permanent and failing-on-divergence
- [x] Mandatory parity scenarios pass with flag ON
- [x] Flag OFF legacy gates pass
- [x] Rollback plan verified
- [x] AI-013 engineering review published

---

# Rollback

Disable SUL + related flags. Canonical keys and alias rows are additive data — safe to leave. Parity gate can skip when flag OFF. See `ROLLBACK-PLAN.md`.
