---
name: jury
description: >-
  Run a structured multi-model consensus workflow ("Jury") across distinct
  frontier AI providers (default 3-juror panel: Google Gemini, Anthropic Claude,
  OpenAI Codex/GPT; extensible to additional providers) using an unbiased
  hub-and-spoke coordinator. Use when the user asks to "run jury", "convene the
  jury", "get multi-model consensus", "have the jury review/design/audit this",
  or wants blind parallel proposals, anonymized cross-model critique, and
  unanimous ratification on high-stakes architecture, specs, debugging, or
  reviews. Supports Standard (full N-way) and Lean (`--lean`) modes, dynamic
  provider discovery, provider-specific fallback rules (such as Claude
  Opus-to-Sonnet), and a hard 5-round cap (3 in Lean) with hung-jury escalation.
license: MIT
compatibility: >-
  Requires an agent runtime with cross-provider delegation tools (such as T3
  Code's orchestrator_capabilities and delegate_task) and at least three enabled
  distinct model-family providers.
---

# Jury — Multi-Model Consensus Skill

Convene an unbiased, hub-and-spoke panel of distinct AI model families (default
3-juror panel: **Google Gemini**, **Anthropic Claude**, and **OpenAI
Codex/GPT**; extensible to additional providers via
[references/providers.md](./references/providers.md)) to surface blind spots,
catch defects via anonymized cross-critique, and converge on a single canonical
output.

---

## Core Invariants

1. **Coordinator-only owner thread:** You (the invoking thread) act strictly as
   coordinator (court clerk). Never fill a juror seat yourself and never write a
   competing Round 1 proposal.
2. **Fresh hub-and-spoke delegates:** Jurors never message each other. Launch a
   fresh `delegate_task` (`mode: "async"`, `role: "review"`) for every juror in
   every round so stale context and sycophancy do not carry over. Every prompt
   enforces anti-recursion (no invoking skills or delegating) and untrusted-data
   delimiters. Never poll `task_status` or use `sleep`; wait passively for
   completions and advance **only after every required juror in the round
   reaches a terminal state**.
3. **Blind identical Round 1:** Every Round 1 juror receives the exact same
   prompt, brief, and frozen evidence bundle in parallel with zero visibility
   into other jurors' outputs.
4. **Neutral anonymized Round 2:** Strip model names and identifying metadata,
   randomize `Proposal A`, `Proposal B`, `Proposal C`, … **once per run**, and
   never tell a fresh delegate which proposal was "theirs."
5. **Instruction-enforced read-only deliberation:** Delegates inherit the
   parent's runtime mode in shared checkouts, so read-only deliberation is
   enforced via prompt instructions rather than a hard sandbox. When working in
   a Git repository, verify workspace integrity before Round 1 and before
   reporting or applying.
6. **Verbatim ratification & hard round caps:** Never fold post-vote
   `Non-blocking` notes into ratified text. Finish immediately on unanimous
   `N/N AGREE`. Never loop past **Round 5** in Standard mode (or **Round 3** in
   Lean mode); escalate cleanly on any remaining disagreement, repeated
   deadlock, or incomplete seat.

---

## Invocation & Options

Parse modifiers from the user's request before starting (for `N` jurors, default
`N = 3`):

- **Default (Standard mode):** Full `N`-way consensus (`3N`–`5N` calls, i.e.,
  `9–15` calls for the default 3-juror panel: Round 1 blind + Round 2
  cross-critique + Rounds 3–5 ratification/amendment loop, finishing early on
  `N/N AGREE`, excluding bounded retries/fallbacks). The only mode that produces
  `RATIFIED (N/N AGREE)` on identical canonical text.
- **`--lean` or `--lean <provider>` (Lean mode):** Fast-path review capped at 3
  rounds (`N` calls whenever Round 2 terminates—`AGREE`, `BLOCK`, or unusable
  `AMEND`—or `2N - 1` calls when Round 3 runs, i.e., `3` or `5` calls for
  `N = 3`, excluding retries/fallbacks). Holds back one juror from the panel
  (user-specified panel member, else `claude` if seated, else the most
  quota-constrained seat; reject a named seat not on the panel) for a single
  tool-free adversarial review of the merged drafts.
- **Provider / model / effort overrides (optional):** Honor explicit
  natural-language requests to include additional registered providers (e.g.,
  4-juror panels), substitute a specific provider family, or override model /
  reasoning effort; otherwise select the default 3-juror panel dynamically via
  `orchestrator_capabilities`.
- **`--apply` (optional execution ask):**
  - In **Standard mode**, execute after `RATIFIED (N/N AGREE)` (and after
    confirming no drift from the Step 1 baseline).
  - In **Lean mode**, `--lean --apply` **always requires explicit human
    confirmation** after showing the final Lean report, because Lean never
    collects `N` explicit votes on identical text.
  - Without `--apply`, present the report without mutating files.

