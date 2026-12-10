# Prompting, OpenCode Agents, Voice & Provider Guides: Study Notes

## 1. Software Engineering Mindset for Prompting

Effective prompting with coding agents is not magic phrases or theatrical hype ("YOU ARE A 10X SENIOR ENGINEER..."). It is disciplined software engineering: specifying intent clearly, constraining scope, supplying real context, defining edge cases, and requiring verification.

### What Agents Do Well vs. What You Must Provide

* **Where Agents Excel:**

  * Applying edits quickly across files.

  * Searching repositories and spotting existing code patterns.

  * Running tests, linters, and type checkers to verify changes.

* **What Agents Lack on Their Own:**

  * Business goals, user trust requirements, and product priorities.

  * Historical context, roadmaps, and out-of-band architecture decisions.

  * Live runtime state unless you provide logs, traces, or reproduction steps.

  * Taste, restraint around lines of code, and knowing when *not* to over-engineer.

### Practical Prompting Rules & Examples

1. **Clarify Scope:** Narrow the target so the agent does not touch unrelated surfaces.

   * *Website Auth Example:* Instead of *"Fix authentication on the site,"* specify *"Update the session cookie rotation logic in `src/auth/session.ts` for web login only; leave OAuth callback routes untouched."*

   * *Subscription Agent Example:* Instead of *"Improve the subscription agent,"* specify *"Update the billing-tier quota check in `src/billing/quota.ts` used by the subscription agent before starting a paid workflow."*

2. **Define Constraints & Edge Cases:** State what must not change and what tricky cases exist.

   * *Website Auth Example:* *"Preserve existing `HttpOnly`, `SameSite=Lax`, and `Secure` cookie attributes. Handle expired refresh tokens and clock skew without logging valid sessions out early."*

   * *Subscription Agent Example:* *"Do not trigger a new charge automatically. Handle grace-period users, canceled subscriptions mid-cycle, and zero-remaining-credit edge cases cleanly."*

3. **Point to Existing Patterns:** Direct the agent to proven conventions in the repo rather than hoping it guesses.

   * *Website Auth Example:* *"Follow the CSRF token validation and error-response pattern already used in `src/middleware/csrf.ts`."*

   * *Subscription Agent Example:* *"Reuse the idempotency-key helper in `src/billing/idempotency.ts` so webhook retries never double-credit subscription seats."*

4. **Break Large Tasks Into Steps:** Build incrementally and verify each layer before moving on.

   * *Website Auth Example:* First add password/token validation helpers and unit tests; second wire the login/refresh endpoints; third integrate UI error states and run auth integration tests.

   * *Subscription Agent Example:* First implement subscription entitlement lookup and unit tests; second add pre-run quota enforcement in the agent runner; third add usage logging and run billing tests.

5. **Provide Validation Instructions:** Always tell the agent how to prove its change works.

   * *Website Auth Example:* *"Run the auth unit and integration test suite and verify both valid login and expired-token rejection pass."*

   * *Subscription Agent Example:* *"Run the subscription entitlement tests and verify a trial user over quota is blocked while an active subscriber proceeds."*

## 2. OpenCode Agents: Built-Ins, Custom Profiles & Configuration

An **agent** in OpenCode is a named assistant profile combining a **system prompt**, **model preference (and optional `#variant`)**, **permission rules**, **execution mode**, and **UI metadata**.

### Built-In Agents in OpenCode

* **Primary Agents (Session-Level):**

  * `build` *(primary)*: Default coding agent with broad file/tool access; reading sensitive environment files (such as `.env`) prompts for approval by default.

  * `plan` *(primary)*: Explores and plans changes without modifying normal project files (may write OpenCode plan files when asked; shell commands remain subject to permissions).

* **Subagent Profiles (Child Sessions):**

  * `general` *(subagent)*: Handles broader research and multi-step work with wide tool access, but cannot spawn further subagents.

  * `explore` *(subagent)*: Read-only research agent for searching and reading code or web sources without editing files.

* **Hidden Maintenance Agents:** Internal compaction, title, and summary agents run automatically and are not selected directly.

