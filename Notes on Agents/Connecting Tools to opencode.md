# OpenCode & Agent Tools: Comprehensive Study Notes

## 1. What Tools Are & Why Agents Need Them

Without tools, a Large Language Model (LLM) only exchanges text—it can suggest commands, explain refactors, or describe fixes, but it cannot act on your system by itself.

**Tools** give an agent hands and eyes inside your environment. Functionally, a tool is a structured capability exposed by the **agent harness** (such as OpenCode) that the model can invoke during a turn:

1. **Harness Advertises Tools:** OpenCode tells the model which tools exist, what each one does, and the JSON schema of arguments it accepts.
2. **Model Emits a Structured Tool Call:** Instead of replying only in prose, the model outputs a structured request naming the tool and supplying its arguments.
3. **Harness Executes & Returns Results:** OpenCode validates permissions, runs the tool locally or remotely, and feeds the output back into the model's context so it can continue reasoning or complete the task.

### Example of a Structured Tool Call

```json
{
  "tool": "read",
  "args": {
    "path": "src/interpreter.py"
  }
}
```

Even when an agent edits files, runs test suites, or checks repository state autonomously, the underlying loop remains **text-in, structured tool call / text-out** orchestrated by the harness.

---

## 2. Built-In Tools vs. Specialized Tools

OpenCode ships with built-in tools ready out of the box for day-to-day software engineering:

* **Context Discovery:** `read`, `glob`, `grep`
* **File Modification:** `edit`, `write`, `patch`
* **Execution:** `shell`
* **Web Access:** `webfetch`, `websearch`
* **Interaction & Reusable Workflows:** `question` (displays a custom interactive selector UI), `skill` (loads reusable `SKILL.md` instructions)

### Why Specialized Tools Instead of Just `shell`?

Even though a shell command can run `cat`, `rg`, or `curl`, dedicated tools provide major practical advantages:

* **Cleaner Model Interface:** Typed parameters eliminate fragile shell quoting and escaping errors.
* **Tighter Permission & Safety Controls:** Rules can target specific actions and resources cleanly (for example, prompting before reading `.env` files or blocking `webfetch`).
* **Structured Output & Token Efficiency:**
  * `webfetch` converts HTML responses into clean Markdown (far more token-efficient than raw HTML) and enforces built-in timeouts and size limits.
  * `grep` wraps `ripgrep` under the hood while remaining permission-aware, workspace-aware, and formatted specifically for LLM consumption.
* **Shell Remains the Escape Hatch:** `shell` is still the essential fallback whenever you need to run custom CLI pipelines or commands for which no specialized tool exists.

---

## 3. Step-by-Step Guide: How to Create & Connect a New Custom Tool

Custom tools let you give OpenCode domain-specific actions—such as running project interpreters, querying internal databases, calling proprietary APIs, or wrapping complex build scripts—so the model doesn't reinvent ad-hoc commands on every turn.

Every custom tool in OpenCode is registered through a **TypeScript/JavaScript plugin**.

### Step 1: Choose Where Your Plugin Will Live

* **Project-Scoped Tools (`.opencode/plugins/`):**
  Placed inside the project repository. Committing `.opencode/plugins/` shares the custom tools with your entire team (while keeping `node_modules/` in `.gitignore`).
* **Global / Personal Tools (`~/.config/opencode/plugins/`):**
  Placed in your global OpenCode config directory so the tools are available across every project on your machine.

### Step 2: Install Bun & the `@opencode/plugin` Package

OpenCode executes TypeScript plugins natively (TypeScript is recommended so `Plugin.define()` provides full type checking and autocomplete).

1. **Ensure Bun is installed** (if not already available):
   ```bash
   curl -fsSL https://bun.com/install | bash
   ```
   Restart your terminal and confirm with `bun --version`.

2. **Install the OpenCode plugin dependency** inside your `.opencode/` folder (or `~/.config/opencode/` for global tools):
   ```bash
   mkdir -p .opencode/plugins
   cd .opencode
   bun add @opencode/plugin@2.0.3
   ```

3. **Ignore `node_modules/` in Git:**
   Add `node_modules/` (or `.opencode/node_modules/`) to your project's `.gitignore` so installed packages are not committed to version control.

### Step 3: Write the Plugin File & Register the Tool

Create a `.ts` file inside `.opencode/plugins/` (for example, `.opencode/plugins/my-tool.ts`) using `Plugin.define()` and `ctx.tool.transform()`:

```ts
import { Plugin } from "@opencode/plugin";

export default Plugin.define({
  // 1. Unique identifier for the plugin itself
  id: "my-org.my-custom-tool",

  // 2. Setup hook receives context (ctx) to register or transform tools
  setup: async (ctx) => {
    await ctx.tool.transform((tools) => {
      tools.add({
        // 3. Tool name exposed to the LLM (avoid colliding with built-in names)
        name: "my_tool",

        // 4. Clear description explaining when and how the model should call it
        description: "Describe what this tool does and what it returns.",

        // 5. JSON Schema defining the tool's input parameters
        input: {
          type: "object",
          properties: {
            target: {
              type: "string",
              description: "Input parameter description for the model.",
            },
          },
          required: ["target"],
          additionalProperties: false,
        },

        // 6. Set codemode: false so the model calls the tool directly
        options: { codemode: false },

        // 7. Execution handler that runs when the model invokes the tool
        execute: async (input, toolCtx) => {
          const { target } = input as { target: string };
          // Optional toolCtx provides sessionID, agent, messageID, and progress()
          return {
            content: `Processed target: ${target}`,
          };
        },
      });
    });
  },
});
```