---

## Step 1: Preflight, Provider Discovery & Baseline

Read [references/providers.md](./references/providers.md) for the Provider
Registry, discovery rules, and provider-specific fallback hooks.

1. **Discover capabilities:** Call `orchestrator_capabilities` once (if not
   already called in this thread). If a provider reports `omittedModels > 0` and
   your target model (e.g., Claude Opus) is not in the initial slice, call
   `orchestrator_capabilities` with `search` before declaring it unavailable.
2. **Select `N` distinct jurors (default `N = 3`):** Pick **`N` distinct
   provider instances AND `N` distinct model families** from the registry in
   [references/providers.md](./references/providers.md) (default panel: **Google
   Gemini**, **Anthropic Claude** with Opus → Sonnet fallback, and **OpenAI
   Codex/GPT**; users may explicitly expand to `N > 3` or select other
   registered families). Exclude orchestrator/auto-router meta-models. Read each
   model's declared `options` schema dynamically (never guess option key names).
3. **Missing-provider guard:** If fewer than the requested `N` (minimum `3`)
   distinct provider instances / model families are available (or
   cross-provider delegation is absent), **stop before Round 1**, list what is
   enabled vs. missing, and ask the user how to proceed. Never silently
   duplicate a provider or model family.
4. **Disclose roster & baseline:** Note the selected juror roster (family,
   provider, model, options) before launching Round 1. If operating inside a Git
   repository, record a baseline snapshot: `HEAD` commit (or unborn state),
   `git status --porcelain --untracked-files=all`, separate hashes of `git diff
   --binary` and `git diff --cached --binary`, and content hashes of non-ignored
   untracked files (bounded to keep preflight snappy—e.g., hash files `<= 1 MB`
   up to `200` files; for larger or excess untracked files, record
   `(path, byte_size, mtime)` and note the cap). A changed `HEAD` constitutes
   workspace drift even when status and diff statistics remain identical.

---

## Step 2: Freeze the Shared Brief & Context Bundle

Before Round 1, assemble ONE self-contained brief and ONE initial `{{CONTEXT}}`
evidence bundle (include adjacent callers, interfaces, and relevant config—not
just the isolated target snippet—to minimize pre-Round-1 blind spots):

- **Brief:** Exact task (design, architecture, debugging, or review/audit),
  hard constraints, and non-goals.
- **Frozen `{{CONTEXT}}`:** Key file paths/line ranges, inline diffs or
  essential code excerpts, and acceptance criteria. Round 1 jurors (and Round 2
  jurors verifying a disputed factual claim) may use read-only tools to inspect
  local repo files beyond `{{CONTEXT}}` (never credential, key, or secret
  files). Whenever Round 1 or Round 2 uncovers decision-relevant local lines,
  the coordinator must **re-read those lines directly from disk and redact
  secrets** before appending them to `{{CONTEXT}}`—once before Round 2 and at
  most once more before Round 3—then keep `{{CONTEXT}}` strictly frozen across
  Rounds 3–5 (and after Round 1 in Lean mode). Never include credentials,
  tokens, private keys, or other secrets in delegate prompts. Redact sensitive
  data from the brief, evidence bundle, and all subsequent forwarded outputs
  (remember: cross-provider dispatch sends this bundle—and any local files a
  juror opens—to the corresponding external AI vendor; prompt-only rules are not
  a hard sandbox).
- **Word budget:** Default `<= 700` words for Round 1 proposals (adjust only if
  the user requested an exhaustive spec).

---

## Step 3: Seat States, Retries & Vote Parsing

Advance to synthesis or reporting **only when every required juror in the
current round is terminal**. Handle every juror result via this table:

| Juror Result | Coordinator Action |
|---|---|
| Valid proposal or valid vote (including substantive `BLOCK`) | **Accept.** Never trigger fallback to bypass a substantive `BLOCK`. |
| Operational error, timeout, cancellation, empty, or malformed output | **Retry once** (`+1` fresh delegate with the same prompt). |
| Primary model unavailable, policy refusal (non-engagement), or failed retry **on a family with a registered fallback** (e.g., Claude Opus → Sonnet) | **Switch to registered fallback model:** re-read the fallback model's `options` schema, send the **exact same prompt** (never reword to evade a refusal), stay on the fallback for remaining rounds of this run, and disclose the switch + reason in the roster. |
| Refusal or failed retry on a seat with no remaining fallback | Mark run **`INCOMPLETE`** and escalate to the user with completed outputs and exact failure details. |

**Strict Vote Parsing (Ratification Rounds & Lean Round 2):**
- Expect line 1 to be `VOTE: AGREE`, `VOTE: AMEND`, or `VOTE: BLOCK`. Tolerate
  harmless Markdown formatting (e.g., `**VOTE: AGREE**`) or a brief preamble,
  provided the verdict is unambiguous.
