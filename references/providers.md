# Provider Registry, Dynamic Discovery & Fallback Rules

`jury` avoids hardcoding brittle model IDs that go stale across releases.
Instead, it pairs an extensible **Provider Registry** with dynamic runtime
discovery via `orchestrator_capabilities`.

---

## 1. Provider Registry

### Default 3-Juror Panel (Enabled Out of the Box)

When the user does not specify custom providers, `jury` forms a 3-juror panel
from these three frontier families:

| Family | Preferred Provider IDs | Model Patterns | Primary / Fallback Rule | Notes |
|---|---|---|---|---|
| **Google (Gemini)** | `antigravity`, `google`, `gemini` | `gemini-*` | Top flagship Gemini model (no default secondary tier) | Exclude `*orchestrator*` meta-models. |
| **Anthropic (Claude)** | `claudeAgent`, `anthropic`, `claude` | `claude-*` | **Primary:** top `claude-opus-*` → **Fallback:** top `claude-sonnet-*` | Automatic Opus → Sonnet fallback on policy refusal, quota/rate-limit, or unavailability (see Section 3). |
| **OpenAI (Codex / GPT)** | `codex`, `openai` | `gpt-*`, `o[0-9]*`, `codex*` | Top flagship GPT/Codex model (no default secondary tier) | Prefer highest-capability flagship listed; verify positive OpenAI family match on hubs. |

### Optional / Extensible Provider Families

