# `jury` — Multi-Model Consensus Agent Skill

> **Compatibility:** Installs anywhere that supports `SKILL.md` (T3 Code, Claude
> Code, Codex, Antigravity, `npx skills`), **runs wherever your agent has
> cross-provider delegation** (e.g., **T3 Code** with `orchestrator_capabilities`
> and `delegate_task` enabled across 3+ distinct model-family providers).

An open, repo-agnostic agent skill that convenes an unbiased **multi-model
jury** — defaulting to **Google Gemini**, **Anthropic Claude**, and **OpenAI
Codex/GPT**, and extensible to any additional provider family (xAI Grok,
DeepSeek, Mistral, Qwen, local Ollama, etc.) via an open Provider Registry.

Instead of trusting a single model's blind spots — or letting models anchor on
each other's first draft — `jury` isolates Round 1 proposals, runs neutral
anonymized cross-critique so jurors catch each other's defects, and ratifies one
exact canonical output within a hard 5-round cap (3 rounds in Lean mode), or
escalates cleanly on a **hung jury**.

> **Privacy note:** Cross-provider dispatch sends the shared brief, frozen
> context excerpts, and **any local files a juror opens via read-only tools** to
> the corresponding external AI vendor(s). Prompt rules forbid opening secret or
> credential files, but instruction-only rules are not a hard sandbox—never run
> `jury` in repositories containing secrets you cannot risk exposing, and redact
> sensitive data before starting.

---

## Why `jury`?

- **Unbiased coordinator-only owner thread:** The invoking thread acts strictly
  as court clerk — framing the brief and orchestrating rounds, never filling a
  juror seat or submitting a competing proposal.
- **Blind identical Round 1:** All participating jurors receive the exact same
  prompt and frozen evidence bundle in parallel with zero visibility into each
  other's answers.
- **Neutral anonymized Round 2:** Drafts are stripped of model identifiers,
  randomized once into `Proposal A / B / C / …`, and critiqued without ownership
  cues (`"YOUR"` framing removed).
- **Fresh hub-and-spoke delegates:** Every round uses fresh delegates with
  anti-recursion and untrusted-data guards — no stale context or sycophancy.
- **Extensible provider registry + dynamic discovery:** Defaults to 3 frontier
  providers (Gemini, Claude, OpenAI) and supports expanding to `N >= 3` jurors
  or adding new providers via PR ([references/providers.md](./references/providers.md)).
  Supports provider-specific fallback rules (such as **Claude Opus → Sonnet** on
  policy refusals, rate limits, or unavailability — never bypassing a
  substantive `BLOCK`).
- **Honest voting & hard round caps:** Reserves `RATIFIED (N/N AGREE)` strictly
  for `N` independent `AGREE` votes on identical verbatim text, allows up to 2
  amendment/re-ratification cycles in Standard mode (hard cap at Round 5; early
  stop on non-actionable disagreement or deadlock), keeps Lean capped at 3
  rounds, and escalates cleanly on a hung jury.
- **Read-only by default:** Jurors are instructed not to mutate files, backed by
  baseline-vs-final Git snapshots (`HEAD`, porcelain status, binary diff hashes,
  and untracked file content hashes) when running inside a repository.

---

## Standard vs. Lean Mode

*(Shown for the default 3-juror panel `N = 3`; generalizes cleanly to any `N >= 3`.)*

| Step | **Standard Mode (default)** | **Lean Mode (`--lean [provider]`)** |
|---|---|---|
| **Round 1** | **All `N`** propose blind in parallel *(3 calls)* | **`N - 1`** propose blind in parallel; 1 held back, default `claude` *(2 calls)* |
| **Round 2** | **All `N`** run anonymized cross-critique *(3 calls)* | Coordinator merges drafts → **held-back juror** runs 1 tool-free adversarial review *(1 call)* |
| **Round 3** | Coordinator synthesizes canonical text + dissent summary → **all `N`** vote `AGREE / AMEND / BLOCK` *(3 calls)* | On R2 `AGREE`: done *(3 calls)*. On foldable R2 `AMEND`: fold verbatim & check with proposers *(5 calls)*. On R2 `BLOCK` or unusable `AMEND`: escalate *(3 calls)* |
| **Rounds 4–5** | *Conditional:* if Round 3/4 returns jointly actionable `AMEND` (or reconcilable `BLOCK`), fold minimal edits & re-ratify *(+`N` calls/round; hard cap Round 5, early stop on deadlock)* | *Not used* (Lean stays capped at 3 rounds to preserve its fast-path budget) |
| **Call budget** | **`3N`–`5N` calls** *(9–15 for `N = 3`, excluding bounded retries/fallbacks)* | **`N` calls if Round 2 terminates, else `2N - 1`** *(3 or 5 for `N = 3`, excluding bounded retries/fallbacks)* |
| **Success label** | `RATIFIED (N/N AGREE)` | `REVIEWED (1/N sign-off)` or `REVISED ((N-1)/N votes; final-juror edits not re-verified)` |
| **`--apply` gate** | Auto-applies only on `RATIFIED (N/N AGREE)` + verified `Workspace: clean` | **Always** asks for explicit human confirmation first |
| **Best for** | High-stakes architecture, hard bugs, critical specs, audits | Tight quota on one provider, medium-stakes choices, faster turnaround |

