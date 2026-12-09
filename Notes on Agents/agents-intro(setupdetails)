# AI Coding Agents & OpenCode: Comprehensive Study Notes

---

## 1. Understanding AI Coding Tools & Agents

Not all AI coding tools serve the same purpose. Modern AI-assisted software development falls into three distinct categories:

1. **Chat:** Conversational interfaces (in a browser or editor sidebar) used to explain concepts, brainstorm, and answer questions. It cannot directly interact with your local filesystem or terminal.
2. **Autocomplete:** Editor-specific inline suggestions (e.g., pressing `Tab` to complete a function or line of code). Focused on typing ergonomics and speed.
3. **Agents:** Autonomous AI systems running inside an **agent harness**. While you interact with them conversationally, on each turn they can execute shell commands, read/write files, run test suites, and use local developer tools to validate their own work across an entire workflow.

### Agent-Friendly Codebases (The Unix Philosophy)
Coding agents thrive in projects aligned with the **Unix philosophy**: small, modular tools that do one thing well using text input and text output. Because LLMs process text rather than raw binary, well-structured repositories dramatically improve agent accuracy.

* **Characteristics of Agent-Friendly Projects:**
  * Robust automated test suites (allows the agent to self-verify).
  * Strictly enforced formatting, linting, and static type checking (e.g., `ruff`, `ty`, `pytest`).
  * Clear, consistent naming conventions and clean architecture.
* **The Danger of "Vibe-Coding" (Agent-Hostile Projects):**
  * Allowing unreviewed, poorly structured AI code ("slop") into a repository degrades architecture. Agents mimic existing codebase patterns—once bad patterns exist, the agent will proliferate them until the project becomes unmaintainable.

---

## 2. Installing & Connecting OpenCode

**OpenCode** is an open-source, terminal-first, provider-agnostic AI coding agent designed for high-efficiency developer UX.

### Installation Steps
1. **Install OpenCode V2:**
   ```bash
   curl -fsSL https://opencode.ai/v2/install | bash
   ```
2. **Verify Installation:**
   Restart your terminal and confirm the version:
   ```bash
   opencode --version
   ```
3. **Launch OpenCode:**
   Navigate to the root directory of any project and start the interactive session:
   ```bash
   cd /path/to/your/project
   opencode
   ```

### Connecting to Providers & Selecting Models
OpenCode separates the agent harness from the underlying AI provider, allowing you to connect to **OpenCode Console** (which hosts free and paid models) or bring your own API keys/subscriptions (Anthropic, OpenAI, Google, etc.).

* **Authenticate / Connect a Provider:**
  Inside an active OpenCode session, run:
  ```text
  /connect
  ```
  Follow the prompts to authenticate with OpenCode Console or enter credentials for third-party providers.
* **Switch Models Interactively:**
  Run the slash command inside a session to search and select from available models:
  ```text
  /models
  ```
* **List All Available Models via CLI:**
  ```bash
  opencode models
  ```
  *(Outputs entries in `<provider_id>/<model_id>` format, such as `opencode/deepseek-v4.1-flash-free`.)*

---

## 3. Configuration Files & Practical Use Cases

OpenCode uses two main configuration files to separate **agent behavior** from **UI preferences**, as well as **team-wide project rules** from **personal settings**.

### A. Agent Runtime Config (`opencode.jsonc`)
Supports **JSONC** (JSON with comments and trailing commas) and includes a `$schema` property for editor autocomplete and validation.

* **Global Config (`~/.config/opencode/opencode.jsonc`):** Stores personal defaults, API keys, and global preferences. Should **not** be committed to git.
* **Project Config (`./opencode.jsonc` in repo root):** Stores shared team settings (default model, permission guardrails, MCP servers). Designed to be **committed to version control**. Project settings override matching global settings while merging unrelated ones.
* **Hot Reloading:** OpenCode automatically watches `opencode.jsonc` and applies changes on save. You can also force a reload manually inside a session using `/reload`.

#### Sample Project `opencode.jsonc` & Use Cases

```jsonc
{
  "$schema": "https://opencode.ai/config.json",

  // Use Case 1: Standardize the default model for everyone on the team
  "model": "opencode/deepseek-v4.1-flash-free",

  // Use Case 2: Permission Guardrails (Prevent accidental destructive commands)
  "permissions": [
    {
      "action": "shell",
      "resource": "git push *",
      "effect": "ask" // Prompts user for approval before pushing code
    },
    {
      "action": "shell",
      "resource": "rm -rf *",
      "effect": "deny" // Completely blocks dangerous deletion commands
    }
  ],

  // Use Case 3: Safe Credential Substitution (Never hardcode secrets in repo)
  "providers": {
    "anthropic": {
      "settings": {
        "apiKey": "{env:ANTHROPIC_API_KEY}" // Reads from environment variable
      }
    },
    "openai": {
      "settings": {
        "apiKey": "{file:~/.secrets/openai-key}" // Reads from a local secret file
      }
    }
  },

  // Use Case 4: Custom Model Variants (Reasoning & Verbosity Presets)
  "providers": {
    "openai": {
      "models": {
        "gpt-5": {
          "variants": [
            {
              "id": "deep-think",
              "settings": {
                "reasoningEffort": "high",
                "textVerbosity": "high"
              }
            },
            {
              "id": "quick-fix",
              "settings": {
                "reasoningEffort": "low"
              }
            }
          ]
        }
      }
    }
  }
}
```

