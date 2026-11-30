# Browser channel

You drive the user's own browser, where they are already signed in to ChatGPT
and Gemini. You never sign in yourself: if a sign-in page appears, stop and
ask the user. Never type credentials.

## What your tool must do

| Capability | Why |
|---|---|
| Open and switch tabs, navigate | One tab per site |
| **Real-click** an element | Both sites' menus ignore a JS `.click()` from some tools (Claude in Chrome); a real click works everywhere |
| **Press** a key | Effort slider, `Escape` |
| **Run** JavaScript in the page and get a return value | Paste prompts, check state, read answers |
| Act on the user's signed-in profile | No login inside the agent |

If your tool lacks any of these, use the [relay channel](relay.md).

## Tool mapping

The site files use the verbs **navigate**, **real-click**, **press**, and
**run**.

| Verb | Claude in Chrome (tested) | Playwright MCP (tested) | playwright-cli (tested) | Chrome DevTools MCP (untested) |
|---|---|---|---|---|
| Tabs | `tabs_context_mcp` (`createIfEmpty: true`), `tabs_create_mcp`, `tabs_close_mcp` | `browser_tabs` (`list`, `new` with `url`, `select`, `close` with `index`) | `attach --extension=chrome --session=<name>` once, then `tab-new <url>`, `tab-list`, `tab-select <n>`, `tab-close <n>`, `detach` | `list_pages`, `new_page`, `select_page`, `close_page` |
| navigate | `navigate` | `browser_navigate` | `goto <url>` | `navigate_page` |
| real-click | `find` (describe the element) → `computer` `left_click` with its `ref` | `browser_find` with an exact `regex` such as `/button "Send message"/` → `browser_click` with its ref as `target` | `find --regex 'button "Send message"'` → `click <ref>` | `take_snapshot` → `click` with its `uid` |
| press | `computer` `key` | `browser_press_key` | `press <key>` | `press_key` |
| run | `javascript_tool` | `browser_evaluate` (`function`) | `--raw eval "<function>"` | `evaluate_script` |

Every playwright-cli command after `attach` names the session:
`playwright-cli -s=<name> <command>`.

**Running the snippets.** They are written REPL-style: top-level `await`, and
the last expression is the result. Claude in Chrome's `javascript_tool` runs
them as they are. Tools that take a function (`browser_evaluate`,
`playwright-cli eval`, `evaluate_script`) need them wrapped: `async () => {
…snippet…; return <last expression>; }`.

**Element refs go stale** when the page re-renders, for example right after
navigation. Take the snapshot or `find` just before you click, not before you
navigate.

## Tool limits

The site files' wait loops and slice reads are sized for the strictest tool.
Use the limits for your tool.

**Claude in Chrome** (tested 29 November 2026)

- `javascript_tool` times out at 45 s, so the wait loops give up at 35 s; call
  them again while the model works.
- Results over about 900 characters are truncated. Store the answer in a
  `window.__` variable, return its length, then read 800-character slices.
- A slice full of `=` signs can come back as
  `[BLOCKED: Cookie/query string data]`; re-read it with
  `.replace(/=/g, '＝')` (a full-width equals sign).
- A JS `.click()` doesn't open either site's menus. Real-click the trigger.

**Playwright MCP** (`--extension`, tested 29 November 2026 with
`@playwright/mcp` 0.0.86)

- No short time limit: a 150 s `browser_evaluate` call finished. Raise the
  wait loops' 35 s cap to about 240 s, so one call usually covers the whole
  answer.
- A 5,000-character result came back whole, and `=`-heavy text wasn't
  filtered. Read the answer in one call; slice only very long ones.
- `window.__` variables persist between calls.
- A JS `.click()` opens both sites' menus (the ChatGPT model popover, the
  Gemini mode picker), as does `browser_click`. The site files' real-click
  steps still work as written.
- Each result repeats the code you ran, so a long paste snippet costs its
  length twice. Keep other snippets short.
- Snapshots and console logs are saved as files in `.playwright-mcp/` in the
  working directory. Delete that folder when you're done, so it isn't
  committed.
- `browser_find` returns every match with its ancestors; a loose pattern such
  as `/Chat/` also matches sidebar chat titles and returns pages of output.
  Anchor it to the role and accessible name.
- On the first connection, the extension opens a page in Chrome where the
  user picks which tabs the agent may control. Ask the user to approve it;
  never approve it yourself.

**playwright-cli** (`attach --extension`, tested 29 November 2026 with
`@playwright/cli` 0.1.25)