```text
Standard Mode (9–15 calls for N=3, max 5 rounds):
  Coordinator ──► [Juror 1, Juror 2, Juror 3] (Round 1: blind identical)
              ──► [Juror 1, Juror 2, Juror 3] (Round 2: anonymized A/B/C critique)
              ──► Coordinator synthesizes 1 canonical text + dissent summary
              ──► [Juror 1, Juror 2, Juror 3] (Rounds 3–5: verbatim AGREE / AMEND / BLOCK)
              ──► N/N AGREE → RATIFIED  |  Compatible AMEND at R5 (0 BLOCK) → Proposed Edits  |  Deadlock/BLOCK/Incompatible → HUNG JURY

Lean Mode (--lean claude — 3 or 5 calls for N=3, max 3 rounds):
  Coordinator ──► [Juror 1, Juror 2]          (Round 1: blind identical)
              ──► Coordinator merges drafts + notes divergences
              ──► [Held-Back Juror]           (Round 2: 1 tool-free adversarial review)
              ──► AGREE → REVIEWED (1/N sign-off, 3 calls)
              ──► BLOCK or unusable AMEND → ESCALATED — HUNG JURY (3 calls)
              ──► Foldable AMEND → Fold verbatim → [Juror 1, Juror 2] (Round 3: 5 calls)
                          ──► All AGREE → REVISED  |  Any AMEND/BLOCK → ESCALATED — HUNG JURY
```

---

## When to Use (and When Not to Use)

### Great Use Cases

- **High-stakes architecture & system design:** Database schemas, auth/session
  flows, caching & invalidation, distributed concurrency, or API contracts where
  a single missed invariant is expensive to unwind.
- **Hard bugs & root-cause analysis:** Race conditions, subtle math/pricing bugs,
  memory leaks, or flaky production incidents where one model can tunnel-vision
  on a plausible-looking wrong theory.
- **Security, migration & infra audits:** Reviewing PRs, IAM/RLS policies,
  zero-downtime DB migrations, or deployment scripts before running them.
- **Specs, charters & skill/protocol design:** Anything that needs crisp edge-case
  coverage and internal consistency across multiple documents (this skill itself
  was hardened by dogfooding across 5 rounds).
- **Medium-stakes second opinions (`--lean`):** Fast cross-model sanity check
  when one provider's quota is tight.

### When NOT to Use `jury`

- **Simple, well-scoped coding tasks:** Renaming symbols, writing straightforward
  CRUD endpoints, fixing obvious typos, or routine UI tweaks — a single frontier
  model is faster and cheaper.
- **Strict confidentiality / NDA / secret-heavy code:** `jury` sends the shared
  brief, context excerpts, and any local files opened by Round 1–2 jurors to
  **external AI vendors on the panel** (and prompt-only restrictions are not a
  hard sandbox). Do not use it on data restricted to a single approved vendor or
  local-only environment.
- **Purely subjective taste or creative brainstorming:** Naming, copywriting
  style, or visual polish rarely benefit from adversarial ratification votes and
  tend to produce noisy style nitpicks.
- **Latency-sensitive or ultra-tight token budgets:** Standard mode runs `9–15`
  frontier calls for `N = 3`; even Lean runs `3–5`. Skip it when you need an
  instant answer.
- **Massive multi-file refactors during deliberation:** `jury` is designed for
  read-only deliberation and plan ratification first — not concurrent
  multi-agent code editing. Ratify the plan with `jury`, then execute cleanly.

---

## Installation

### Option 1: Agent Skills CLI (`npx skills`)

```bash
npx skills add trix-dk/jury
```

### Option 2: Global Manual Install

Clone once and symlink into whichever harness(es) you use:

```bash
git clone https://github.com/trix-dk/jury ~/.skills/jury

# T3 Code / Claude Code
mkdir -p ~/.claude/skills
ln -s ~/.skills/jury ~/.claude/skills/jury

# Codex
mkdir -p ~/.codex/skills
ln -s ~/.skills/jury ~/.codex/skills/jury

# Antigravity
mkdir -p ~/.gemini/config/skills
ln -s ~/.skills/jury ~/.gemini/config/skills/jury
```

### Option 3: Project-Local Install (Tracked in Your Repo)

Copy the skill files into `.agents/skills/jury` (avoid running `git clone`
directly inside another Git repository, which creates a nested gitlink instead
of committing the files):

```bash
(
  set -e
  tmpdir="$(mktemp -d)"
  trap 'rm -rf "$tmpdir"' EXIT
  git clone --depth 1 https://github.com/trix-dk/jury "$tmpdir/jury"
  mkdir -p .agents/skills/jury
  cp -R "$tmpdir/jury/SKILL.md" "$tmpdir/jury/references" \
    "$tmpdir/jury/LICENSE" .agents/skills/jury/
)
```

Or add it explicitly as a Git submodule:

```bash
git submodule add https://github.com/trix-dk/jury .agents/skills/jury
```

---

## Usage Examples

```text
Use the jury skill to design the caching and invalidation strategy for our billing API.
```

```text
Run jury --lean claude to review this database migration plan before we apply it.
```

```text
Run jury with Gemini, Claude, Codex, and Grok to audit src/auth/ for security regressions.
```

```text
Run jury --apply to design and implement the retry backoff fix once the panel ratifies it.
```

---

## Adding Providers & Contributing

`jury` is designed to grow beyond the default 3 providers. If you use **xAI
Grok**, **DeepSeek**, **Mistral**, **Qwen**, **Ollama**, or another orchestrator
provider, PRs to add or refine entries in
[references/providers.md](./references/providers.md) are very welcome — see
[CONTRIBUTING.md](./CONTRIBUTING.md).

---

## Illustrative Example Output

*(Illustrative excerpt showing the structure of a ratified Standard run.)*

```markdown
## Jury Report

- **Status:** `RATIFIED (3/3 AGREE)`
- **Execution:** `Not applied`
- **Workspace:** `clean`
- **Mode:** `Standard`
- **Rounds / Calls:** `3 / 5 rounds, 9 calls (+ 0 retries)`
- **Juror Roster:**
  - **Google (Gemini):** `antigravity / gemini-4-neon` (`thought_level: high`)
  - **Anthropic (Claude):** `claudeAgent / claude-opus-5-6` (`effort: high`)
  - **OpenAI (Codex):** `codex / gpt-6.3-astra` (`reasoningEffort: high`)

### Canonical Output
<Verbatim agreed design or ranked audit findings>

### Key Cross-Review Catches
- **Gemini:** Caught stale-cache race during concurrent token refresh.
- **Claude:** Added idempotency key requirement and rollback invariant.
- **OpenAI:** Identified missing TTL jitter causing thundering-herd spikes.
```

---

## Troubleshooting

- **Missing provider / standalone harness:** `jury` stops before Round 1 if
  fewer than `N` (minimum 3) distinct model-family providers are enabled, or if
  cross-provider delegation tools are unavailable. Enable the missing provider
  in your orchestrator (e.g., T3 Code) or explicitly tell the agent how you want
  to proceed.
- **Rejected model option:** The skill reads each model's live `options` schema
  from `orchestrator_capabilities`. If an option is rejected after a provider
  update, re-query `orchestrator_capabilities` with `refresh: true` and retry
  once.
- **Incomplete seat or primary refusal:** If a primary model with a registered
  fallback (like Claude Opus) refuses a legitimate technical task or hits quota,
  `jury` automatically retries that seat on its registered fallback (Claude
  Sonnet) using the exact same prompt and discloses the switch. If a seat with
  no remaining fallback fails after one retry, the run stops with `INCOMPLETE`
  and surfaces partial outputs for your decision.

---

## Repository Layout

```text
jury/
├── SKILL.md                  # Core skill instructions (YAML frontmatter + protocol)
├── README.md                 # Human-facing documentation, install & troubleshooting
├── CONTRIBUTING.md           # Guide for adding new providers and improving templates
├── LICENSE                   # MIT License
└── references/
    ├── prompts.md            # Round 1, Round 2, Lean, Ratification (Rounds 3–5), and Report templates
    └── providers.md          # Extensible Provider Registry, dynamic discovery & fallback rules
```

---

## License

MIT — see [LICENSE](./LICENSE).