### B. CLI & TUI Preferences (`cli.json`)
Located at `~/.config/openencode/cli.json`, this file stores visual and ergonomic settings for your terminal interface (often updated automatically via `/settings`).

```json
{
  "theme": {
    "name": "tokyonight",
    "mode": "system"
  },
  "scroll": {
    "speed": 2,
    "acceleration": true
  },
  "diffs": {
    "view": "auto",
    "wrap": "word"
  }
}
```

---

## 4. Local Architecture: Client & Background Server

A core architectural feature of OpenCode is that **the agent is not tied to a single terminal window**. Instead, it uses a decoupled **Client–Server Architecture** on your machine:

```text
+-------------------------------------------------------------------+
|                        YOUR LOCAL MACHINE                         |
|                                                                   |
|   [ TUI Client ]        [ Web Browser UI ]     [ Desktop App ]    |
|    (`opencode`)          (`opencode pair`)       (Native GUI)     |
|         \                       |                     /           |
|          +----------------------+--------------------+            |
|                                 |                                 |
|                                 v                                 |
|               +-----------------------------------+               |
|               |   OpenCode Background Service     |               |
|               |  (Agent Runtime, State & Tools)   |               |
|               +-----------------------------------+               |
|                 |               |               |                 |
|                 v               v               v                 |
|           [ Filesystem ]  [ Shell/CLI ]  [ LLM Providers ]        |
+-------------------------------------------------------------------+
```

### How It Works Under the Hood
1. **The Background Service (The Engine):**
   * Runs lightweight in the background on your machine.
   * Manages active conversations ("sessions"), file read/write operations, tool execution, permissions, and communication with AI model APIs.
   * Because it stays running in the background, launching a new client session is near-instant, and multiple clients can view and interact with the exact same live session simultaneously.
   * **Service Management Commands:**
     * `opencode service stop` — Stops the background server.
     * `opencode service restart` — Restarts the background service.
     * `opencode service set port <port>` — Changes the default listening port (useful in WSL 2 or port-conflict environments).
2. **The Clients (The Views):**
   * Lightweight interfaces that connect to the background service, render diffs/chat history, and send user prompts.

---

## 5. Interfaces & Modes of Operation

OpenCode provides four distinct ways to interact with the agent depending on your workflow:

| Interface / Mode | Launch Command | Best Use Cases | Tradeoffs |
| :--- | :--- | :--- | :--- |
| **TUI (Terminal UI)** | `opencode` | Daily coding, fast keyboard-driven workflows, SSH sessions. | Less ideal for reviewing massive visual diffs or pasting images. |
| **Headless CLI (`run`)** | `opencode run "<prompt>"` | Shell scripts, CI/CD pipelines, one-off queries, automated code reviews. | Non-interactive; any permission rule set to `"ask"` is automatically rejected. |
| **Web UI** | `opencode pair` | Comfortable browser-based diff reviews, mobile/tablet access. | Browser sandbox cannot access native OS file pickers directly. |
| **Desktop App** | Native OS App | Drag-and-drop files, pasting screenshots from clipboard, one-click IDE handoff (VS Code, Cursor, Zed). | Does not run in a terminal or on mobile devices. |

### Practical Examples of Headless Automation (`opencode run`)
In `opencode run`, **assistant responses go to `stdout`** while **tool progress/logs go to `stderr`**, making it ideal for Unix pipes and scripting:

* **Generate Documentation into a File:**
  ```bash
  opencode run "Analyze the codebase architecture and write a summary" > ARCHITECTURE.md
  ```
* **Adversarial Second-Opinion Review (Multi-Model Workflow):**
  After writing a feature with one model, run a second model headlessly to audit the changes:
  ```bash
  opencode run --model "anthropic/claude-opus-5-5" "Review git diff for edge cases and security bugs"
  ```
* **Continue a Headless Session:**
  ```bash
  opencode run --continue "Fix the second issue you mentioned in the review"
  ```
* **Structured JSON Output for Scripts:**
  ```bash
  opencode run --format json "List all TODO comments in src/"
  ```

---

## 6. Remote Sessions: Mobile & Remote Servers

Because OpenCode separates the client UI from the agent server, you can run heavy compute/file operations on one machine while controlling it from anywhere.

### A. Mobile Coding via OpenTunnel (`opencode pair --remote`)
Allows you to monitor and prompt an agent running on your workstation directly from your smartphone while away from your desk.

1. **Architecture:**
   * Agent + codebase remain on your local computer.
   * Web UI runs in your phone's browser.
   * Both connect via an end-to-end encrypted **OpenTunnel** relay (which can also be self-hosted).