#### Key Anatomy of a Tool Definition

* **`id`:** Uniquely identifies the plugin file to OpenCode.
* **`name`:** The normalized tool name advertised to the model. Give it a distinct name so it doesn't collide with built-in tools like `read`, `edit`, or `shell` unless you intentionally want to override one.
* **`description`:** Acts as the model's instruction manual for the tool—be specific about inputs, behavior, and output format.
* **`input`:** A JSON-compatible schema specifying `type`, `properties`, `required` fields, and `additionalProperties: false`.
* **`options: { codemode: false }`:** By default, OpenCode enables **Code Mode** (where the model writes JavaScript snippets that invoke tools inside an `execute` runner). Setting `codemode: false` makes the model call your tool directly via standard JSON tool calls.
* **`execute(input, toolCtx)`:** Runs your logic and returns `{ content: "..." }` as model-visible text (or structured JSON if you also declare an output schema).

### Step 4: Connect, Reload & Verify the Tool in OpenCode

1. **Automatic Discovery:** OpenCode automatically scans `.opencode/plugins/*.ts` (and `~/.config/opencode/plugins/*.ts`) on startup and watches for file changes.
2. **Reload an Active Session:** If OpenCode was already running while you created the plugin, run the slash command inside the chat interface to load it immediately:
   ```text
   /reload
   ```
3. **Configure Permissions (Optional):** Add a rule in `opencode.jsonc` under `permissions` if you want to explicitly `"allow"`, `"ask"`, or `"deny"` calls to your new tool name.
4. **Test the Connection:** Ask OpenCode to invoke the tool by name (e.g., *"Use `my_tool` on `example.txt`"*) and verify the tool call appears in the session trace.

---

## 4. Two Complete Custom Tool Examples

### Example 1: `run_slop` Tool (Executing a Project Interpreter & Returning JSON)

This tool gives the agent a dedicated interface to execute `.slop` files using `uv run --no-active sloperator.py <file>` from the project root and returns `stdout`, `stderr`, and `exitCode` as structured JSON.

**File:** `.opencode/plugins/run-slop.ts`

```ts
import { Plugin } from "@opencode/plugin";
import { spawnSync } from "node:child_process";
import path from "node:path";

export default Plugin.define({
  id: "local.run-slop-tool",
  setup: async (ctx) => {
    const projectRoot = ctx.worktree ?? process.cwd();

    await ctx.tool.transform((tools) => {
      tools.add({
        name: "run_slop",
        description:
          "Run a .slop program file using Sloperator via `uv run --no-active` and return stdout, stderr, and exitCode as JSON.",
        input: {
          type: "object",
          properties: {
            filePath: {
              type: "string",
              description: "Path to the .slop file relative to the project root or absolute.",
            },
          },
          required: ["filePath"],
          additionalProperties: false,
        },
        options: { codemode: false },
        execute: async (input) => {
          const { filePath } = input as { filePath: string };
          const resolvedPath = path.isAbsolute(filePath)
            ? filePath
            : path.resolve(projectRoot, filePath);

          const result = spawnSync(
            "uv",
            ["run", "--no-active", "sloperator.py", resolvedPath],
            {
              cwd: projectRoot,
              encoding: "utf-8",
            }
          );

          const output = {
            stdout: result.stdout ?? "",
            stderr: result.stderr ?? "",
            exitCode: result.status ?? 1,
          };

          return {
            content: JSON.stringify(output, null, 2),
          };
        },
      });
    });
  },
});
```

#### How `run_slop` Connects & Runs

* OpenCode automatically discovers `.opencode/plugins/run-slop.ts` and exposes `run_slop` to the model.
* Because `options: { codemode: false }` is set, the model calls `run_slop` directly with `{ "filePath": "examples/hello.slop" }`.
* `execute` runs `uv run --no-active sloperator.py ...` inside `projectRoot` and returns clean JSON with `stdout`, `stderr`, and `exitCode`.

---

### Example 2: `project_health` Tool (Read-Only Repository & Tooling Diagnostics)

This second example registers a read-only diagnostic tool that checks the current Git branch, working tree status, and local tooling versions (`uv`, `ruff`) without giving the model broad shell access.

**File:** `.opencode/plugins/project-health.ts`

