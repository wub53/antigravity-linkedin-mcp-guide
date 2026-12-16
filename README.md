# Connect Google Antigravity to the Free LinkedIn MCP Server

A quick, step-by-step guide to:
1. **Download and install Google Antigravity** (if not already installed on your device).
2. **Connect Antigravity** to the free, open-source [`mcp-server-linkedin`](https://github.com/stickerdaniel/linkedin-mcp-server) MCP server — no paid LinkedIn APIs required.

---

## 1. Download & Install Google Antigravity

If you don't already have Antigravity installed:

1. Go to the official website: **[https://antigravity.google](https://antigravity.google)** (or `https://antigravity.google/download`).
2. Download the installer for your operating system:
   - **macOS** (Apple Silicon or Intel): Open the downloaded installer and drag **Antigravity** into your **Applications** folder.
   - **Windows**: Run the `.exe` setup wizard and follow the prompts.
   - **Linux**: Extract the `.tar.gz` archive and run `./Antigravity`.
3. Launch **Antigravity** and click **Sign In** to authenticate with your Google account.
4. Please make sure you have **Google AI Pro** subscription on your Google account for adequate token credits.

---

## 2. Install `uv` (Prerequisite)

The LinkedIn MCP server runs locally using `uvx` (included with [`uv`](https://docs.astral.sh/uv/getting-started/installation/)).

- **macOS / Linux:**
  ```bash
  curl -LsSf https://astral.sh/uv/install.sh | sh
  ```
- **Windows (PowerShell):**
  ```powershell
  powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
  ```

Verify it is installed and note its full path (useful for GUI apps):
```bash
which uvx
# Example on macOS: /Users/<your-username>/.local/bin/uvx
```

---

## 3. Connect Antigravity to the LinkedIn MCP Server

The free [`mcp-server-linkedin`](https://pypi.org/project/mcp-server-linkedin/) package runs locally on your machine using your own browser session (via Patchright Chromium).

### Option A: Using the Antigravity UI
Depending on which Antigravity surface you are using:

- **Antigravity App:**
  1. Click **Customizations** in the left navigation.
  2. Open the **Installed** tab and scroll down to the **MCP Servers** section.
  3. Add a server directly, or click **Copy Config File Path** in the section header to open `~/.gemini/config/mcp_config.json`.
- **Antigravity IDE:**
  1. Click the **`...`** (More Actions) menu at the top of the panel → **MCP Servers** → **Manage MCP Servers**.
  2. Click **View raw config** (opens `~/.gemini/config/mcp_config.json`).
- **Antigravity CLI (`agy`):**
  - Run `/mcp` inside the CLI prompt (or `agy mcp` in your terminal).

### Option B: Edit the Config File Directly (Works Everywhere)
Open (or create) one of these files:
- **Global (available in all workspaces):** `~/.gemini/config/mcp_config.json`
- **Project-local (only for one repo):** `.agents/mcp_config.json`

Add the `linkedin` entry under `mcpServers` (see [`mcp_config.example.json`](./mcp_config.example.json)):

```json
{
  "mcpServers": {
    "linkedin": {
      "command": "uvx",
      "args": ["mcp-server-linkedin@latest"],
      "env": {
        "UV_HTTP_TIMEOUT": "300"
      }
    }
  }
}
```

> **macOS / Linux Tip:** GUI apps sometimes don't inherit your shell `PATH`. If Antigravity fails to find `uvx`, replace `"uvx"` with the full path from `which uvx` (for example, `"/Users/<your-username>/.local/bin/uvx"`).

Save the file, then refresh MCP servers in Antigravity (or restart Antigravity).

---

## 4. Sign In to LinkedIn (First-Time Setup)

On first run, `mcp-server-linkedin` prepares a local Chromium browser cache under `~/.linkedin-mcp/patchright-browsers`.

You can either:
- **Sign in explicitly beforehand** in your terminal:
  ```bash
  uvx mcp-server-linkedin@latest --login
  ```
  A browser window will open — log in to your LinkedIn account and your session will be saved locally under `~/.linkedin-mcp/`.
- **Or** trigger any LinkedIn tool from Antigravity; if no local session is found, it will open a LinkedIn login window automatically.

> **Note:** Early tool calls may return a setup/authentication-in-progress message until the initial browser download and login finish.

---

## 5. Verify It Works

In Antigravity, start a chat and try a read-only prompt such as:
- *"Check my LinkedIn session status"*
- *"Read my LinkedIn profile"*

If everything is connected, Antigravity will invoke the `linkedin` MCP server tools (`get_session_status`, `get_my_profile`, `search_people`, `get_company_profile`, etc.).

---

## Troubleshooting

| Issue | Fix |
|---|---|
| `command not found: uvx` | Use the full path to `uvx` (from `which uvx`, e.g. `~/.local/bin/uvx`) in `mcp_config.json`. |
| First run times out | Keep `"UV_HTTP_TIMEOUT": "300"` in `env` so `uvx` has time to download dependencies and Chromium. |
| LinkedIn session expired | Run `uvx mcp-server-linkedin@latest --login` in your terminal to refresh your saved browser session. |