2. **Workflow:**
   * Start remote pairing on your machine:
     ```bash
     opencode pair --remote
     ```
   * Scan the generated QR code (or open the `https://...opentunnel.xyz/auth/connect/...` URL) on your phone.
   * Your phone mirrors your terminal session in real time—you can check if tests finished and send follow-up prompts seamlessly.
   * Disable remote pairing when finished:
     ```bash
     opencode service set remote false
     ```

### B. Dedicated Remote Server (`opencode serve`)
You can run OpenCode on a cloud VM, home server, or Raspberry Pi so that file edits and shell commands execute directly in that remote environment.

1. **Start the Server on the Remote Host (via SSH):**
   ```bash
   OPENCODE_PASSWORD="your-strong-password" opencode serve --hostname 0.0.0.0 --port 4096
   ```
2. **Connect from Your Local Machine:**
   ```bash
   OPENCODE_PASSWORD="your-strong-password" opencode --server http://<remote-hostname>:4096
   ```
   > **Security Note:** A password authenticates access, but standard HTTP traffic is unencrypted. Always wrap remote server connections inside an encrypted network tunnel such as **Tailscale** or **SSH port forwarding**.

*(Note: OpenCode also supports the **Agent Client Protocol (ACP)**, allowing external harnesses like OpenClaw to connect OpenCode to team chat platforms like Discord or Slack for read-only operational queries.)*

---

## 7. Models, Reasoning, & Cost Effectiveness

Understanding the distinction between **Providers**, **Models**, **Weights**, and **Token Economics** prevents unnecessary spending and improves coding speed.

### Provider vs. Model
* **Model:** The specific neural network / LLM (e.g., `claude-sonnet-4-5`, `gpt-5`, `gemini-3.8-flash`). Determines **raw intelligence, speed, and capabilities**.
* **Provider:** The platform hosting and serving the model (e.g., Anthropic, OpenAI, Google, OpenCode Console). Determines **pricing, rate limits, latency, uptime, and data privacy policies**.
* In OpenCode, every selection is a `provider/model` pair (e.g., `anthropic/claude-sonnet-4-5` vs. `opencode/claude-sonnet-4-5`).

### Reasoning Models & Variants
* **Chain-of-Thought (Thinking Effort):** Models solve harder math, logic, and multi-file refactoring bugs when allocated a "thinking budget" to reason before outputting code.
* **Variants in OpenCode:** Named presets that adjust `reasoningEffort` and `textVerbosity` for a model.
  * Press **`Ctrl + T`** during a session to cycle through available thinking variants (e.g., `low`, `medium`, `high`).
  * Run **`/thinking`** to pick a variant from a menu.
* **Fast Mode:** Offered by providers like OpenAI and Anthropic to process tokens at higher speeds for a higher per-token price (ideal when using subscription quotas).

### Open-Weight & Self-Hosted Models
* **Model Weights:** The giant file of numerical parameters learned during training that encodes what the model knows.
* **Open-Weight Models** (e.g., `MiniMax-M3`, `Qwen3-Coder`): Weights are downloadable and runnable locally, though training data may remain proprietary.
* **Self-Hosting Tradeoffs:**
  * *Pros:* Complete privacy, full control, zero per-token API fees.
  * *Cons:* Requires substantial GPU **VRAM** (~2 GB per 1 billion parameters at 16-bit precision before quantization and context overhead).
* **Connecting a Local Inference Server (LM Studio, Ollama, `llama.cpp`):**
  ```jsonc
  {
    "$schema": "https://opencode.ai/config.json",
    "providers": {
      "lmstudio": {
        "settings": {
          "baseURL": "http://<gpu-host>:1234/v1"
        }
      }
    }
  }
  ```

### Input vs. Output Tokens & Pricing Models
* **Input Tokens:** Everything sent to the model (your prompt, conversation history, file contents, tool outputs). Cheaper per token and aggressively **cached**, but high in volume during coding sessions.
* **Output Tokens:** Everything the model generates (thinking tokens, explanations, file edits). Typically **4x to 5x more expensive** per token than input tokens.
* **Payment Strategies:**
  1. **Pay-Per-Token (API Keys):** Best for light/occasional usage, free/cheap models, or production apps.
  2. **Subscriptions (e.g., Claude Max, ChatGPT Pro, Gemini AI Ultra):** Fixed monthly fee with rate limits; saves significant money for heavy daily coding.

### Practical Rules for Cost Effectiveness
1. **Match the Model & Thinking Level to Task Complexity:**
   * *Complex architectural changes or tricky bugs:* Switch to a SOTA model (`/models`) and toggle `high` thinking (`Ctrl + T`).
   * *Simple boilerplate, renaming, or quick questions:* Use a fast, inexpensive model (`flash` / `haiku` / `luna`) with `low` or default thinking.
2. **Monitor the Context Sidebar:**
   * Keep an eye on OpenCode's right-hand **Context** panel (e.g., `147,529 tokens | 37% used | $5.56 spent`) to track context window saturation and estimated API spend. Start a fresh session when switching to an unrelated task so old conversation history doesn't inflate input token counts.
3. **Remember: You Pay for Tokens, Not Execution Time:**
   * Long-running shell commands (heavy test suites, slow database queries, network builds) do **not** burn LLM tokens while waiting—only the text output fed back into the model counts toward token usage.
