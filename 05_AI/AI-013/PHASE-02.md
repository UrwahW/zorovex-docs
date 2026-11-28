# AI-013 — Phase 2
# Conversation Language in Conversation State

**Status:** Approved — Phase 2 complete  
**Parent:** AI-013 — Multilingual Semantic Runtime  

---

# Objective

Make **Conversation Language** a first-class Conversation State field and use it consistently for **Generation only**.

Producers, Business Rules, workflows, and Planning must remain language-agnostic.

---

# Why

Today `LanguageSupport` resolves org/memory defaults and injects **conflicting** PromptCompiler instructions. There is no per-turn detection and no Conversation State field. Expression is inconsistent for Urdu / Roman Urdu customers.

---

# Scope

Implement ONLY the following.

## 1. Detection

Create a small, deterministic detector (no LLM required for v1):

```text
backend/app/services/ai_runtime/conversation_language.rb
```

Values (frozen):

| Code | Meaning |
|------|---------|
| `en` | Predominantly English |
| `ur` | Urdu (Arabic / Nastaliq script) |
| `roman_ur` | Roman Urdu (Urdu in Latin script) |
| `mixed` | Clear mix of English + Urdu script and/or Roman Urdu |

Detection heuristics (v1 — deterministic):

- Arabic-script letter ratio → `ur` or contribute to `mixed`
- Known Roman Urdu tokens / particles (extend carefully from MatchingLexicon; do not explode lists) → `roman_ur` signal
- Latin English-only → `en`
- Significant combination → `mixed`

Precedence for **persisted** active language:

1. Explicit customer preference (memory / stated)
2. Current-turn detection (sticky update rules — do not thrash on one-word affirmatives)
3. Org default / config tone language mapped into the four codes when possible

## 2. Conversation State persistence

Extend Conversation State / dialogue_state contract:

```text
conversation_language: "en" | "ur" | "roman_ur" | "mixed"
```

- Peer to topic / active_entity / expectations — **expression state**, not business truth
- Update each turn under SUL flag ON (and Conversation State v2 when required by existing contract)
- Document lifecycle in `ConversationStateContract` comments

## 3. Generation wiring

Update `LanguageSupport` + `PromptCompiler`:

Replace conflicting instructions with a **single** rule:

> Reply in Conversation State `conversation_language`. Preserve mixed orthography when `mixed`. Do not change resolved facts, prices, or workflow outcomes.

- Do **not** tell the model both “mirror customer” and “reply in org default English”
- Voice fallbacks may use Conversation Language when available; else org language (existing behaviour)

## 4. Non-consumers (enforce)

Planning, workflows, GoalResolver, producers, Business Rules must **not** branch on `conversation_language`.

Add a short architectural comment / guard in docs; no need for runtime enforcement beyond code review + specs that Planning inputs ignore the field.

## 5. Tests

- Detector unit specs: EN, Urdu script, Roman Urdu, mixed fixtures
- Conversation State persistence specs
- `language_support_spec` / `prompt_compiler_spec` assert single instruction + Conversation Language when flag ON
- Flag OFF: existing language_support behaviour preserved (or documented intentional minimal cleanup only if zero English delta)

---

# Out of scope

- SUL assembler / SemanticFrame pipeline wiring (Phase 3)
- Canonical needs / aliases (Phase 4)
- Changing deterministic English workflow template strings globally (may remain English under polish until a later expression pass)
- Full preference extractor rewrite (extend only as needed for Urdu preference phrases)

---

# Acceptance Criteria

- [ ] `conversation_language` persisted on Conversation State when SUL path active
- [ ] Detector covers `en` / `ur` / `roman_ur` / `mixed` with unit fixtures
- [ ] PromptCompiler uses Conversation Language with one non-conflicting instruction (flag ON)
- [ ] No Planning / producer / rules forks on language
- [ ] Flag OFF regression gates pass
- [ ] Voice fallback still safe if language missing

---

# Rollback

Disable SUL flag. Conversation Language field may remain unused. Revert PromptCompiler instruction to prior helper if needed. See `ROLLBACK-PLAN.md`.
