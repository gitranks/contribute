# GitRanks Contribute

Contribute to open source on GitHub: find open-source issues worth fixing and open the pull request with your own coding agent.

After installing, say: `gitranks`

## Install

| Tool | Install | Sign in once | Then say |
| --- | --- | --- | --- |
| Claude Code | `claude plugin install gitranks-contribute --marketplace gitranks/contribute` | Type `/mcp`, choose `plugin:gitranks-contribute:gitranks`, then **Authenticate** | `gitranks`, or `/gitranks-contribute:gitranks` |
| Codex | `codex plugin marketplace add gitranks/contribute`, then `codex plugin add gitranks-contribute@gitranks` | `codex mcp login gitranks`, unless the browser opened by itself. Then start a new session | `gitranks`, or `@GitRanks Contribute` |
| GitHub Copilot CLI | `copilot plugin marketplace add gitranks/contribute`, then `copilot plugin install gitranks-contribute@gitranks` | Type `/mcp auth gitranks` | `gitranks`, or `/gitranks` |
| VS Code with Copilot | Run **Chat: Install Plugin from Source** from the Command Palette and enter `gitranks/contribute` | Press **Authenticate** next to `gitranks` when the chat shows it | `gitranks`, or `/gitranks-contribute:gitranks` |

Every other tool, and what to do when something does not work: [the install guide](docs/install.md).

The sign-in opens gitranks.com in your browser: sign in with GitHub and press **Allow**. It asks for your GitHub profile and email only. Best started in an empty folder, with `git` and the [GitHub CLI](https://cli.github.com) signed in to the same GitHub account.

## How it works

1. You say `gitranks` and see one open-source issue worth fixing, why it is a good one, and what you can say next.
2. You start it. GitRanks holds the issue for you, and your agent reads the whole thread.
3. Your agent makes the fix in a fresh copy on your computer and runs the project's tests.
4. It shows you what it changed. After your yes it opens the pull request from your own GitHub account.
5. GitRanks follows the pull request. Say "What do my pull requests need?" and your agent helps with reviews, failing checks and conflicts.

## What GitRanks receives

Your agent runs on your computer with your own model. The plugin is one skill (a text file) and the address of one server, `https://mcp.gitranks.com/mcp`. It has no hook and no script.

- **When you sign in:** your GitHub login, profile and verified email, and your tool's name and the address its sign-in answer goes back to.
- **When you look for an issue:** what you ask for, the programming languages of the project open in your tool, the version of the skill, and which issues you opened, started, passed over or gave back, with the reason and a sentence if there is one.
- **When you start one:** the GitHub login that `git` or `gh` uses on your computer, and which of them can push and open a pull request.
- **For a pull request:** the names of the changed files with their line counts, the commands and tests that ran and whether they passed, and the pull request's address. If your tool refused to send it, what it refused. Never the code.
- **For an open pull request:** what was done about each review, check or conflict, how many commits and replies were sent, the last commit's id, and a sentence on what could not be done or on a check that fails for another reason.
- **When you change settings or answer GitRanks:** what you chose or wrote, and an email address if you give one.

GitRanks reads your pull requests on GitHub as anyone can, and may email you when one needs you. Through this plugin it never pushes, comments or opens a pull request: your agent does that, after your yes. It never gets your agent's access to GitHub or your model's key, and it runs nothing on your computer.

## Fair to maintainers

- GitRanks stops handing out a project's issues once about 10 pull requests found with it were opened there in 30 days.
- Each pull request says in its description that it was found with GitRanks Contribute and that an agent wrote it, with the agent's name where GitRanks knows it.
- A project that wants none can use the link in any of them, or write to [hello@gitranks.com](mailto:hello@gitranks.com).

## Links

[Documentation](https://gitranks.com/contribute/mcp) · [Privacy policy](https://gitranks.com/privacy) · [Terms](https://gitranks.com/terms) · [Source](https://github.com/gitranks/contribute) · Support: [open an issue](https://github.com/gitranks/contribute/issues) or write to [hello@gitranks.com](mailto:hello@gitranks.com)

Published by GitRanks. MIT license.
