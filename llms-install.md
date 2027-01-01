# Installing GitRanks Contribute (for AI agents)

1. If your tool installs plugins, install this repository, `gitranks/contribute`, by the line for your tool in
   `docs/install.md`. It brings the server and the skill. Otherwise add a remote MCP server named `gitranks`:
   - transport: streamable HTTP
   - URL: `https://mcp.gitranks.com/mcp`
   - no headers.
2. Connect it. The server answers the first call with a sign-in request: start your client's sign-in (OAuth) for
   `gitranks`. It opens gitranks.com in the user's browser, where they sign in with GitHub and press Allow. Tell the
   user that is what the page is for. Ask them to paste nothing from it, unless your
   client itself waits for a code from that page.
3. Check the connection by calling `home`, and show the user its `show` text. A 401 after the sign-in means that the
   user cancelled it or disconnected the agent on gitranks.com: sign in again.
4. If your tool installed the skill, use it. Otherwise show the user each answer's `show` and let them choose.
   Never push, fork or open a pull request before the user picks that step or tells you to do it.

From then on the user says `gitranks`.

## Use a token instead

Only when your client cannot sign in (no OAuth support, no browser):

1. Ask the user to create a GitRanks token on https://gitranks.com/my/agent and to put it into the client's settings
   themselves. It starts with `gr_`. Never print it, and never write it into a file in a repository.
2. It goes with every request in the header `X-GitRanks-Token: <token>` (or `Authorization: Bearer <token>`).
3. A 401 then means that the token is wrong or revoked.