Users can explicitly include additional providers enabled in their orchestrator
(for example, *"run jury with gemini, claude, codex, and grok"* or *"swap
deepseek in for one seat"*), and contributors can add new entries via PR (see
[CONTRIBUTING.md](https://github.com/trix-dk/jury/blob/main/CONTRIBUTING.md)):

| Family | Typical Provider IDs | Model Patterns | Primary / Fallback Rule | Notes |
|---|---|---|---|---|
| **xAI (Grok)** | `xai`, `grok`, `cursor` | `grok-*` | Top flagship Grok model | Only when enabled and distinct from other seats. |
| **DeepSeek** | `deepseek`, `opencode`, `openrouter` | `deepseek-*` | Top reasoning/flagship model (`deepseek-r*`, `deepseek-v*`) | Ensure distinct provider instance if routed via a hub. |
| **Mistral** | `mistral`, `opencode` | `mistral-*`, `codestral-*`, `devstral-*` | Top flagship Mistral/Devstral model | — |
| **Alibaba (Qwen)** | `qwen`, `opencode`, `ollama` | `qwen*` | Top flagship Qwen coder/reasoning model | — |
| **Meta (Llama / Local)** | `ollama`, `lmstudio`, `pi`, `opencode` | `llama*` | User-selected local/hosted flagship | Useful for privacy-sensitive or hybrid panels. |

> **Want to add a provider or provider-specific fallback rule?** Open a PR
> updating the table above—see
> [CONTRIBUTING.md](https://github.com/trix-dk/jury/blob/main/CONTRIBUTING.md).

---

## 2. Dynamic Discovery (`orchestrator_capabilities`)

At the start of a `jury` run, call `orchestrator_capabilities` once (if not
already called in this thread) and inspect `providers[]`:

1. **Filter to runnable providers:** Keep only enabled providers where
   `canRunChildTask === true` (and `canRunCrossProviderChildTask === true` when
   present for cross-provider seats).
2. **Search omitted catalogs before giving up:** Some providers truncate their
   default model list (`omittedModels > 0`). If a target flagship model (such as
   Claude Opus) is not in the initial response, call
   `orchestrator_capabilities` with `search` (e.g., `search: "opus"`) before
   treating it as unavailable.
3. **Enforce `N` distinct provider instances AND `N` distinct model families:**
   - Default `N = 3` using the Default 3-Juror Panel above (or user-requested
     `N >= 3` families from the registry).
   - **Prefer native providers over multi-family hubs:** A single provider
     instance (for example, `antigravity`, `opencode`, or `openrouter`) may
     advertise models from multiple families (such as both Gemini and Claude).
     Always prefer each family's native provider first, and enforce **both**
     unique `providerInstanceId` **and** unique model family across all seats so
     two jurors never collapse onto the same provider or family.
4. **Exclude meta-models:** Never select `auto` routers or orchestrator-specific
   meta-models (e.g., `*orchestrator*`) for juror seats—their underlying family
   cannot be guaranteed distinct. Always require positive model-family
   identification before seating a juror.
5. **Select top flagship & schema-driven options:**
   - Pick the highest-capability flagship model in each family (respecting any
     explicit user override).
   - Inspect that exact model's declared `options[]` array in the live
     `orchestrator_capabilities` response and pass only declared option IDs and
     allowed values (preferring a `high` reasoning/effort level when offered,
     unless the user asked for another level). Never hardcode or guess option
     keys.
   - If a declared option is rejected after a provider update, re-query
     `orchestrator_capabilities` with `refresh: true` and retry once with the
     refreshed schema.
6. **Missing providers:** Follow the Missing-Provider Guard in `SKILL.md` (stop
   before Round 1, report enabled vs. missing families/providers, and ask the
   user how to proceed).

---

## 3. Registered Fallback Rules (Default: Claude Opus → Sonnet)

When a provider family in the registry defines a primary → fallback rule (such
as Anthropic's **Claude Opus → Claude Sonnet**):

1. **Primary choice:** Select the top available primary model (`claude-opus-*`)
   after searching if `omittedModels > 0`.
2. **Automatic fallback triggers:** Switch that juror seat to its registered
   fallback model (`claude-sonnet-*`) when **any** of these happen:
   - **Policy refusal (non-engagement):** Primary declines to engage with a
     legitimate technical task (e.g., ML research, security review, or benign
     dual-use analysis).
   - **Operational failure after 1 retry:** Rate limit, quota exhaustion,
     overload, timeout, or failed retry on the primary model.
   - **Unavailable:** Confirmed absent from the catalog (including after
     `search`) or fails to start.
3. **Hard boundary — refusal vs. substantive `BLOCK`:**
   - A substantive technical or safety **`VOTE: BLOCK`** (engaging with the
     brief and explaining concrete flaws/risks) is a **valid juror vote** and
     must **NEVER** trigger fallback.
   - Never reword or water down the prompt to evade a refusal; send the **exact
     same prompt** to the fallback model.
4. **Fallback hygiene:**
   - **Re-validate eligibility & distinctness:** Confirm the fallback model runs
     on a runnable provider (`canRunChildTask === true`) whose
     `providerInstanceId` does not collide with any other seated juror.
   - **Re-read the fallback model's declared `options[]` schema** before
     dispatching (do not assume primary and fallback share identical option
     keys/values).
   - Re-run only the failed juror's round on the fallback model with a fresh
     `delegate_task` (keep other jurors' outputs intact).
   - Once triggered, stay on the fallback model for all remaining rounds of that
     `jury` run for consistency and disclose the switch + exact trigger reason
     in the Final Report.
5. **If primary and fallback both fail (or no fallback is registered):** Mark
   the run `INCOMPLETE` and escalate to the user (never silently substitute
   another model family into that seat).

---

## 4. Dispatch & Waiting Conventions

- Pass `mode: "async"` and `role: "review"` on every juror `delegate_task`.
- Dispatch all parallel jurors for a round in the same turn, then end your turn
  to receive completion notifications passively. Never poll `task_status` or
  run shell `sleep` loops.
- Wait until **every** required juror in the round is terminal before moving to
  synthesis, cross-critique, or ratification.

---

## 5. Runtime Compatibility

`jury` installs in any Agent Skills–compatible harness, but **executing** it
requires an orchestrator exposing cross-provider delegation (such as T3 Code's
`orchestrator_capabilities` and `delegate_task`, or an equivalent multi-provider
MCP bridge). If no cross-provider delegation tool is available in the active
session, stop at Step 1 and tell the user rather than simulating a multi-vendor
jury with a single model.