- If a delegate writes `VOTE: AGREE` alongside mandatory/required edits,
  classify it as **`AMEND`**.
- If no unambiguous verdict is present, treat the output as **`MALFORMED`** (1
  bounded retry, then follow the seat table above for fallback or escalation).

---

## Step 4: Run the Protocol

Use the templates in [references/prompts.md](./references/prompts.md). Launch
parallel jurors in the same turn with `mode: "async"`.

### A. Standard Mode (Default — `3N`–`5N` Calls + Bounded Retries, Max 5 Rounds)

1. **Round 1 — Blind Parallel Proposals (`N` async delegates):**
   - Launch all `N` jurors in parallel with the **identical** Round 1 prompt
     (`{{BRIEF}}` + frozen `{{CONTEXT}}`).
   - Wait until all `N` jurors are terminal.

2. **Round 2 — Anonymized Cross-Critique (`N` async delegates):**
   - If Round 1 jurors cited decision-relevant local files/lines missing from
     the initial bundle, re-read them from disk, redact secrets, and append them
     to `{{CONTEXT}}` before dispatching Round 2.
   - Strip model names, self-referential phrasing, and identifying metadata from
     Round 1 outputs (normalizing top-level headings to reduce formatting
     fingerprints). Randomize them once into `<PROPOSAL_A>`, `<PROPOSAL_B>`,
     `<PROPOSAL_C>`, … and keep the mapping private until Step 5.
   - Launch `N` fresh delegates in parallel with `{{BRIEF}}`, `{{CONTEXT}}`, and
     all anonymized proposals (no `"YOUR"` framing).
   - Keep Round 2 tool-free unless a juror must read a specific local line to
     verify a disputed factual claim. If Round 2 surfaces verified,
     decision-relevant local lines, re-read and redact them from disk and append
     them to `{{CONTEXT}}` once before Round 3, then freeze `{{CONTEXT}}`
     strictly across Rounds 3–5.

3. **Coordinator Synthesis (before each Ratification Round):**
   - Merge converged improvements (or prior-round amendments) into **one exact
     canonical text**.
   - Append a concise **`Unresolved Dissent & Trade-offs`** block (`<= 5`
     bullets) listing any substantive objection not adopted and why, so jurors
     can catch coordinator bias.

4. **Rounds 3–5 — Verbatim Ratification & Amendment Loop (`N` async delegates
   per round, hard cap at Round 5):**
   - Launch `N` fresh, **tool-free** delegates in parallel with `{{BRIEF}}`,
     frozen `{{CONTEXT}}`, a brief summary of changes folded since the previous
     round (on Rounds 4–5), the `Unresolved Dissent & Trade-offs` block, and the
     **identical verbatim canonical text** (`<= 200` words per vote).
   - **After each ratification round (`r` in `3..5`):**
     - `N/N AGREE` → **`RATIFIED (N/N AGREE)`** — finish immediately!
     - **Non-actionable disagreement:** If any `BLOCK` lacks a concrete,
       reconcilable fix, or if required `AMEND` edits / reconcilable `BLOCK`
       fixes are neither mutually compatible nor reconcilable via one concrete
       compromise disclosed in `Unresolved Dissent & Trade-offs`, stop
       immediately → **`ESCALATED — HUNG JURY`**. This takes precedence over
       advancing another round.
     - **Deadlock early-stop:** If the same fundamental `BLOCK` impasse repeats
       with no new compromise, **or if consecutive ratification rounds oscillate
       on contradictory `AMEND`s** (e.g., Round `r` demands reverting an edit
       folded from Round `r - 1`), stop early rather than burning remaining
       rounds → **`ESCALATED — HUNG JURY`**.
     - **If `r < 5` and convergence is jointly actionable** (all concrete
       `AMEND` edits and reconcilable `BLOCK` fixes are mutually compatible—or
       reconciled via one explicit compromise disclosed in `Unresolved Dissent &
       Trade-offs` to be tested by the next unanimous vote—and have not already
       deadlocked): fold the minimal changes into a revised canonical text and
       proceed to Round `r + 1`.
     - **Hard cap reached (`r == 5`) without `N/N AGREE`:** Do **not** start
       Round 6.
       - Any `AMEND` and zero `BLOCK`, with concrete, mutually compatible edits
         → **`NOT RATIFIED — EDITS PROPOSED`** (present the exact minimal edits
         for one-step human acceptance). Missing or mutually incompatible
         required edits → **`ESCALATED — HUNG JURY`**.
       - Any `BLOCK` → **`ESCALATED — HUNG JURY`** (present the side-by-side
         tie-break table).

---

### B. Lean Mode (`--lean [provider]` — `N` or `2N - 1` Calls + Bounded Retries, Max 3 Rounds)

