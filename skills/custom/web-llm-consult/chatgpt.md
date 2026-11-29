# Driving chatgpt.com

Tested on the Work-mode UI (model menu with GPT-6.2 Sol / Astra and a 5-step
effort slider). If a selector stops matching, fall back to locating the element
by description in a page snapshot or screenshot, then update this file.

The verbs **navigate**, **real-click**, **press**, and **run** (a JS snippet)
map to your browser tool's commands in [browser.md](browser.md).

## 1. Work mode

Sol and Astra are listed only in **Work** mode. Check the toggle:

```js
[...document.querySelectorAll('button[aria-pressed]')]
  .filter(b => b.offsetParent && ['Chat', 'Work'].includes(b.innerText.trim()))
  .map(b => b.innerText.trim() + ':' + b.getAttribute('aria-pressed'))
// want ["Chat:false", "Work:true"]
```

If it says `Work:false`, **real-click** the "Work" toggle. Work mode usually sticks across chats, but not always,
so check it every time.

Model names in the snippets below are examples. Use the names in the SKILL.md
role table.

## 2. Model and effort

First read the current label, and note it so you can restore it at the end:

```js
[...document.querySelectorAll('button[aria-label="Select ChatGPT model"]')]
  .filter(b => b.offsetParent).pop()
  .innerText.split('\n').slice(0, 2)
// e.g. ["GPT-6.2 Sol", "High"]
```

The button's hidden text goes on to list more effort names (None, Minimal, …,
Ultra, Persistent). Only the first two lines matter.

The popover opens only on a **real click**. A JS `.click()` on the button does
nothing. In a conversation there are two "Select ChatGPT model" buttons; use the
visible one in the reply composer.

1. **Real-click** the visible "Select ChatGPT model" button.
   It opens an **effort popover** ("Select effort"): the effort name, a
   "GPT-6.2 Sol ›" row, and the slider. The page holds many `[role=menu]`
   elements, so locate this popover through its visible slider.
2. **Only if the model is wrong,** pick it. The model radios belong to the same
   popover (behind the "GPT-6.2 Sol ›" row), and a JS click works even while
   they're out of sight:

   ```js
   const pop = () => [...document.querySelectorAll('[role=slider]')]
     .find(s => s.offsetParent)?.closest('[role=menu]');
   [...pop().querySelectorAll('[role=menuitemradio]')]
     .find(e => e.innerText.trim().startsWith('GPT-6.2 Astra'))   // or 'GPT-6.2 Sol'
     .click();
   await new Promise(r => setTimeout(r, 600));
   !!pop()   // popover still open
   ```

3. Focus the visible slider and read it:

   ```js
   const s = [...document.querySelectorAll('[role=slider]')].find(s => s.offsetParent);
   s.focus();
   ({ now: s.getAttribute('aria-valuenow'),
      status: [...s.closest('[role=menu]').querySelectorAll('[role=status]')]
        .map(e => e.innerText).find(Boolean) })
   ```

4. Switching models **resets effort** (to Light or Medium, depending on the
   model). Move the focused slider by **pressing** `ArrowRight` /
   `ArrowLeft`, one press per step:

   | `aria-valuenow` | Effort |
   |---|---|
   | 0 | Light |
   | 1 | Medium |
   | 2 | High |
   | 3 | Extra High |
   | 4 | Max |

   Press `(target - now)` times. The visible status reads e.g.
   "Extra High, 4 of 5." after each press.
5. **Press** `Escape` to close the popover, then read the label again
   (first snippet above) to confirm, e.g. `["GPT-6.2 Astra", "Extra High"]`.

When you're done, restore the label you noted, in a new chat
(`https://chatgpt.com/`). Model and effort stick across chats.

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
more, so expect several loops. The page also shows "Worked for Ns" above a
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
- A new chat: navigate to `https://chatgpt.com/`. Re-check Work mode and
  the model label.
