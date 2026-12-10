# OpenCode Context Management: Complete Study Notes

## 1. What Is Context?

**Context** is everything your AI model can "see" in a single turn when predicting the next token. The **context window** is the maximum number of tokens the model can hold in working memory at once.

Your latest prompt is usually only a tiny fraction of total context. In an agentic coding session, context consists of:

1. **System & Project Instructions:** Built-in agent prompts, `AGENTS.md`, rules, and tool schemas.
2. **Conversation History:** Every prior user message and assistant reply in the session.
3. **Reasoning Tokens:** Internal thinking blocks generated during multi-step problem solving.
4. **Tool Calls & Results:** File contents returned by `read`, search hits from `grep`/`glob`, `webfetch` pages, and `shell` stdout/stderr.
5. **Latest User Prompt:** Your newest message.

> **Mental Model — Context as RAM:** Treat the context window like working RAM. Loading irrelevant files, giant logs, or stale debugging dead-ends slows down inference, inflates token cost, and degrades answer accuracy.

---

## 2. Token Economics & Prompt Caching

### Why Context Grows Exponentially
LLMs are stateless between turns—every time you send a message, the model reprocesses the **entire accumulated conversation**:
* If your session already holds **100,000 tokens** and you send **10 follow-up messages**, the provider processes **at least 1,000,000 input tokens** even before counting new file reads or tool outputs.
* OpenCode displays live context usage (token count, percentage of context limit, and estimated spend) in the TUI sidebar so you can spot bloat early.

### How Prompt Caching Helps (and Its Limits)
Providers cache unchanged prompt prefixes (system instructions, early messages, static files) and charge significantly less for cached input tokens than uncached ones (often ~90–95% cheaper). However:
* **Cache hits are not guaranteed** if the prompt prefix changes or expires.
* **Cached tokens still cost money** and **still consume context window space**.
* **Best practice:** Keep files on disk and let OpenCode read only what it needs on demand rather than dumping huge reference files into every prompt.

---

## 3. Starting Fresh with Sessions (`/new` & `/sessions`)

The simplest and highest-impact way to keep context clean is starting a fresh session whenever you switch tasks or notice the model clinging to outdated assumptions.

### How to Use Session Commands
* **Start a clean session:** Run `/new` (or press `Ctrl+X` then `N`).
  * Clears conversation history and resets token usage to zero.
  * Keeps your working directory files intact and reloads project instructions (`opencode.jsonc`, `AGENTS.md`, agents, and skills).
* **Switch back to an earlier session:** Run `/sessions` (or press `Ctrl+X` then `L`) to browse and resume previous conversations, or switch via TUI tabs (which can be toggled in `/settings`).

---

## 4. Ignoring Noisy Files (`.gitignore`, `.ignore`, `watcher.ignore`)

Preventing OpenCode from scanning generated artifacts, lockfiles, and bulky logs keeps both search results and context windows lean.

### Step 1: Standard `.gitignore`
OpenCode's `grep` and file discovery tools use `ripgrep`, which automatically skips paths ignored by `.gitignore`. Always ignore:
* Dependency directories (`node_modules/`, `.venv/`)
* Build outputs (`dist/`, `build/`, `__pycache__/`)
* Local logs and temporary dumps (`logs/`, `*.log`)

```gitignore
node_modules/
.venv/
dist/
logs/
```

### Step 2: Project `.ignore` (Search-Only Overrides)
Use a `.ignore` file in your project root when you want to **hide tracked files from OpenCode's search** or **re-include gitignored folders** without changing Git tracking:
* Prefix with `!` to **re-include** a path ignored by `.gitignore`.
* Add a normal pattern to **exclude** a Git-tracked file from `ripgrep` searches (note: the agent can still read the file directly if explicitly told its path).

```gitignore
# Re-include dist/ so OpenCode can search compiled output
!dist/

# Exclude noisy lockfiles and huge fixtures from search results
uv.lock
package-lock.json
fixtures/xl-dump.json
```

### Step 3: Suppress File Watcher Noise (`watcher.ignore` in `opencode.jsonc`)
OpenCode watches project files so it can hot-reload skills, agents, and plugins. If a dev server or test runner constantly writes logs or build artifacts, ignore them in `opencode.jsonc` under `watcher.ignore`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "watcher": {
    "ignore": [
      "node_modules/**",
      "dist/**",
      ".git/**",
      "logs/**"
    ]
  }
}
```
*(Note: `watcher.ignore` only suppresses filesystem watch events—it does not block OpenCode from reading or searching those files when needed.)*

---

## 5. Avoiding "Lost in the Middle"

Models retrieve facts and follow constraints most reliably from the **beginning** and **end** of long contexts, while details buried in the middle get overlooked more easily.

### Practical Rules for Structuring Prompts & Docs
1. **Put critical instructions first:** State the core objective, file scope, and hard constraints in the opening lines.
2. **Place long reference data before your final ask:** When pasting logs or docs, put the data block at the top and repeat your exact question/acceptance check at the very end.
3. **Keep project entry docs (`README.md` / `AGENTS.md`) concise:** Put essential run, test, lint, and type-check commands in the first ~20 lines, and link to deeper specs (e.g., `docs/spec.md`) rather than duplicating everything inline.

---

## 6. Compaction (`/compact` & `opencode.jsonc`)

When a long session approaches the model's context limit, a raw API call would fail with a context-length error. OpenCode prevents hard stops via **compaction**.

### How Compaction Works
1. OpenCode summarizes the older conversation history—preserving the goal, key files, constraints, decisions made, and next steps.
2. It retains recent conversation turns alongside that summary so immediate work stays intact.
3. Compaction is **lossy** for the active prompt window (fine-grained details from early turns are condensed), though full history remains stored on disk.

### How to Use Compaction
* **Automatic compaction:** Enabled by default (`"auto": true`). OpenCode triggers it automatically before hitting the model's context ceiling.
* **Manual compaction (`/compact`):** Type `/compact` at natural checkpoints (such as right after finishing a feature or making a Git commit). You can also pass steering instructions to tell OpenCode what to emphasize in the summary:
  ```text
  /compact Keep all database schema decisions and failing test names; drop earlier exploration logs.
  ```
* **Undoing a compaction:** If compaction summarized away details you still need, run `/undo` before sending another prompt to restore the pre-compaction context.

### Configuring Compaction in `opencode.jsonc`

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "compaction": {
    "auto": true,
    "keep": {
      "tokens": 10000
    },
    "buffer": 20000
  }
}
```