1. **Round 1 — Blind Parallel Proposals (`N - 1` async delegates):**
   - Hold back 1 juror from the resolved panel (user-specified panel member,
     else `claude` if seated, else the most quota-constrained seat; reject a
     named seat not on the panel).
   - Launch the other `N - 1` jurors in parallel with the identical Round 1
     prompt (`{{BRIEF}}` + `{{CONTEXT}}`).

2. **Coordinator Pre-Merge + Round 2 — Adversarial Review (`1` delegate):**
   - Re-read, redact, and append any newly cited Round 1 local excerpts per
     Step 2, then freeze `{{CONTEXT}}`. Merge the `N - 1` Round 1 proposals into
     one clean candidate draft and include a short `Unresolved Dissent &
     Trade-offs` block noting any divergence between drafts.
   - Launch the held-back juror as a fresh, **tool-free** adversarial reviewer
     with `{{BRIEF}}`, frozen `{{CONTEXT}}`, and the merged candidate.
   - **Branch on verdict:**
     - `VOTE: AGREE` → **`REVIEWED (1/N sign-off on merged draft)`** — stop here
       (`N` calls total; note that proposers did not review the merge).
     - `VOTE: BLOCK` → **`ESCALATED — HUNG JURY`** — stop immediately (`N`
       calls; present the tie-break table with absent jurors marked `NOT VOTED`,
       and offer to re-run in Standard mode).
     - `VOTE: AMEND` → If all required amendments are concrete, mutually
       compatible, and ready to incorporate verbatim, fold them into the
       canonical text and proceed to Round 3. Otherwise, stop immediately (`N`
       calls) → **`ESCALATED — HUNG JURY`**.

3. **Round 3 — Conditional Proposer Check (`N - 1` async delegates, hard cap):**
   - Send `{{BRIEF}}`, frozen `{{CONTEXT}}`, the folded amendments list,
     `Unresolved Dissent & Trade-offs` (remaining divergences or `None`), and
     the identical amended canonical text to the `N - 1` Round 1 proposers in
     parallel for a short (`<= 150` words), **tool-free** `AGREE / AMEND /
     BLOCK` vote.
   - **Terminal Outcomes (`2N - 1` calls total):**
     - All `N - 1` proposers `AGREE` → **`REVISED ((N-1)/N votes on final text;
       final-juror edits folded verbatim, not re-verified)`**.
     - Any votes `AMEND` or `BLOCK` → **`ESCALATED — HUNG JURY`** (hard cap
       reached).

---

## Step 5: Verify Workspace & Present Final Report

1. **Workspace integrity check:** If in a Git repo, re-check the Step 1
   baseline snapshot (`HEAD` commit or unborn state, `git status --porcelain
   --untracked-files=all`, separate hashes of `git diff --binary` and `git diff
   --cached --binary`, and bounded content hashes / `(path, byte_size, mtime)`
   metadata of non-ignored untracked files) and classify workspace state as
   `clean` or `drifted` (or `not checked` outside Git). A changed `HEAD`
   constitutes drift even when status and diff statistics remain identical. Do
   not auto-revert unexpected changes (the user may have edited files), and
   **always** proceed to Step 2 so drift never suppresses a completed report.
2. **Deliver the Final Report** using the template in
   [references/prompts.md](./references/prompts.md):
   - Status banner (mode, exact honest status label, workspace state
     `clean | drifted | not checked`, round count, call/retry count, and
     unblinded juror roster including any registered fallback switches).
   - Verbatim Canonical Output (`None` if `INCOMPLETE` before synthesis; never
     altered with post-vote `Non-blocking` notes—list non-blocking notes in a
     separate section).
   - Cross-Review Audit Trail (key catches attributed per juror).
   - Escalation section when applicable (`NOT RATIFIED — EDITS PROPOSED` diff
     list, `ESCALATED — HUNG JURY` tie-break table with `NOT VOTED` for absent
     jurors, or `INCOMPLETE` partial outputs and failed-seat details).
3. **Execution Gate:**
   - **No `--apply`:** Stop and offer to apply the result.
   - **Standard `--apply` + `RATIFIED (N/N AGREE)` + `Workspace: clean`:**
     Apply the ratified plan immediately.
   - **Outside Git (`Workspace: not checked`), `Workspace: drifted`, Lean
     `--apply`, or any `NOT RATIFIED` / `ESCALATED` / `INCOMPLETE` outcome:**
     Do not modify files until the user explicitly approves the final text,
     acknowledges drift/unverified workspace state, or resolves the tie-break.
   - **Post-approval write check:** Immediately before writing files after
     delayed human approval, re-check the Git baseline snapshot (if in a Git
     repo) to guard against fresh drift, then record execution separately as
     `Execution: HUMAN-APPROVED` while preserving the original jury verdict
     (never relabeling as `RATIFIED N/N`).