### Agent Modes (`primary`, `subagent`, `all`)

* `primary`: Runs as the main session agent (default for newly created custom agents).

* `subagent`: Runs in an isolated child session with fresh context, invoked via subagent delegation; reports back to the parent when idle and after subsequent rounds.

* `all`: Eligible to act either as a primary agent or as a subagent.

### Step-by-Step Guide: How to Create, Configure & Use Subagents in Detail

Subagents exist to isolate specialized tasks—such as read-only security audits, database/billing verification, or parallel code exploration—inside a **fresh child context window** with its own permissions and optional model choice, without cluttering the primary agent's context.

#### Step 1: Choose Where to Store the Subagent

* **Project-level (shared with your team in Git):**
  Create Markdown files inside `.opencode/agents/` in your repository root:

  ```
  .opencode/agents/<agent-name>.md
  
  ```

  * Nested directories automatically become part of the subagent ID:
    `.opencode/agents/security/auth-reviewer.md` -> agent ID `security/auth-reviewer`

  * To override the path-derived ID, add an explicit `name: custom-id` field in the YAML frontmatter.

* **Global-level (available across all your personal repositories):**
  Create Markdown files inside your global config folder:

  ```
  ~/.config/opencode/agents/<agent-name>.md
  
  ```

#### Step 2: Write the Subagent Definition (Frontmatter + System Prompt Body)

Every Markdown subagent file has two parts:

1. **YAML Frontmatter (`--- ... ---`):** Configures `description`, `mode: subagent`, optional `model`, `steps`, `color`, `hidden`, and `permissions`.

   * **`description` is critical for subagents:** OpenCode shows `description` to the primary model so it knows *when* and *why* to launch that subagent.

   * **`mode: subagent`:** Restricts the agent to child-session execution only (it will not appear as a primary top-level session agent).

   * **`model`:** Optional `provider/model#variant` override (if omitted, the subagent inherits the parent session's selected model).

2. **Markdown Body:** Becomes the subagent's `system` prompt (project instructions like `AGENTS.md`, skills, and references are still appended automatically).

##### Example A: Website Auth Security Reviewer Subagent

File: `.opencode/agents/security/auth-reviewer.md`

```
---
description: Audits website authentication, session cookies, JWT validation, and OAuth callbacks for security flaws without modifying files
mode: subagent
model: anthropic/claude-sonnet-5-5#high
steps: 10
color: "#e63946"
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: shell
    resource: "*"
    effect: deny
  - action: read
    resource: "**/.env*"
    effect: deny
---
You are a read-only authentication security reviewer.
Inspect login flows, password reset handlers, session/cookie flags (`HttpOnly`, `Secure`, `SameSite`), token expiration, and CSRF checks.
Report findings ordered from highest to lowest severity with exact file paths, line numbers, exploit scenarios, and concrete fixes.
Never edit files or run shell commands.

```

##### Example B: Subscription Billing & Quota Auditor Subagent

File: `.opencode/agents/billing/quota-auditor.md`

```
---
description: Verifies subscription plan states, entitlement checks, webhook idempotency, and credit deduction edge cases in read-only mode
mode: subagent
steps: 8
color: "#2a9d8f"
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: shell
    resource: "*"
    effect: deny
---
You are a subscription and billing logic auditor.
Trace how user subscription tiers (`trial`, `active`, `past_due`, `canceled`), grace periods, and webhook retries affect agent execution quotas.
Verify that failed or retried events cannot double-credit or bypass entitlement gates.
Return a concise checklist of passed invariants and any edge-case gaps with file and line references.

```

#### Step 3: (Optional) Define or Override Subagents in `opencode.jsonc`

Instead of (or in addition to) Markdown files, you can define or refine subagents under `"agents"` in `opencode.jsonc`. If both exist with the same ID, config layers merge in load order (later scalars override earlier ones, and `permissions` rules append).

```
{
  "$schema": "https://opencode.ai/config.json",
  "agents": {
    "billing/quota-auditor": {
      "description": "Verifies subscription plan states, entitlement checks, and webhook idempotency",
      "mode": "subagent",
      "model": {
        "providerID": "anthropic",
        "model": "claude-sonnet-5-5",
        "variant": "high"
      },
      "permissions": [
        { "action": "edit", "resource": "*", "effect": "deny" },
        { "action": "shell", "resource": "*", "effect": "deny" }
      ]
    }
  }
}

```

#### Step 4: Control Which Subagents a Primary Agent Is Allowed to Launch

A parent agent's `subagent` permission rules control **which child subagents it may spawn**, while each child subagent enforces **its own configured permissions** once launched.

```
{
  "$schema": "https://opencode.ai/config.json",
  "default_agent": "subscription-builder",
  "agents": {
    "subscription-builder": {
      "description": "Implements website auth and subscription agent workflows safely",
      "mode": "primary",
      "color": "#4f8ef7",
      "steps": 15,
      "system": "Build deterministic auth and subscription features. Delegate security and billing checks to specialized subagents before finishing.",
      "permissions": [
        // Deny all subagents by default, then allow only approved ones
        { "action": "subagent", "resource": "*", "effect": "deny" },
        { "action": "subagent", "resource": "security/auth-reviewer", "effect": "allow" },
        { "action": "subagent", "resource": "billing/quota-auditor", "effect": "allow" },
        { "action": "shell", "resource": "git push *", "effect": "ask" }
      ]
    }
  }
}

```

#### Step 5: Reload & Invoke Your Subagents in a Session

1. **Reload configuration (if OpenCode is already open):**
   Run `/reload` inside the TUI so newly created `.opencode/agents/*.md` files are registered immediately.

2. **Invoke explicitly by ID in your prompt:**

   * *Website Auth Example:*

     > *"Implement refresh token rotation in `src/auth/tokens.ts`, then launch the `security/auth-reviewer` subagent to audit all files in `src/auth/` before running tests."*

   * *Subscription Agent Example:*

     > *"Add pre-run quota checks in `src/billing/guard.ts`, and use the `billing/quota-auditor` subagent to verify canceled and past-due subscription edge cases."*

3. **Run multiple subagents in parallel for independent checks:**

   > *"Run `security/auth-reviewer` on `src/auth/` and `billing/quota-auditor` on `src/billing/` in parallel, then summarize both reports."*

4. **How Execution & Reporting Work:**

   * Each subagent runs in its own isolated background child session with fresh context (up to its configured `steps` limit, after which OpenCode removes tools and asks it to summarize).

   * When a subagent finishes and goes idle, it sends its structured findings back to the parent session so your primary agent can fix any reported issues.

### Key Agent Options & Merging Rules

* **Merging:** Configuration layers merge in order—later scalar values replace earlier ones, request maps merge by key, and `permissions` rules append (last matching rule wins). Global permissions apply before agent-specific rules.

* **Path expansion:** For `read`, `edit`, and `external_directory` resources, `~` and `$HOME` expand; `shell` resources match raw command strings without expansion.

* **Visibility vs. security:** `hidden: true` hides an agent from normal listings/discovery, while `disabled: true` disables it at that config load point. Always use `permissions` to enforce actual access restrictions.

* **V2 fields:** Use V2 fields (`permissions`, `steps`, `disabled`, `hidden`, `color`, `mode`, `model`, `system`, `description`, `request`) rather than deprecated V1 names (`permission`, `maxSteps`, `disable`, `prompt`, `temperature`, `top_p`, `tools`).

## 3. Controlling Execution: Planning, Steering, Queueing, Canceling & TUI Shortcuts

### Planning Before Implementing (`Plan` vs. `Build`)

* **Why:** Jumping straight into edits on ambiguous or multi-file features often produces mismatched assumptions or unnecessary churn.

* **How:** Switch to `Plan` mode (via `Shift + Tab`) when exploring or clarifying requirements, or ask the agent to list unresolved questions and propose a plan before writing code. Once aligned, switch back to `Build` (`Shift + Tab`) to execute and run tests.

  * *Website Auth Example:* In `Plan` mode, have the agent map out session storage, refresh token rotation, and CSRF checks—and ask clarifying questions about whether sessions live in Redis or HTTP-only cookies—before editing auth routes.

  * *Subscription Agent Example:* In `Plan` mode, ask the agent to trace how webhook events, grace periods, and per-seat quotas interact before changing billing logic.

### Steering Mid-Run (`Enter` While Active)

* **Why:** When you spot a wrong assumption or remember an important requirement mid-task, **steering** lets you course-correct at the next step boundary without losing context or canceling the whole run (in default themes, unread steering messages appear with a grey left border).

* **How:** Type your adjustment while the agent is working and press `Enter`. It is picked up once active tool calls finish.

  * *Website Auth Example:* You ask the agent to add password reset endpoints; while it is working, you press `Enter` with: *"Steer: invalidate existing refresh tokens on password reset and return a generic 200 response for unknown emails."*

  * *Subscription Agent Example:* You ask the agent to implement plan upgrades; while it runs, you press `Enter` with: *"Steer: prorate mid-cycle upgrades and record the subscription event idempotently."*

### Queueing Follow-Ups (`Ctrl + X` then `Enter`)

* **Why:** **Queueing** holds a follow-up prompt (marked `queued`) until the current task finishes completely, preventing it from interrupting or muddying in-flight work.

* **How:** Type the follow-up message and press `Ctrl + X` followed by `Enter`.

  * *Website Auth Example:* While the agent implements JWT/session refresh tests, queue (`Ctrl + X`, then `Enter`): *"After the auth tests pass, format the touched files and summarize any security edge cases."*

  * *Subscription Agent Example:* While the agent adds subscription quota checks, queue (`Ctrl + X`, then `Enter`): *"Once implemented, run the billing test suite and check for unhandled webhook states."*

### Canceling & Cancel Conditions (`Esc` Twice)

* **Why:** Stopping a runaway or off-track loop early saves tokens, time, and context pollution. Canceling preserves conversation history and keeps changes already written to disk.

* **How:** Press `Esc` twice to stop an active run, then send a corrective prompt. You can also embed a **cancel condition** up front (e.g., *"If the auth middleware or billing schema is unclear, stop and ask me before editing files"*).

### Essential OpenCode TUI & Prompt Box Shortcuts

| Shortcut / Input | Action | Practical Detail & Example | 
| ----- | ----- | ----- | 
| `@<filename>` | Attach / inline file context | Type `@` and pick a file (e.g., `Review session handling in @src/auth/session.ts`) so context is loaded directly instead of spending an extra search/read step. | 
| `Enter` | Send prompt / **Steer** | Sends a new prompt when idle, or sends a **steering** message at the next step boundary while running. | 
| `Ctrl + X`, then `Enter` | **Queue** follow-up prompt | Queues a message (shown as `queued`) to run *after* the current task finishes. | 
| `Shift + Enter` (or `Ctrl + Enter` / `Ctrl + J`) | Insert newline | Adds line breaks inside multi-line prompts without sending. | 
| `Up` / `Down` | Recall prompt history | `Up` (at start of input) steps backward through past prompts; `Down` (at end) moves forward. | 
| `Ctrl + C` | Clear input / Exit | Clears non-empty prompt text first; exits OpenCode when the input box is already empty. | 
| `Ctrl + X`, then `E` | Edit in external editor | Opens draft in `$VISUAL` (or `$EDITOR`); saves and loads back into OpenCode when the editor closes (use flags like `--wait` for GUI editors). | 
| `!<command>` | Shell mode (from empty prompt) | Runs a quick non-interactive command directly in the session (e.g., `!git status --short`); press `Esc` to cancel without running. | 
| Mouse text selection | Copy to clipboard | Selecting text in the TUI copies it automatically and shows a clipboard confirmation toast; long pastes collapse to a compact label while passing full text. | 

## 4. Voice Workflows: Speech-to-Text (STT) & Text-to-Speech (TTS)

### Speech-to-Text (STT) for Brain-Dumping Context

* **Why Use STT:** Speaking messy, high-context "brain dumps" is often faster and richer than typing short, under-specified prompts. Agents handle conversational fillers and self-corrections (like *"actually, check the token expiry helper instead"*) well when paired with concrete technical details.

* **How to Use It:** Dedicated machine-wide dictation tools (such as **Handy** across Linux/macOS/Windows, or **Hex** on Apple Silicon) can run **local models** so audio never leaves your device, pasting transcribed text directly into whichever input field is focused—including OpenCode's prompt box. Always glance over the transcript before sending in case a technical term or identifier was misheard.

  * *Website Auth Example:* Dictate constraints, token lifetimes, cookie flags, and edge cases out loud in one pass, then verify identifiers like `refreshToken` or `auth_session` before hitting send.

  * *Subscription Agent Example:* Dictate the exact subscription states (`active`, `past_due`, `canceled`), webhook ordering assumptions, and quota rules out loud before letting the agent touch code.

### Text-to-Speech (TTS) for Listening & Accessibility

* **Why Use TTS:** Listening to summaries, explanations, or reviews hands-free helps while stepping away from the screen, reviewing dense prose, or supporting accessibility needs. Because TTS engines read text aloud, prompts for spoken output should avoid unpronounceable raw punctuation/symbols (such as raw ellipses `...`, dense LaTeX markup, or unformatted symbol soup) unless explicitly formatted for speech.

* **How to Add TTS in Your Workflow & Apps:**

  1. **OS / Desktop & Terminal TTS (Quick Local Listening):**

     * Use built-in OS speech synthesis or lightweight CLI/desktop TTS tools to read saved Markdown summaries or clipboard text aloud without building a full app.

     * *Practical tip:* Have your agent write a clean, spoken-friendly summary (e.g., full sentences, spelled-out symbols/numbers, no raw code blocks or `...`) to a file or stdout, then pipe or pass that text to your TTS tool.

  2. **Provider Audio / Speech APIs (Custom Apps & Agents):**

     * **OpenAI Audio / Speech APIs:** Generate spoken audio from model text using OpenAI's text-to-speech / audio endpoints, choosing a voice and output audio format suitable for your client or streaming player.

     * **Gemini / Multimodal & Live Audio Workflows:** Use Gemini multimodal / audio capabilities when building voice-enabled assistants or conversational audio experiences.

     * **Anthropic / Claude with TTS:** Claude generates text/Markdown responses, which you pass to a dedicated TTS engine or voice layer—and when responses will be read by a TTS engine, explicitly instruct the model to write TTS-friendly prose (avoiding ellipses or symbols that TTS engines struggle to pronounce).

  3. **Application Architecture Pattern for TTS:**

     * Keep **reasoning/generation** separate from **speech rendering**: generate the structured or concise text response first, normalize/clean any markdown or math/code symbols for speech if needed, synthesize audio via your TTS engine/API, and stream or cache audio cleanly.

     * *Website Auth Example:* An onboarding or security-help assistant generates a clear spoken walkthrough of MFA/passkey setup steps and converts that text to speech for an accessible audio guide.

     * *Subscription Agent Example:* A voice-enabled support or billing agent summarizes a user's current subscription plan, renewal date, and remaining agent credits in plain, natural sentences and plays it back via TTS.

## 5. Prompt Engineering Guide: OpenAI, Anthropic & Google Strategies

While exact APIs and model capabilities evolve, **OpenAI**, **Anthropic**, and **Google** converge on several core engineering practices—alongside distinct strengths and nuances.

### Shared Foundations Across All Three Providers

* **Clear, Direct Instructions & Explicit Constraints:** State exact goals, boundaries, edge cases, and output formats rather than vague wishes or all-caps hype.

* **Structured Delimiters (Markdown & XML Tags):** Use clear headings, lists, or XML tags (such as `<instructions>`, `<context>`, `<examples>`, `<task>`) to separate rules, reference data, and user input cleanly.

* **Few-Shot Examples:** Provide a small set of diverse, consistently formatted input/output examples to lock in tone, classification rules, or schema behavior without overfitting.

* **Context Ordering & Grounding:** Place large reference documents or codebase context before your question/task, anchor transitions clearly, and instruct the model to rely on provided context rather than guessing.

* **Evaluation & Versioning:** Keep prompts versioned in code, pin model versions/snapshots when consistency matters, and test changes against real examples/evaluations.

### Provider-Specific Guidance & Examples

#### A. OpenAI Prompting Highlights

* **Message Authority (`developer` vs. `user` vs. `assistant` & `instructions`):** Use `instructions` for turn-specific guidance and the first `developer` message for persistent rules/business logic. `developer` instructions take priority over `user` inputs (like a function definition vs. arguments).

* **Prompt Caching & Context Window:** Put reusable instructions, examples, and shared prefixes early so prefixes stay cache-friendly, lowering cost and latency; size inputs to fit the model's context window.

* **Reasoning Models vs. GPT Models:** Reasoning models excel with high-level goals and multi-step problem framing (like a senior problem-solver), whereas fast/general GPT models often benefit from more explicit step-by-step instructions and clear output schemas.

  * *Website Auth Example (`developer` + `user`):* Put non-negotiable rules in `developer` (*"Never log raw passwords, session tokens, or HMAC secrets; always validate token signature and expiration before issuing new tokens"*) and pass the specific endpoint/diff in `user`.

  * *Subscription Agent Example (`developer` + `user`):* Put billing invariants in `developer` (*"Verify active entitlement before executing billable agent steps; never mutate balances outside transactional helpers"*) and pass the user/plan scenario in `user`.

#### B. Anthropic (Claude) Prompting Highlights

* **Give Context for *Why*:** Explaining the reason behind a constraint (such as why a format or safety check is required) helps the model generalize accurately across edge cases.

* **Action & Tool Calibration:** Be explicit when you want edits made rather than merely suggested. Tune proactivity, parallel tool calling, and subagent usage deliberately—avoid aggressive over-prompting when a model already triggers tools proactively, and specify when subagents should vs. shouldn't be used.

* **Thinking, Effort & Append-Only History:** On newer Claude models supporting adaptive thinking and `effort`, tune effort to task complexity, leave sufficient `max_tokens` for thinking plus output, and keep multi-turn history append-only (preserving returned thinking blocks intact rather than mutating past turns in place).

* **Safety, Reversibility & Over-Engineering Guardrails:** Instruct agents to ask before irreversible or high-impact actions (like force-pushing, dropping data, or sending external messages/payments) and keep edits scoped to what was requested without inventing unrequested abstractions.

  * *Website Auth Example:* Instruct the agent to check reversibility before touching auth middleware or migrations, avoid inventing extra auth frameworks when standard session/JWT helpers exist, and verify tests after editing.

  * *Subscription Agent Example:* Require explicit human/system approval before any real payment release or external notification, keep billing changes minimal and scoped, and verify idempotency edge cases.

#### C. Google (Gemini) Prompting Highlights

* **Input Types & Completion Patterns:** Tailor prompts cleanly to the input type—question, task, entity classification, or completion/prefix continuation—and keep few-shot examples consistent in formatting without overloading too many examples.

* **Grounding & Built-In Tools:** Enable grounding/search for up-to-date or external facts and code execution for exact calculations or counting so the model doesn't guess arithmetic or current dates.

* **Parameters & Iteration:** Adjust generation settings (such as max output tokens or sampling parameters where supported by your specific model version) deliberately, and iterate systematically by refining phrasing, task framing, or section ordering.

* **Agentic Workflow Dimensions:** Steer complex agents across reasoning/strategy (logical decomposition, diagnosis, thoroughness), execution/reliability (adaptability, persistence/recovery, risk assessment), and interaction/output (ambiguity handling, verbosity, precision).

  * *Website Auth Example:* Structure `<role>`, `<constraints>`, `<context>`, and `<task>` blocks so the model distinguishes auth spec/code context from the exact vulnerability or endpoint task.

  * *Subscription Agent Example:* Define clear risk rules separating read-only subscription lookups from state-changing plan/credit updates, and require verification after each step.
