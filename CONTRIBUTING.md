# Contributing to `jury`

Forks and pull requests are welcome — especially to add new AI provider
families, improve fallback rules, or tighten protocol edge cases!

---

## Adding a New Provider Family

Most provider additions only need a small PR to
[references/providers.md](./references/providers.md):

1. **Add a row to the Optional / Extensible Provider Families table** in
   `references/providers.md` with:
   - **Family name** (e.g., `xAI (Grok)`, `DeepSeek`, `Mistral`, `Qwen`)
   - **Typical provider IDs** as exposed by orchestrators like T3 Code
   - **Model ID patterns** (so the skill avoids colliding with multi-family hubs)
   - **Primary / fallback rule** (if that provider benefits from an automatic
     secondary-tier fallback on refusal/quota, like Anthropic's Opus → Sonnet)
   - **Notes** (e.g., meta-models or routers to exclude)
2. **Preserve the core discovery invariants:**
   - Do **not** hardcode version-pinned model IDs or option keys (`SKILL.md`
     always reads live models and `options[]` schemas dynamically from
     `orchestrator_capabilities`).
   - Keep **distinct `providerInstanceId` AND distinct model family**
     enforcement intact so multi-family hubs never duplicate a vendor or family.
   - Never add a fallback rule that bypasses a substantive `VOTE: BLOCK`.
3. **Test on a real multi-provider run** if you have access to that provider, and
   note in your PR description which orchestrator and provider ID you verified.

---

## Improving Prompts or Protocol Rules

- Keep `SKILL.md` concise (progressive disclosure: bulky templates and provider
  tables belong in `references/`).
- Keep all cross-file counts, status labels, and execution gates consistent
  across `SKILL.md`, `references/prompts.md`, `references/providers.md`, and
  `README.md`.
- Maintain strict read-only deliberation defaults, anti-recursion guards, and
  untrusted-data delimiters across all templates.
