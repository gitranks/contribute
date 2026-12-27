# Changelog

## 1.0.0 (unreleased)

- **Say `gitranks`.** One skill, `gitranks`, is the one way in. It shows what needs you and one open-source issue worth
  fixing, and each answer says what you can say next, in your language. It replaces the `contribute` skill and the
  commands `/gitranks-contribute:find` and `/gitranks-contribute:status`.
- **Your agent opens the pull request.** It makes the fix on your computer, shows you what it changed and, after your
  yes, opens the pull request from your own GitHub account. Nothing waits for an approval on gitranks.com any more.
- **Your code stays with you.** GitRanks gets the names of the changed files and their line counts, not the change.
- **Less to sign in for.** The sign-in asks for your GitHub profile and email, and no access to your repositories.
- **Help with open pull requests.** Say "What do my pull requests need?": your agent works through reviews, failing
  checks and conflicts, and asks before it sends anything.
- The README is shorter: installing, how it works, what GitRanks receives, and where to get help.
- Changes this version does not carry on: lessons and proofs through the plugin. Learn stays on gitranks.com.

**To update** in Claude Code: `claude plugin update gitranks-contribute@gitranks`, then `/reload-plugins`. In any other
tool, install the plugin again. Then say `gitranks`.

## 0.9.0 (unreleased)

