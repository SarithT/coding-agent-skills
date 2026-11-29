# Driving chatgpt.com

Tested on the Chat-mode UI on 29 November 2026 (model popover with Latest /
GPT-6.2 / GPT-6 radios and a 5-step effort slider). If a selector stops
matching, fall back to locating the element by description in a page snapshot
or screenshot, then update this file.

The verbs **navigate**, **real-click**, **press**, and **run** (a JS snippet)
map to your browser tool's commands in [browser.md](browser.md).

## 1. Chat mode

The roles use **Chat** mode, not Work. Check the toggle:

```js
[...document.querySelectorAll('button[aria-pressed]')]
  .filter(b => b.offsetParent && ['Chat', 'Work'].includes(b.innerText.trim()))
  .map(b => b.innerText.trim() + ':' + b.getAttribute('aria-pressed'))
// want ["Chat:true", "Work:false"]
```

If it says `Chat:false`, **real-click** the "Chat" toggle. The mode sticks
across new chats, so check it every time.

Model names in the snippets below are examples. Use the names in the SKILL.md
role table.

## 2. Model and effort

In Chat mode the model button shows only the effort, e.g. "High". The model
is the checked radio inside its popover.

1. **Real-click** the visible "Select ChatGPT model" button. In a
   conversation there are two; use the visible one in the reply composer.
   With some tools a JS `.click()` on it does nothing (see browser.md, Tool
   limits). The popover holds the effort name, the slider, and the model
   radios (Latest, GPT-6.2, GPT-6, …). The page holds many `[role=menu]`
   elements, so locate this popover through its visible slider.
2. Read the current model and effort, and note them so you can restore them
   at the end:

   ```js
   const pop = [...document.querySelectorAll('[role=slider]')]
     .find(s => s.offsetParent).closest('[role=menu]');
   const s = pop.querySelector('[role=slider]');
   s.focus();
   ({ model: [...pop.querySelectorAll('[role=menuitemradio]')]
       .filter(e => e.getAttribute('aria-checked') === 'true')
       .map(e => e.innerText.trim().split('\n')[0]),
      now: s.getAttribute('aria-valuenow'),
      status: [...pop.querySelectorAll('[role=status]')].map(e => e.innerText).find(Boolean) })
   // e.g. { model: ["Latest"], now: "2", status: "High, 3 of 5." }
   ```

3. **Only if the model is wrong,** pick it. A JS click on the radio works, the
   popover stays open, and the effort is kept. Then run step 2 again to read
   the result and focus the slider:

   ```js
   const pop = () => [...document.querySelectorAll('[role=slider]')]
     .find(s => s.offsetParent)?.closest('[role=menu]');
   [...pop().querySelectorAll('[role=menuitemradio]')]
     .find(e => e.innerText.trim().startsWith('Latest'))
     .click();
   await new Promise(r => setTimeout(r, 600));
   !!pop()   // popover still open
   ```

4. Move the focused slider by **pressing** `ArrowRight` / `ArrowLeft`, one
   press per step. Press `(target - now)` times:

   | `aria-valuenow` | Effort |
   |---|---|
   | 2 | High |
   | 3 | Extra High |
   | 4 | Pro (locked while it shows "Usage limit reached") |

   Lower values are lighter levels. The visible status reads e.g.
   "Extra High, 4 of 5." after each press.
5. **Press** `Escape` to close the popover, then read the label to confirm:

   ```js
   [...document.querySelectorAll('button[aria-label="Select ChatGPT model"]')]
     .filter(b => b.offsetParent).pop()
     .innerText.split('\n').slice(0, 2)
   // e.g. ["Extra High"]
   ```

When you're done, restore the model and effort you noted, in a new chat
(`https://chatgpt.com/`). Mode, model and effort stick across chats.

## 3. Insert the prompt

```js
const text = `...your brief...`;
const ed = [...document.querySelectorAll('#prompt-textarea, [contenteditable=true]')]
  .filter(e => e.offsetParent).pop();
ed.focus();
// To replace a draft first: document.execCommand('selectAll'); document.execCommand('delete');
const dt = new DataTransfer();
dt.setData('text/plain', text);
ed.dispatchEvent(new ClipboardEvent('paste', { clipboardData: dt, bubbles: true, cancelable: true }));
await new Promise(r => setTimeout(r, 400));
({ len: ed.innerText.length, expected: text.length })   // should match
```

## 4. Send

Before sending, record the turn count. It counts assistant turns only, so it's
0 in a new chat:

```js
document.querySelectorAll('[data-talvt-turn-state]').length
```

Then **real-click** the visible "Send" button (in a conversation, the one in
the reply composer).

## 5. Wait

A turn is done when a new turn exists and its state is `complete`. Don't use
"a Stop button exists": a hidden Stop button is always in the page.

```js
const before = N;   // turn count from step 4
const done = () => {
  const t = [...document.querySelectorAll('[data-talvt-turn-state]')]
    .map(e => e.getAttribute('data-talvt-turn-state'));
  return t.length > before && t.at(-1) === 'complete';
};
const t0 = Date.now();
while (!done() && Date.now() - t0 < 35000) await new Promise(r => setTimeout(r, 2000));
({ done: done(), waited: Math.round((Date.now() - t0) / 1000) })
```

Repeat while `done` is false. Answers that read many sources take a minute or
more, so expect several loops. The page may also show "Worked for Ns" above a
finished answer.

## 6. Read

```js
const t = [...document.querySelectorAll('[data-response-body]')].at(-1).innerText;
({ len: t.length, chunk: t.slice(0, 800) })      // next: t.slice(800, 1600), …
```

```js
[...[...document.querySelectorAll('[data-response-body]')].at(-1).querySelectorAll('a[href]')]
  .map(a => a.href.replace(/[?&]utm_source=chatgpt\.com/, ''))
  .filter((v, i, s) => s.indexOf(v) === i)
```

Citation chips show as stray lines such as `nextjs.org` or `GitHub +1` in the
text. Ignore them and use the links list.

## Follow-ups and new chats

- A follow-up goes in the reply composer of the same conversation, and the
  model can be changed for it (steps 2–5 again).
- A new chat: navigate to `https://chatgpt.com/`. Re-check Chat mode, the
  model and the effort.