| Setting | Purpose |
| :--- | :--- |
| `compaction.auto` | Automatically compacts when approaching the context window limit (`true` by default). |
| `compaction.keep.tokens` | Approximate number of recent tokens preserved verbatim alongside the generated summary. |
| `compaction.buffer` | Safety margin (in tokens or percentage like `"20%"`) reserved below the model's maximum context limit before compaction triggers. |

---

## 7. Rolling Back Context & Edits (`/undo` and `/redo`)

OpenCode treats session history and workspace snapshots as reversible checkpoints.

### How `/undo` and `/redo` Work Step by Step
1. **Rollback last turn (`/undo` or `Ctrl+X` then `U`):**
   * Removes your last prompt and the model's response from active context.
   * Reverts tracked file modifications made during that turn using OpenCode's Git-backed snapshot.
   * Places your previous prompt back in the input box so you can refine and resend it.
   * You can run `/undo` multiple times in a row to step backward through consecutive turns.
2. **Restore rolled-back turn (`/redo` or `Ctrl+X` then `R`):**
   * Restores the conversation turn and file edits you just undid.
   * **Important constraint:** `/redo` only works *before* you send a new prompt. Once you submit a new message, the undone branch is discarded permanently.

### Limitations to Keep in Mind
* Requires a **Git repository** for filesystem snapshot restoration.
* **Cannot undo external side effects** caused by `shell` commands—such as database mutations, remote API calls, package installs, Git-ignored files, or files outside the project directory.

---

## 8. Branching Conversations with `/fork`

`/fork` lets you split your current session into a brand-new session starting from a chosen message in your conversation history.

### When to Use `/fork`
* Testing an experimental refactor without polluting your main session's context.
* Exploring two different implementation designs from the same architectural setup.
* Isolating a side investigation while keeping your primary thread clean.

### How to Use `/fork` Step by Step
1. **Trigger `/fork`:** Run `/fork` inside an active session that already has message history (it is unavailable in an empty session).
2. **Pick the fork point:** Select the message in the history from which you want the new branch to diverge.
3. **Work in the forked session:** OpenCode opens a new session pre-loaded with context up to that fork point.
4. **Return anytime via `/sessions`:** Switch back to your original session whenever needed.

> **Shared Working Directory Warning:** `/fork` splits the **conversation context**, not your filesystem. Both the original and forked sessions share the same working directory—file edits made in the fork remain on disk when you switch back unless you revert them or use a separate `git worktree`.

---

## 9. Protecting Secrets in Context

Everything injected into a session—pasted snippets, read files, shell output, and error logs—becomes part of the model's context, gets transmitted to your configured AI provider, and is persisted in local session history on disk.

### Common Ways Secrets Leak
* Pasting API keys, database URLs, or JWTs directly into a prompt.
* Letting OpenCode read `.env`, `.secrets`, or credential JSON files.
* Running `shell` commands (`env`, `printenv`, verbose curl/debug logs) that print tokens to stdout/stderr.
* Exporting or sharing session transcripts containing sensitive output.

### Defense-in-Depth Best Practices
1. **Explicitly deny secret file reads in `opencode.jsonc`:**
   By default, OpenCode prompts (`ask`) before reading `.env`, while allowing general file reads. Lock down all secret patterns with `"effect": "deny"` (remembering that rules evaluate top-to-bottom and the **last matching rule wins**):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "read", "resource": "*", "effect": "allow" },
    { "action": "read", "resource": "*.env", "effect": "deny" },
    { "action": "read", "resource": ".env.*", "effect": "deny" },
    { "action": "read", "resource": "*.secrets", "effect": "deny" },
    { "action": "read", "resource": "**/credentials*.json", "effect": "deny" }
  ]
}
```

2. **Use config variable substitution for provider keys:** Reference `{env:VAR_NAME}` or `{file:~/.secrets/key}` in `opencode.jsonc` instead of hardcoding keys.
3. **Gate `shell` commands:** Require `"effect": "ask"` on broad `shell` rules so a command cannot dump environment variables or secret files into stdout without your review.
4. **Never paste raw credentials into chat:** Redact tokens (`sk-...REDACTED`) before sharing logs or stack traces.
