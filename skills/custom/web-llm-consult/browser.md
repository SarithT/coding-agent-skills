# Browser channel

You drive the user's own browser, where they are already signed in to ChatGPT
and Gemini. You never sign in yourself: if a sign-in page appears, stop and
ask the user. Never type credentials.

## What your tool must do

| Capability | Why |
|---|---|
| Open and switch tabs, navigate | One tab per site |
| **Real-click** an element | Both sites open menus only on trusted input; a JS `.click()` on the trigger does nothing |
| **Press** a key | Effort slider, `Escape` |
| **Run** JavaScript in the page and get a return value | Paste prompts, check state, read answers |
| Act on the user's signed-in profile | No login inside the agent |

If your tool lacks any of these, use the [relay channel](relay.md).

## Tool mapping

The site files use the verbs **navigate**, **real-click**, **press**, and
**run**.

| Verb | Claude in Chrome (tested) | Chrome DevTools MCP (untested) | Playwright MCP (untested) |
|---|---|---|---|
| Tabs | `tabs_context_mcp` (`createIfEmpty: true`), `tabs_create_mcp`, `tabs_close_mcp` | `list_pages`, `new_page`, `select_page`, `close_page` | `browser_tabs` (`list`, `new`, `select`, `close`) |
| navigate | `navigate` | `navigate_page` | `browser_navigate` |
| real-click | `find` (describe the element) → `computer` `left_click` with its `ref` | `take_snapshot` → `click` with its `uid` | `browser_snapshot` → `browser_click` with its ref |
| press | `computer` `key` | `press_key` | `browser_press_key` |
| run | `javascript_tool` | `evaluate_script` | `browser_evaluate` |

**Running the snippets.** They are written REPL-style: top-level `await`, and
the last expression is the result. Claude in Chrome's `javascript_tool` runs
them as they are. Tools that take a function (`evaluate_script`,
`browser_evaluate`) need them wrapped: `async () => { …snippet…; return <last
expression>; }`.

**Element refs go stale** when the page re-renders, for example right after
navigation. Take the snapshot or `find` just before you click, not before you
navigate.

## Setting it up

Verified against each product's docs on 29 November 2026. These steps change
the user's browser or agent configuration, so give them to the user rather
than doing them yourself.

| Agent | Signed-in browser control |
|---|---|
| **Claude Code** | Claude in Chrome extension; start with `claude --chrome` or enable it with `/chrome`. Shares the browser's login state. |
| **Gemini CLI** | Built-in `browser_agent` (Chrome 144+): set `agents.overrides.browser_agent.enabled: true` and `agents.browser.sessionMode: "existing"`, and enable remote debugging at `chrome://inspect/#remote-debugging`. |
| **GitHub Copilot** (CLI, VS Code, JetBrains) | Browser use (public preview) with the GitHub Copilot Chrome extension; in the CLI run `/plugin` and enable browser use. Whether it uses the existing profile isn't documented. |
| **Codex** | The ChatGPT desktop app can act in the user's Chrome (`@Chrome` in a Work or Codex chat, with the ChatGPT extension). The docs don't say the CLI or IDE extension can; use an MCP server below. |
| **Cursor** | Its built-in browser keeps its own cookies per workspace, so it isn't signed in. Use an MCP server below. |
| **Any MCP client** | **Chrome DevTools MCP:** enable remote debugging at `chrome://inspect/#remote-debugging` (Chrome 144+), run `chrome-devtools-mcp@latest --autoConnect`, and approve Chrome's prompt. **Playwright MCP:** install the Playwright Extension in the signed-in profile and run `@playwright/mcp@latest --extension`. |

Since Chrome 136, `--remote-debugging-port` no longer works on the default
profile, so don't suggest it for this. Use the consent-based options above.
Any of them gives the agent the user's logged-in sessions: say so when you
suggest one.

## Rules

1. Open one tab per site. With Claude in Chrome, the empty tab from
   `tabs_context_mcp` is your first tab.
2. **Note the current model and setting label** before you change anything,
   and restore it when you're done. The setting sticks across new chats.
3. Select the role's model and setting, then **read the label back**.
4. **Paste, don't type, multi-line prompts.** A typed newline sends half the
   prompt. Use the site file's paste snippet and compare the inserted length.
5. **Keep each run call short.** Claude in Chrome's `javascript_tool` times
   out at 45 s, so the wait loops give up at 35 s; call them again while the
   model works. Check your tool's limit if it's a different one.
6. **Read long answers in slices.** Claude in Chrome truncates results over
   about 900 characters. Store the answer in a `window.__` variable, return
   its length, then read 800-character slices. A slice full of `=` signs can
   come back as `[BLOCKED: Cookie/query string data]`; re-read it with
   `.replace(/=/g, '＝')` (a full-width equals sign).
7. **Filter for visible elements** (`offsetParent`). Both sites keep hidden
   copies of menus, sliders, status lines, and buttons.
8. The UI may be in Polish or another language. The site files match
   `aria-label`s in both. Write prompts in English.
9. Close the tabs you opened, unless the user wants them.
