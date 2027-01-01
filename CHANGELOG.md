# Changelog

## 1.0.1 (2027-01-01)

- **The skill approves no tool ahead.** In 1.0.0 it approved GitRanks' own tools, so a client that lets a skill do that ran
  them without a question. Now your client may ask before it uses them. GitHub Copilot in a terminal now asks.
- Nothing else in the skill changed. The README still lists all fourteen tools, what each one stores and what each client
  asks.

**To update** in Claude Code: `claude plugin update gitranks-contribute@gitranks`, then `/reload-plugins`. In any other
tool, follow the install guide, `docs/install.md`. Then say `gitranks`.

## 1.0.0 (2027-01-01)

- **Say `gitranks`.** One skill, `gitranks`, is the one way in. It shows what needs you and one open-source issue worth
  fixing, and each answer says what you can say next, in your language. It replaces the `contribute` skill and the
  commands `/gitranks-contribute:find` and `/gitranks-contribute:status`.
- **Your agent opens the pull request.** It makes the fix on your computer, shows you what it changed, waits for your
  yes and opens the pull request from your own GitHub account. Nothing waits for an approval on gitranks.com any more.
- **Pick or type.** In Claude Code and Copilot most steps come as a question: pick an answer, or type your own. In a list of
  issues type a row's number. In Codex the choices stand in the last line: type one.
- **Fewer questions.** The skill approves GitRanks' own tools ahead, for clients that let a skill do that. The README lists
  all fourteen, what each one stores and what each client asks. Shell commands are still your client's to ask about.
- **No second fix.** Before any work your agent looks for an open pull request that already fixes the issue.
- **Your code stays with you.** GitRanks gets the names of the changed files and their line counts, not the change.
- **Less to sign in for.** The sign-in asks for your GitHub profile and email, and no access to your repositories.
- **Codex: how to sign in.** Installing the plugin opens no sign-in page, so the README and the install guide name the
  command, `codex mcp login gitranks`, and what to do when no browser opens.
- **Help with open pull requests.** Say "What do my pull requests need?": your agent works through reviews, failing
  checks and conflicts, and asks before it sends anything.
- The README is shorter: installing, how it works, what GitRanks receives, and where to get help.
- Not in this version: fixing an issue with a lesson, and proofs through the plugin. The Learn courses stay on
  gitranks.com.

**To update** in Claude Code: `claude plugin update gitranks-contribute@gitranks`, then `/reload-plugins`. In any other
tool, follow the install guide, `docs/install.md`. Then say `gitranks`.

Earlier versions: https://github.com/gitranks/contribute/blob/v0.8.3/CHANGELOG.md
