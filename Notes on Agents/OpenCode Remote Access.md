# OpenCode Remote Access, OpenTunnel & ACP: Detailed Study Notes

## 1. Why Remote Access Works in OpenCode

OpenCode uses a **Client–Server Architecture** rather than locking all execution inside a single local terminal window.

* **The Background Server / Agent Runtime:** Runs on a host machine (your workstation, a cloud VM, a home server, or a Raspberry Pi). It holds session state, reads/writes files, runs shell commands, and talks to LLM providers.
* **The Client Interface:** Can run on a different device, editor, or screen (such as your phone's browser, an IDE, or a local terminal client) and connect over a network or protocol to send prompts, approve permissions, and inspect diffs or responses.

Because the UI and the execution engine are decoupled, you can keep your code and tools on one machine while controlling or monitoring sessions from anywhere.

---

## 2. Method 1: Mobile & Remote Browser Access via OpenTunnel (`opencode pair --remote`)

**OpenTunnel** lets you access a session running on your local computer from another device—most commonly your smartphone—without manually exposing local ports on your home router.

### How OpenTunnel Works

1. **Local Agent Execution:** OpenCode runs on your computer with access to your local repository, files, and dev tools.
2. **Mobile / Remote Web Client:** A browser interface on your phone acts as a client connected to that session.
3. **Encrypted Tunnel Relay:** Traffic passes through an **OpenTunnel** connection (which is **end-to-end encrypted** and can optionally be **self-hosted** on your own server if you want full infrastructure control).
4. **Session Mirroring:** Your terminal session and mobile view stay synchronized—if you start a session on your computer, you can open that same session on your phone, send follow-up prompts while away from your desk, and see the updates mirrored back.

### Step-by-Step Usage: OpenTunnel

1. **Start Remote Pairing in a Terminal:**

   ```bash
   opencode pair --remote
   ```

   *(Note: Establishing the tunnel connection can take a minute or two on first run.)*

2. **Connect from Your Phone:**
   * Scan the displayed QR code using your phone's camera or scanner (make sure QR scanning is enabled in your phone settings).
   * The link typically looks like: `https://...opentunnel.xyz/auth/connect/...`
   * If your phone displays a message saying an app was not found, copy the URL manually and open it in your phone's browser.

3. **Sync Across Devices:**
   * Start a session on your computer, then open that same session on your phone to send follow-up prompts or check results while AFK.

4. **Turn Off Remote Pairing When Done:**
   Disable remote pairing once you finish your remote session so your local instance isn't left open to remote pairing:

   ```bash
   opencode service set remote false
   ```

### Practical Tips & Caveats for Mobile / OpenTunnel Use

* **Keep momentum while AFK:** Great for checking test/build completion or sending the next prompt when stepping away from your desk, though typing complex code or reviewing large diffs is still faster at a full keyboard/monitor.
* **Security hygiene:** Treat tunnel links like active session access—disable remote pairing (`opencode service set remote false`) when you no longer need it.
* **Self-hosting option:** If your team or security policy requires owning the relay endpoint rather than using the default hosted tunnel, OpenTunnel can be self-hosted (with additional server setup).

---

## 3. Method 2: Running OpenCode on a Remote Machine (`opencode serve` & `--server`)

Instead of running the agent on your laptop and tunneling to it, you can run the OpenCode server directly on a **remote computer**—such as a cloud VM, a dedicated build box, a home server, or a Raspberry Pi—and connect your local client to it.

In this setup, **file access and shell commands execute on the remote host** using the permissions of the user running the server.

### Step-by-Step Usage: Remote Server

1. **SSH Into the Remote Machine:**
   Connect to your cloud VM, server, or Raspberry Pi via SSH.

2. **Start the OpenCode Server:**
   Set `OPENCODE_PASSWORD` and start the server bound to a hostname/interface and port (for example, port `4096`):

   ```bash
   OPENCODE_PASSWORD="your-strong-password" opencode serve --hostname 0.0.0.0 --port 4096
   ```

   * OpenCode prints the listening address when it starts.
   * Stop the server anytime with `Ctrl + C`.

3. **Connect from Your Local Machine:**
   From your local terminal, point `opencode` at the remote server using the same `OPENCODE_PASSWORD` and server URL:

   ```bash
   OPENCODE_PASSWORD="your-strong-password" opencode --server http://<hostname>:4096
   ```

   Replace `<hostname>` with the remote machine's hostname, IP address, or Tailscale/tunnel address, and `<password>` with your chosen password.

### Crucial Security Warning for Remote Servers

* **A password alone does NOT encrypt HTTP traffic:** Passing `OPENCODE_PASSWORD` authenticates your connection, but plain `http://` traffic can still be intercepted or exposed if sent over an unencrypted network.
* **Always encrypt the transport layer:** Use an encrypted overlay network or tunnel—such as **Tailscale** or an **SSH tunnel**—when connecting to a remote OpenCode server.

---

## 4. Method 3: Agent Client Protocol (ACP) & External Harnesses

### What Is ACP?

The **Agent Client Protocol (ACP)** is an open protocol that standardizes communication between **clients** (such as code editors, IDEs, custom orchestration harnesses, messaging bridges, or sandboxes) and **coding agents** (such as OpenCode).

Instead of every editor or harness building custom glue code for every coding agent—and every agent building custom UIs for every editor—ACP decouples them:

* **Decoupled Ecosystem:** Any ACP-compatible client can drive any ACP-compatible agent, and any ACP agent can plug into compatible clients without rewriting workflows.
* **Local vs. Remote Transports:**
  * **Local Subprocesses:** Clients launch an agent as a child process and exchange structured messages (JSON-RPC / newline-delimited JSON) over `stdin` and `stdout`.
  * **Remote / Sandboxed Agents:** Agents can also run inside separate machines, cloud VMs, containers, or HTTP/WebSocket bridges while still speaking ACP.
* **Rich Markdown & Tool Flow:** User-facing responses default to Markdown, while tool actions, permission requests, session lifecycle events, and streaming updates flow cleanly over the protocol.

*(Note: Unlike **MCP**—Model Context Protocol—which standardizes how an agent connects to external tools and data sources, **ACP** standardizes the **client-to-agent** boundary so editors, apps, or orchestrators can control a coding agent.)*

### Running OpenCode in ACP Mode

OpenCode includes a built-in ACP server mode via:

```bash
opencode acp
```

When launched via `opencode acp`:
* OpenCode communicates over `stdin`/`stdout` using the ACP specification.
* It reuses your existing OpenCode configuration—models/providers, MCP servers, `AGENTS.md` rules, custom tools/commands, formatters/linters, and permissions.
* A few terminal-specific TUI slash commands (such as `/undo` and `/redo`) may not apply inside external ACP clients.

### How to Connect Clients to ACP

#### A. Connect from an ACP-Compatible Editor or IDE
Configure your editor to launch the `opencode` binary with the `acp` argument:

* **Executable:** `opencode`
* **Arguments:** `acp`

Common client examples:
* **Zed (`~/.config/zed/settings.json`):** Add an `agent_servers` entry running `"opencode"` with `"args": ["acp"]`.
* **JetBrains IDEs (`acp.json`):** Add `OpenCode` under `agent_servers` with `"command": "/path/to/opencode"` and `"args": ["acp"]`.
* **Neovim (`Avante.nvim`):** Add an `"opencode"` entry under `acp_providers` with `command = "opencode"` and `args = { "acp" }`.

#### B. Connect Programmatically (Custom Harnesses, Bots & Sandboxes)
To drive OpenCode from your own application or orchestration harness (for example, connecting an agent to Discord/Slack via a harness like **OpenClaw**, or running inside a cloud sandbox):

1. **Spawn the ACP Process:** Start `opencode acp` (locally or inside a target container/VM) and attach to its `stdin` and `stdout` streams.
2. **Initialize the ACP Session:** Send the ACP `initialize` handshake and create a new session (`session/new`).
3. **Stream Prompts & Handle Permissions:** Send user prompts, stream back assistant text/reasoning chunks, and respond to permission callbacks (`requestPermission`) for file edits or shell commands.
4. **Clean Up:** Terminate the subprocess cleanly when the session ends so background processes do not linger.

#### C. Connect ACP Over a Remote Machine or Tunnel
Because `opencode acp` communicates over `stdio`, when your client lives on a different machine from the codebase:
* Run `opencode acp` inside the remote workspace/sandbox where the files and dev tools live, or
* Bridge the connection over **SSH**, **Tailscale**, or an HTTP/WebSocket ACP adapter so commands execute safely on the remote host.

*(Real-world example: Teams use harnesses like OpenClaw connected to OpenCode via ACP on a private cloud VM to run a read-only agent in Slack or Discord—allowing team members to ask operational questions like daily signups or lesson failure rates directly from chat.)*

---

## 5. Summary: Choosing the Right Remote Approach

| Approach | Where Code & Tools Run | Best For | Key Requirement / Caveat |
| :--- | :--- | :--- | :--- |
| **OpenTunnel (`opencode pair --remote`)** | Your local machine | Checking in or sending prompts from your phone while away from your computer. | Takes ~1–2 min to establish; turn off with `opencode service set remote false` when done. |
| **Remote Server (`opencode serve` + `--server`)** | Remote VM / server / Pi | Running full terminal/web sessions on a remote machine with remote host permissions. | Requires `OPENCODE_PASSWORD` **plus** transport encryption (Tailscale or SSH tunnel). |
| **ACP (`opencode acp`)** | Local subprocess, sandbox, or remote VM | Integrating OpenCode into IDEs (Zed, JetBrains, Neovim), custom scripts, or chat harnesses (Slack/Discord). | Communicates over `stdio` (or remote bridge); TUI-only slash commands may not apply. |