```ts
import { Plugin } from "@opencode/plugin";
import { execFileSync } from "node:child_process";

function runCheck(command: string, args: string[], cwd: string): string {
  try {
    return execFileSync(command, args, {
      cwd,
      encoding: "utf-8",
      stdio: ["ignore", "pipe", "pipe"],
    }).trim();
  } catch (error) {
    const msg = error instanceof Error ? error.message : String(error);
    return `unavailable (${msg.split("\n")[0]})`;
  }
}

export default Plugin.define({
  id: "local.project-health-tool",
  setup: async (ctx) => {
    const projectRoot = ctx.worktree ?? process.cwd();

    await ctx.tool.transform((tools) => {
      tools.add({
        name: "project_health",
        description:
          "Inspect repository Git branch, working tree status, and availability of uv and ruff.",
        input: {
          type: "object",
          properties: {
            includeUntracked: {
              type: "boolean",
              description: "Include untracked files in the git status output.",
            },
          },
          required: [],
          additionalProperties: false,
        },
        options: { codemode: false },
        execute: async (input) => {
          const { includeUntracked = true } = (input ?? {}) as {
            includeUntracked?: boolean;
          };

          const branch = runCheck("git", ["rev-parse", "--abbrev-ref", "HEAD"], projectRoot);
          const statusArgs = includeUntracked
            ? ["status", "--short"]
            : ["status", "--short", "-uno"];
          const status = runCheck("git", statusArgs, projectRoot);
          const uvVersion = runCheck("uv", ["--version"], projectRoot);
          const ruffVersion = runCheck("uv", ["run", "--no-active", "ruff", "--version"], projectRoot);

          const report = [
            `Branch: ${branch}`,
            `uv: ${uvVersion}`,
            `ruff: ${ruffVersion}`,
            `Git Status:\n${status || "(clean working tree)"}`,
          ].join("\n");

          return { content: report };
        },
      });
    });
  },
});
```

#### How `project_health` Connects & Runs

* Placing `project-health.ts` alongside `run-slop.ts` inside `.opencode/plugins/` registers a second independent tool named `project_health`.
* The model can inspect environment health and uncommitted changes in a single structured call without crafting multi-command shell strings.

---

## 5. Tool Permissions (`opencode.jsonc`)

OpenCode controls whether tools run automatically, prompt for confirmation, or are blocked via the `permissions` array in `opencode.jsonc`.

### Rule Structure

Each rule specifies:

* **`action`:** The tool name or permission group (e.g., `shell`, `edit`, `webfetch`, `web*`, `subagent`, or a custom tool name like `run_slop`).
* **`resource`:** Target path, command pattern, URL, search query, or ID (supports wildcards like `*`).
* **`effect`:**
  * `"allow"` — Runs automatically without prompting.
  * `"ask"` — Prompts the user for approval before execution.
  * `"deny"` — Blocks execution completely.

### Evaluation Order (Last Matching Rule Wins)

Rules in `permissions` are evaluated sequentially from top to bottom, and **the last matching rule wins**. Always place broad default rules first and narrow exceptions afterward:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    // Broad defaults first
    { "action": "edit", "resource": "*", "effect": "allow" },
    { "action": "web*", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "*", "effect": "ask" },

    // Narrow exceptions after broad rules
    { "action": "shell", "resource": "git status*", "effect": "allow" },
    { "action": "run_slop", "resource": "*", "effect": "allow" },
    { "action": "project_health", "resource": "*", "effect": "allow" }
  ]
}
```

### Important Permission Behaviors

* **Grouped Actions:** `edit` governs `edit`, `write`, and `patch`; `shell` governs command execution; `subagent` governs child agents.
* **Default Protections:** Most read/edit actions default to `"allow"`, whereas reading `.env` files defaults to `"ask"` to protect sensitive secrets.
* **Custom Tool Trust:** Allowing a custom tool (such as `run_slop`) permits whatever internal logic that plugin executes—requiring approval for `shell` will not block an allowed custom tool from running its internal child process.
* **Headless Mode (`opencode run`):** Any action resolving to `"ask"` is automatically rejected in non-interactive `opencode run` sessions.

---

## 6. Sandboxing & Limiting Blast Radius

Granting approval prompts lets you review individual commands, but **approving a command does not isolate what that code can access on your machine**. **Sandboxing** runs OpenCode inside an isolated environment with restricted access to files, credentials, and networks so mistakes or untrusted scripts have a strictly limited blast radius.

### When to Use a Sandbox

* Running unfamiliar repositories or third-party dependency install scripts.
* Working near sensitive credentials, SSH keys, or production databases.
* Running autonomous agents with permissive `"allow"` rules so you don't have to babysit every prompt.

### Common Sandboxing Methods

1. **Docker Container / Docker Sandbox:** Mount only the specific project directory needed and omit sensitive host folders and environment secrets.
2. **Dedicated Virtual Machine (Local or Cloud):** Strong OS-level isolation for risky tasks or long-running autonomous workflows.
3. **Separate Dedicated Machine:** Physical isolation for high-security or always-on agent setups.

> **Security Tip:** Be deliberate about bind mounts and environment variables—if you mount a host directory with write permissions or pass cloud API tokens into a container, code inside the sandbox can still modify those mounted files or reach external services.
