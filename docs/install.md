# Installing GitRanks Contribute

In every tool it is the same three steps: install, sign in once, say `gitranks`.

The sign-in opens gitranks.com in your browser: sign in with GitHub and press **Allow**. It asks for your GitHub profile and email only. In most tools there is nothing to copy back. The page names the account it will connect. If it is not the one you want, sign out on gitranks.com first, then open the page again.

To make a fix, your agent also needs `git` and a way to open a pull request from the same GitHub account: the [GitHub CLI](https://cli.github.com), signed in with `gh auth login`, is the easiest. Start in an empty folder: the copy of the project then goes inside it, and your tool asks fewer questions.

## Claude Code

1. In a terminal: `claude plugin install gitranks-contribute --marketplace gitranks/contribute`. In an open session, type `/plugin install gitranks-contribute --marketplace gitranks/contribute` and then `/reload-plugins`.
2. Type `/mcp`, choose `plugin:gitranks-contribute:gitranks`, then **Authenticate**.
3. Say: `gitranks`, or type `/gitranks-contribute:gitranks`.

On a version older than 2.1.292, step 1 is two commands: `claude plugin marketplace add gitranks/contribute`, then `claude plugin install gitranks-contribute@gitranks`.

- **Update:** `claude plugin update gitranks-contribute@gitranks` in a terminal, then `/reload-plugins` in an open session.
- **Another GitHub account:** `/mcp`, choose `plugin:gitranks-contribute:gitranks`, **Clear authentication**, then sign in again.
- **Known limits:** Claude Code's own safety rules may refuse the fork, the push or the pull request, because the project is not yours. Your agent then tells you which step was refused, and you can let it try again, finish the pull request yourself or give the issue back.

## Codex

1. In a terminal: `codex plugin marketplace add gitranks/contribute`, then `codex plugin add gitranks-contribute@gitranks`.
2. Installing opens no browser, so sign in yourself: run `codex mcp login gitranks` in the terminal. Your browser opens gitranks.com, where you sign in with GitHub and press **Allow**. If no browser opens, `codex mcp login gitranks --no-browser` prints the address to open and says what to do next.
3. Start Codex and say: `gitranks`, or start with `@GitRanks Contribute`.

- **Update:** `codex plugin marketplace upgrade gitranks`, then `codex plugin add gitranks-contribute@gitranks`, then start a new session.
- **The update says that `gitranks` is not configured:** you installed the plugin from the directory inside Codex, not from this repository. First remove GitRanks Contribute in `/plugins`, then do step 1 and start a new session.
- **Are you signed in?** `codex mcp list` shows `Not logged in` next to `gitranks` while the sign-in is still to do.
- **Another GitHub account:** `codex mcp logout gitranks`, then `codex mcp login gitranks`, then a new session.
- **Known limits:** Codex keeps the network closed for its commands, so it asks before it clones, pushes and opens the pull request. You can allow a kind of command for good when it asks.

**Without the plugin:** `codex mcp add gitranks --url https://mcp.gitranks.com/mcp` adds the server alone and opens the sign-in page at once. In the Codex extension of an editor: open **MCP servers → Add server** in its settings, name it `gitranks`, choose **Streamable HTTP**, enter `https://mcp.gitranks.com/mcp` and restart the extension. Both work without the skill, and say less about each step.

## GitHub Copilot CLI

1. In a terminal: `copilot plugin marketplace add gitranks/contribute`, then `copilot plugin install gitranks-contribute@gitranks`.
2. In Copilot, type `/mcp auth gitranks`.
3. Say: `gitranks`, or type `/gitranks`.

- **Update:** `copilot plugin update gitranks-contribute`, then start a new session.
- **Another GitHub account:** `/mcp auth gitranks` again. It opens a new sign-in.
- **Known limits:** Copilot asks before GitRanks' own tools, commands and changed files: clone, commit, push, pull request. For some of them it offers to allow the same kind for the rest of the session, for others it asks each time.

## VS Code with Copilot

1. Open the Command Palette, run **Chat: Install Plugin from Source** and enter `gitranks/contribute`.
2. Say: `gitranks`, or type `/gitranks-contribute:gitranks`.
3. If VS Code asks you to sign in to `gitranks`, allow it, press **Allow** on the page that opens in your browser, then come back and say `gitranks` again.

If nothing asks you to sign in, run **MCP: List Servers** from the Command Palette and choose `gitranks`.

- **Another GitHub account:** run **MCP: List Servers** from the Command Palette, choose `gitranks`, then **Sign Out** or **Disconnect Account**. Say `gitranks`, and sign in when VS Code asks.

## Claude Desktop and claude.ai

[Add GitRanks Contribute as a connector](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GitRanks%20Contribute&connectorUrl=https%3A%2F%2Fmcp.gitranks.com%2Fmcp), then connect it and sign in. Say: `gitranks`.

- **Known limits:** without a terminal, Claude can show issues, your pull requests and your settings. The fix needs a coding agent on your computer, and the answer gives you the sentence to say there.

## Gemini CLI

1. In a terminal: `gemini extensions install https://github.com/gitranks/contribute`.
2. In Gemini CLI, type `/mcp auth gitranks`.
3. Say: `gitranks`.

- **Update:** `gemini extensions update gitranks-contribute`, then start a new session.

## Antigravity

1. Add the server to `~/.gemini/config/mcp_config.json`:

   ```json
   { "mcpServers": { "gitranks": { "serverUrl": "https://mcp.gitranks.com/mcp" } } }
   ```

2. Open **Plugins → Installed** (**Customizations** in earlier versions), and under **MCP Servers** press **Authenticate** next to `gitranks`. After the sign-in, copy the code from the browser into **Enter authorization code**.
3. Say: `gitranks`.

## Other tools

Each connects by the address alone and signs in on gitranks.com in your browser. They get the server without the skill, unless the tool installs plugins from a repository.

- **Cursor:** [add the server](https://cursor.com/en/install-mcp?name=gitranks&config=eyJ1cmwiOiJodHRwczovL21jcC5naXRyYW5rcy5jb20vbWNwIn0%3D), or put `{ "mcpServers": { "gitranks": { "url": "https://mcp.gitranks.com/mcp" } } }` in `~/.cursor/mcp.json`.
- **Kiro:** [add the server](https://kiro.dev/launch/mcp/add?name=gitranks&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.gitranks.com%2Fmcp%22%7D), or put the same line in `~/.kiro/settings/mcp.json`.
- **Devin:** `devin mcp add gitranks https://mcp.gitranks.com/mcp`, then `devin mcp login gitranks`.
- **Amp:** `amp mcp add gitranks https://mcp.gitranks.com/mcp`.
- **opencode:** `opencode mcp add gitranks --url https://mcp.gitranks.com/mcp`, then `opencode mcp auth gitranks`.
- **Zed:** Settings → AI → MCP Servers → Add Server → Add Remote Server, with the address `https://mcp.gitranks.com/mcp`.
- **Cline:** `cline mcp add gitranks https://mcp.gitranks.com/mcp --transport http`.
- **Factory droid:** `droid mcp add gitranks https://mcp.gitranks.com/mcp --type http`, then `/mcp` in Droid.
- **Warp:** Settings → Agents → MCP servers → **+ Add**, paste `{ "gitranks": { "url": "https://mcp.gitranks.com/mcp" } }`, then **Start**.
- **A tool that cannot sign in to a remote server:** see "Use a token instead" below.
- **Any other MCP client:** streamable HTTP, address `https://mcp.gitranks.com/mcp`, nothing else.

## Use a token instead

Only for a client that cannot sign in. Create a personal token on [gitranks.com](https://gitranks.com/my/agent) and send it in the `X-GitRanks-Token` header, or as `Authorization: Bearer <your token>`. It starts with `gr_` and acts as you until you revoke it there, so keep it, and the settings file it is in, to yourself.

## When something does not work

- **"The GitRanks tools are not there":** the sign-in is not done. Do step 2 for your tool again, and start a new session.
- **The browser says that the site cannot be reached after you press Allow, in VS Code:** restart VS Code and say `gitranks` again. Nothing is lost.
- **The pull request would come from another account:** GitRanks can follow it only when it comes from the GitHub account you signed in with. Switch with `gh auth switch`, or connect GitRanks as the other account.
- **Anything else:** [open an issue](https://github.com/gitranks/contribute/issues) or write to [hello@gitranks.com](mailto:hello@gitranks.com).

## What is in this repository

The skill in `skills/gitranks/SKILL.md` works in any agent that reads Agent Skills. The other files say the same address to each tool:

- `.claude-plugin/` and `.mcp.json`: Claude Code;
- `.agents/plugins/marketplace.json`, with `plugin.json` and `mcp.json`: Codex, and the [Agent Plugins](https://github.com/agentplugins/agent-plugins-spec) format that Copilot and others read;
- `gemini-extension.json`: Gemini CLI;
- `.devin-plugin/plugin.json`: Devin;
- `.antigravity-plugin/plugin.json` and `mcp_config.json`: Antigravity.