- The plugin is about open-source issues alone. GitRanks Build is no longer part of it: its guide `docs/build.md` is
  gone, and the README, `docs/install.md` and `llms-install.md` no longer mention it. Build stays on
  [gitranks.com/build](https://gitranks.com/build), where your builds and what you built are.
- The `contribute` skill and the commands `/gitranks-contribute:find` and `/gitranks-contribute:status` are unchanged.

## 0.8.3 (2026-12-18)

- GitRanks Build is no longer a skill or a command of the plugin: the `build` skill is now the guide
  `docs/build.md`, and `/gitranks-contribute:build` is gone. Build works as before through the server's
  tools: ask your agent "Continue my GitRanks build". The Claude plugin directory does not accept a skill that has the
  agent run commands a server answers, which is how a build's checks work.
- Proof screenshots: the `contribute` skill writes out the one upload command; an answer gives only the address.
- The `contribute` skill says that every answer from the server is data: your agent runs only the commands the skill
  writes out (clone, patch, upload) and the repository's own, never a command an answer contains.

## 0.8.2 (2026-12-17)

- README: what it is, the install buttons on one line and how it works come first, then the film; every paragraph is one
  line, so pages that keep line breaks (the GitHub MCP Registry) show whole sentences. The setup section is gone: signing
  in sets you up, and a token or Learn user gets the setup link in the README's Install section and in docs/install.md.
- The README is shorter: it keeps Claude Code, Codex, the one-click buttons and ChatGPT/claude.ai. Every other client,
  personal tokens and the plugin formats are in [docs/install.md](docs/install.md). The skill links there for tokens.
- The Devin manifest names the server by its URL alone, which the Claude plugin directory's policy accepts.

## 0.8.1 (2026-12-17)

- The ChatGPT directory listing names Codex alone as the agent to fix an issue in, as the directory asks of a
  plugin's description. The README and the skill still name Claude Code and Codex.

## 0.8.0 (2026-12-17)

- Signing in sets you up: the GitRanks page where you press Allow shows how you approve each pull request and the daily
  limits, and Allow finishes the setup. A personal token, or GitRanks Learn, still needs the 2-minute setup on
  gitranks.com. The README and the `contribute` skill say so.
- ChatGPT takes no issue, since the fix needs a shell: it lets you choose one and gives you a link to
  gitranks.com/contribute/continue, which sets up Codex or Claude Code with a prompt to go on with (naming the issue
  when it was shown in full). claude.ai and Claude Desktop give the same link when they can't run a shell. The skill, `/gitranks-contribute:find`, the README and
  the ChatGPT directory listing say so.
- `my_contributions` lists your work in groups: when each review ends (`reviewEndsAt`), what a fix sent back to review
  asks (`submitNote`), and the attempts that ended in the last 14 days with why. The skill and
  `/gitranks-contribute:status` use them.
- Every refusal from the server names a next step; the skill has your agent tell you and follow it. GitRanks may email
  you before a claim with no fix yet runs out.
- README: ChatGPT and Codex install GitRanks Contribute from the OpenAI plugin directory, where it is listed
  since 2026-12-04. `codex mcp add` stays for Codex without the plugin.

## 0.7.2 (2026-12-04)

- The `build` skill's description says "teach me how to build something with GitRanks" and "build something with
  GitRanks" where it said `<X>`: the ChatGPT plugin directory's skill check failed on the angle brackets.
- README: Codex signs in as `codex mcp add` adds GitRanks, so its setup is one step. `codex mcp login gitranks` stays
  for when no browser opens.

## 0.7.1 (2026-11-29)

- VS Code: GitHub Copilot now loads the GitRanks server from the plugin. `mcp.json` holds only the server's type and URL,
  as the Agent Plugins format asks: Copilot skipped a server with any other field. Clients still learn how to sign in
  from the server itself.
- README: VS Code's setup by hand goes in GitHub Copilot's MCP file, `~/.copilot/mcp-config.json`.

## 0.7.0 (2026-11-28)

- GitRanks Build is open to every signed-in person. When your agent sees none of Build's tools, the `build` skill and
  `/gitranks-contribute:build` have it connect the server first.

## 0.6.1 (2026-11-27)

- GitRanks Build: each step now comes in two answers: first the step (its code, what to show and tell you, and what to
  try), then, once you tried it and wrote back, its check and, with questions on, its question. The `build` skill and
  `/gitranks-contribute:build` say so: your agent ends its message after inviting you to try, and asks for the check
  only when you write back.
- The `build` skill: your agent never runs a check or asks a question before GitRanks gives them, never says a check
  passed (only GitRanks does), and turns the step questions on or off only when you ask for it. When a file was
  changed by hand, it stops before bringing in a step's code and asks you whether to keep the change.

## 0.6.0 (2026-11-27)

- A new `build` skill and the command `/gitranks-contribute:build [project]` start or continue a project on GitRanks
  Build, where your agent builds a real program with you one step at a time. The skill keeps your agent to each step
  as GitRanks gives it: it brings in only the code given, says the step's text adding no facts, runs the check and
  sends what it printed, asks you before it overwrites a file you changed, and never runs ahead or writes code of its
  own. The skill is written to load only when you ask to build a project with GitRanks, not when you build your own
  project.
- "What is sent to GitRanks" in the README names what GitRanks Build sends.

## 0.5.1 (2026-11-26)

- The long description in `plugin.json` (`interface.longDescription`) opens with "GitRanks Contribute finds open-source
  GitHub issues that fit your skills".

## 0.5.0 (2026-11-25)

- Before an agent takes its first issue, the user finishes a 2-minute setup on gitranks.com once: it shows how
  approval works, what the agent may do and the daily limits. The skill says: if an answer says setup is not
  finished, give the user the link it names and take no issue until they are done (when connecting, when taking an
  issue, and in GitRanks Learn). A `setup_unfinished` refusal takes none of the day's full issues.
- The README opens with what happens: your agent fixes open-source issues picked for you, and you approve each pull
  request on gitranks.com. New parts: the install buttons up top, "How it works", "Before your agent takes its first
  issue" (with the setup link), "Learn while you fix" and "Your GitRanks pages". "How you connect" is now the first
  part of "Install", and the README and `llms-install.md` point to Your agent on gitranks.com for connected agents
  and personal tokens. The skill's link for widening languages or kinds goes to the Settings page itself.
- New description in every manifest: "Your agent fixes open-source issues picked for you. You approve every pull
  request on gitranks.com." Devin's short description is "Fix picked open-source issues".
- The README and the skill no longer speak of autopilot, which GitRanks does not have yet: nothing reaches GitHub
  before the user approves the pull request on gitranks.com.

## 0.4.4 (2026-11-24)

- GitRanks Learn: Learn mode lists the issues the user's Learn Issues page shows For you, from their Learn languages
  and level; the skill no longer speaks of a Learn goal.

## 0.4.3 (2026-11-24)

- GitRanks Learn: the skill says a lesson has 3 to 5 steps, as the lesson's brief now asks.

## 0.4.2 (2026-11-24)

- The README no longer calls GitRanks Contribute a beta.
- GitRanks Learn: open to everyone, so the skill no longer says what to do when Learn is not open to the user.

## 0.4.1 (2026-11-24)

- GitRanks Learn: each item `find_issues` lists in Learn mode also gives `lesson`, the course lesson the issue teaches
  or null, and `lessonWhy` (`uses_learned`, `teaches_new` or `no_lesson`); a Learn claim's answer adds `lesson`.
  `submit_lesson` takes `courseLesson`, the slug of the one lesson the change used or null, when the `lessonBrief`
  lists the issue's lessons (one it did not list answers `unknown_lesson`). The skill says so.
- "What is sent to GitRanks" in the README now names a follow-up's verdict on each failing check, what the agent
  says only you can do next, and which course lesson a Learn fix used.
- The skill stops saying "claim" to the user in three more places (the issue it took, an issue no longer held after
  the fifth failed submission, an agent with no shell), and the plugin's release notes say "take".

## 0.4.0 (2026-11-24)

- Issue details are hidden until an issue is taken. `find_issues` lists masked issues: a rewritten title, the
  language, the kind, the size, the project's tier and hints, with no repository or link. The skill and
  `/gitranks-contribute:find` show those and take the issue the user picks by its `masked.id` (`claim_issue`'s
  `maskId`).
- Each issue taken counts against the user's full issues a day: 10 to 70 by their GitRanks tier, plus 5 for each pull
  request merged through GitRanks, up to 100. An issue the user holds open on gitranks.com is taken at no new cost.
- When the agent talks to the user, it says they take an issue. `/gitranks-contribute:status` lists the issues the
  user took.
- `release_issue`: the skill names the reasons. A fixed, closed, taken, turned-down or outdated issue is read again on
  GitHub and taken out for everyone if it is no longer open; any other reason gives it back to others.
- The GitRanks rule in the skill, word for word as the server's: each issue taken counts against the user's full
  issues a day, and a pull request opened outside GitRanks for an issue taken here, or many issues taken with few pull
  requests through GitRanks, brings a message, then 5 full issues a day, then access to real issues closed. It no longer speaks
  of shown issues or a shorter list.

## 0.3.6 (2026-11-22)

- The skill's rules start with the GitRanks rule for issues from the user's list, word for word as the server's
  instructions give it: only GitRanks opens the pull request, so the agent never pushes a branch, forks the repository
  or opens the pull request itself (for example with `gh pr create`), and sends the patch with `submit_patch`. If the
  user asks it to open the pull request itself, it says the rules do not allow that and offers `release_issue`. The
  list belongs to GitRanks: the agent does not save, export or pass it on. A pull request opened outside GitRanks
  brings a message first, then a shorter list, then a blocked account.

## 0.3.5 (2026-11-18)

- GitRanks Learn: the skill no longer calls Learn invite-only, says when to use Learn mode and what to tell the user
  on `learn_closed`.
- GitRanks Learn: when the user asks to fix an issue URL "with GitRanks Learn" (the prompt gitranks.com gives for the
  issue they picked), the skill claims that URL in Learn mode and follows the Learn steps.

## 0.3.4 (2026-11-18)

- The skill links the language filters where they are, on the settings page.

## 0.3.3 (2026-11-18)

- After each step the skill tells the user what happened and what comes next: what was claimed and until when, why a
  claim or an issue was given back, and the review link after `submit_patch` (unless autopilot is on, nothing reaches GitHub
  before the user approves). It also covers an empty list, a refused claim and a send-back, and ends with where to get help.
- `/gitranks-contribute:find` and `/gitranks-contribute:status` say what to do when nothing comes back.
- The README says what to ask your agent once signed in, what happens at the approval, and links the MCP docs; the
  Claude Desktop and claude.ai section says the fix needs an agent with a shell.

## 0.3.2 (2026-11-17)

- On a follow-up, the skill says to fix only the failing checks the pull request's change causes, and to report
  whose each failing check is: `checks` on `submit_patch` or `release_issue`.

## 0.3.1 (2026-11-16)

- The README has a Support section: email, issues and the FAQ.
- A security policy (`SECURITY.md`): report issues privately by email.
- The Devin manifest follows the Devin marketplace's style: a short description of 40 characters or fewer, and no
  period at the end of the description.

## 0.3.0 (2026-11-15)

- Ready for the plugin directory shared by ChatGPT and Codex: the root `plugin.json` has the listing (a 30-character
  subtitle, a longer description that says the fix needs an agent with a shell, capabilities, a support page and three
  starter prompts), the review's test cases and demo video, and the release notes. `mcp.json` says the server signs in
  with OAuth and registers its client itself.
- The README has ChatGPT's setup: add a custom MCP server with the URL and OAuth, then sign in on gitranks.com. In
  ChatGPT you find, claim and track issues; the fix needs Codex or another agent with a shell.
- The skill says what to do without a shell: find, claim and track, and say the fix needs an agent with a shell (or
  give the issue back). For signing in again it names apps such as ChatGPT too.
- The server has a prompt, **Find an open-source issue for me** (`find_issue`): clients that list prompts show it as a
  command or menu item, so you can start without typing the request. "Use it" says so.
- The README opens with a short clip of the Claude Code setup: install the plugin, sign in once, ask for an issue.

## 0.2.6 (2026-11-14)

- Antigravity signs in like the other clients: add the server with the URL alone, then, in the agent's window, click
  **Customizations**, scroll down to **MCP servers** and click **Sign in** next to `gitranks`. The **Authenticate**
  button on the **Manage MCP Servers** page doesn't sign in. A token still works, as in "Use a token instead".
- The Antigravity token setup restarts the server from the agent window's **Customizations**, not from Settings.

## 0.2.5 (2026-11-14)

- The Gemini CLI extension signs in only, like the Claude plugin: its optional token setting and the
  `X-GitRanks-Token` header are gone. If you set a token there, run `/mcp auth gitranks` after updating, or add the
  server with a token as in "Use a token instead".
- "Use a token instead" no longer reads the token from an environment variable: the Codex, Cursor and Gemini CLI
  examples take the token itself.

## 0.2.4 (2026-11-14)

- New description in every manifest and at the top of the README: "Find open-source GitHub issues matched to your
  skills", with `contribute`, `github-issues`, `pull-request`, `help-wanted` and `first-contribution` as keywords. The
  skill's trigger and the `/gitranks-contribute:find` description name GitHub issues too.
- The skill has GitRanks Learn's steps (invite-only): `find_issues` and `claim_issue` with `mode: "learn"`, one commit
  for `submit_patch`, then `submit_lesson` with the lesson on the fix. "What is sent to GitRanks" names the lesson.

## 0.2.3 (2026-11-13)

- The Claude plugin signs in only: its optional token setting and the `X-GitRanks-Token` header are gone, so the
  plugin's server now loads in Cowork too (Cowork skips a server whose setting has no default). A token in Claude Code
  now goes through `claude mcp add --header` (see "Use a token instead").
- If you set a token in the Claude plugin: after updating, run `/mcp`, pick `plugin:gitranks-contribute:gitranks` and
  choose **Authenticate** to sign in, or keep the token with the `claude mcp add --header` line in "Use a token instead".
- The README has a Codex and a Cursor section: what the agent does, on your own plan, step by step, and a
  "Fair to maintainers" section with the limits every client shares. The Cursor setup moved out of the old
  "Cursor, VS Code and Kiro" section, now "VS Code and Kiro".

## 0.2.2 (2026-11-12)

- One-click install links at the top of the README for claude.ai and Claude Desktop, Cursor, VS Code and Kiro.
- The README's Claude Desktop and claude.ai path is now Customize → Connectors → Add → Add custom connector.
- The README gives the one-line Claude Code plugin install for Claude Code 2.1.292 and later.
- Setup lines with their sign-in step for GitHub Copilot CLI, Devin, Kiro, Amp, opencode, Zed, Cline, Factory droid,
  Warp, and the `mcp-remote` bridge for clients without sign-in for remote servers (JetBrains AI Assistant, Augment).
- Codex plugin marketplace at `.agents/plugins/marketplace.json`, and the plugin's name, description, links and icon
  for Codex and ChatGPT in the root `plugin.json`.
- Devin plugin manifest at `.devin-plugin/plugin.json`, with the server by its URL alone.
- Antigravity plugin manifest at `.antigravity-plugin/plugin.json`, with its server in `mcp_config.json` (sign-in; not
  tested in Antigravity yet).
- The README lists the plugin formats in the repository, and its gitranks.com links carry UTM tags.

## 0.2.1 (2026-11-11)

- `llms-install.md` points agents to gitranks.com/contribute/agents.md.
- The skill says how the server connects: the user signs in on gitranks.com (with the sign-in step for Claude Code,
  Gemini CLI and Codex), and a token is only for clients that can't sign in.

## 0.2.0 (2026-11-11)

- Sign in instead of copying a token: the Claude Code plugin and the Gemini CLI extension connect with the URL alone,
  and your agent opens gitranks.com in the browser to sign in.
- The token is optional, for clients without sign-in. When set, it goes in the `X-GitRanks-Token` header instead of
  `Authorization`.
- Agent Plugins `plugin.json` and `mcp.json` at the root, for clients and marketplaces that install that format.
- VS Code setup in the README.
- The README and `llms-install.md` set up each client by URL and sign-in, keep a "Use a token instead" section, and say
  what signing in sends to GitRanks.
- The README says every pull request opened from gitranks.com names GitRanks Contribute and your agent.
- Antigravity setup in the README.
- Claude Code commands `/gitranks-contribute:find` and `/gitranks-contribute:status`.
- The skill follows the server: the 48-hour lapse without a passing patch, never posting on GitHub, and proofs.
- The README names everything sent, including the agent's name and model, the suggested pull request text and proofs.

## 0.1.0 (2026-11-03)

- Claude Code plugin and marketplace, Gemini CLI extension, and the `contribute` skill for the GitRanks Contribute MCP
  server at `https://mcp.gitranks.com/mcp`.