- Same engine and extension as Playwright MCP, so the same limits: a 150 s
  `eval` finished, a 5,000-character result came back whole with no `=`
  filtering, `window.__` variables persist, and a JS `.click()` opens both
  sites' menus.
- `attach` blocks until the user approves the connect page (the session name
  is the tab group's title). Run it in the background and tell the user.
- Pass `--raw` to get only the return value, without page status and the
  repeated code. A research round took 6 calls: attach, `tab-new`, mode
  check, model check, paste and send, wait and read.
- Long snippets are hard to quote in the shell. Save each in a file and pass
  it as `eval "$(cat snippet.js)"`.
- Set `PLAYWRIGHT_MCP_OUTPUT_DIR` to a folder outside the repo, or snapshots
  and logs land in the working directory, as with the MCP.
- In a sandboxed shell, run its commands with the sandbox off: they launch
  Chrome and connect to the extension.
- `detach --close-tabs` also closes the tabs the user picked. Close the tabs
  you opened with `tab-close <n>`, then `detach`.

## Setting it up

Verified against each product's docs on 29 November 2026. These steps change
the user's browser or agent configuration, so give them to the user rather
than doing them yourself.

| Agent | Signed-in browser control |
|---|---|
| **Claude Code** | Claude in Chrome extension; start with `claude --chrome` or enable it with `/chrome`. Shares the browser's login state. |
| **Gemini CLI** | Built-in `browser_agent` (Chrome 144+): set `agents.overrides.browser_agent.enabled: true` and `agents.browser.sessionMode: "existing"`, and enable remote debugging at `chrome://inspect/#remote-debugging`. |
| **GitHub Copilot** (CLI, VS Code, JetBrains) | Browser use (public preview) with the GitHub Copilot Chrome extension; in the CLI run `/plugin` and enable browser use. Whether it uses the existing profile isn't documented. |
| **Codex** | The ChatGPT desktop app can act in the user's Chrome (`@Chrome` in a Work or Codex chat, with the ChatGPT extension). The docs don't say the CLI or IDE extension can; use an MCP server or playwright-cli below. |
| **Cursor** | Its built-in browser keeps its own cookies per workspace, so it isn't signed in. Use an MCP server or playwright-cli below. |
| **Any MCP client** | **Chrome DevTools MCP:** enable remote debugging at `chrome://inspect/#remote-debugging` (Chrome 144+), run `chrome-devtools-mcp@latest --autoConnect`, and approve Chrome's prompt. **Playwright MCP:** install the Playwright Extension in the signed-in profile and run `@playwright/mcp@latest --extension`. |
| **Any agent with a shell** | **playwright-cli:** install the Playwright Extension in the signed-in profile and `npm install -g @playwright/cli` (or run it with `npx @playwright/cli`). Then `playwright-cli attach --extension=chrome --session=<name>`. |

Since Chrome 136, `--remote-debugging-port` no longer works on the default
profile, so don't suggest it for this. Use the consent-based options above.
Any of them gives the agent the user's logged-in sessions: say so when you
suggest one.

**Playwright MCP or playwright-cli says "Playwright Extension not found"
although it is installed:** on macOS, the agent app may not be allowed to read Chrome's
profile folder, and the server finds the extension by reading it. Ask the
user to add this to the MCP server's environment and restart it, or export
it in the shell that runs playwright-cli:

```text
PLAYWRIGHT_MCP_EXECUTABLE_PATH=/Applications/Google Chrome.app/Contents/MacOS/Google Chrome
```

With it set, the connect page opens in the Chrome profile used last, so the
signed-in profile should be the last Chrome window they focused.

## Rules

1. Open one tab per site. With Claude in Chrome, the empty tab from
   `tabs_context_mcp` is your first tab; with Playwright MCP or
   playwright-cli, the tab it connected to. Open a new tab rather than
   navigating away from a tab the user picked.
2. **Note the current model and setting label** before you change anything,
   and restore it when you're done. The setting sticks across new chats.
3. Select the role's model and setting, then **read the label back**.
4. **Paste, don't type, multi-line prompts.** A typed newline sends half the
   prompt. Use the site file's paste snippet and compare the inserted length.
5. **Keep each run call within your tool's time limit** (see Tool limits);
   call a wait loop again while the model works.
6. **Read long answers within your tool's output limit** (see Tool limits).
7. **Filter for visible elements** (`offsetParent`). Both sites keep hidden
   copies of menus, sliders, status lines, and buttons.
8. The UI may be in Polish or another language. The site files match
   `aria-label`s in both. Write prompts in English.
9. Close the tabs you opened, unless the user wants them.
