# Driving gemini.google.com

Open `https://gemini.google.com/app?hl=en` to get the English UI, which the
labels below assume. With `?hl=pl` the same controls carry Polish labels; both
are listed. If a selector stops matching, fall back to locating the element
by description in a page snapshot or screenshot, then update this file.

The verbs **navigate**, **real-click**, **press**, and **run** (a JS snippet)
map to your browser tool's commands in [browser.md](browser.md).

## Labels

| English (`hl=en`) | Polish (`hl=pl`) |
|---|---|
| Open mode picker, currently Neon High | Otwórz selektor trybu, obecnie Neon Rozszerzony |
| Deeper analysis · 4 Neon | Pogłębiona analiza · 4 Neon |
| Thinking level → Low / Medium / **High** | Poziom myślenia → Podstawowy / Średni / **Rozszerzony** |
| Send message | Wyślij wiadomość |
| Stop response | Zatrzymaj odpowiedź |

"Neon Rozszerzony" and "Neon High" are the same setting: model 4 Neon at the
highest thinking level.

## 1. Model and thinking level

The mode button's `aria-label` states the current setting, so read it first:

```js
[...document.querySelectorAll('button')]
  .map(b => b.getAttribute('aria-label') || '')
  .find(l => /mode picker|selektor trybu/i.test(l))
// "Open mode picker, currently Neon High" → nothing to change
```

To change it:

1. **Real-click** the "Open mode picker" button. With some tools a JS
   `.click()` on it does nothing (see browser.md, Tool limits).
2. While it's open, every option is in the DOM, including the thinking-level
   submenu, and a JS click selects it. The menu closes after each pick, so
   reopen it (step 1) before the second one.

   ```js
   await new Promise(r => setTimeout(r, 500));
   const it = [...document.querySelectorAll('gem-menu-item[role=menuitemradio]')]
     .find(e => /^(Deeper analysis|Pogłębiona analiza)/.test(e.innerText.trim()));
     // thinking level: /^(High|Rozszerzony)/
   it?.click();
   !!it
   ```

3. Read the `aria-label` again to confirm.

This setting is the account's default for new chats. If you change it, put it
back when you're done.

## 2. Insert the prompt

```js
const text = `...your brief...`;
const ed = document.querySelector('rich-textarea .ql-editor');
ed.focus();
const dt = new DataTransfer();
dt.setData('text/plain', text);
ed.dispatchEvent(new ClipboardEvent('paste', { clipboardData: dt, bubbles: true, cancelable: true }));
await new Promise(r => setTimeout(r, 500));
({ len: ed.innerText.length, expected: text.length })
```

The editor turns lines into paragraphs, so `len` comes out a few characters
off `expected` in either direction (about 1% for a long brief). That's fine.
Far under means the paste failed.

## 3. Send

**Real-click** the "Send message" button. Record
`document.querySelectorAll('model-response').length` first.

## 4. Wait

Gemini is busy while a **visible** Stop button is shown. The Stop button
disappears before the answer has finished rendering, so done means: not busy,
the new answer has text, **and its length is the same on two polls in a row**.

```js
const before = N;   // model-response count from step 3
const busy = () => [...document.querySelectorAll('button')]
  .some(b => /Stop response|Zatrzymaj/.test(b.getAttribute('aria-label') || '') && b.offsetParent);
const all = () => document.querySelectorAll('model-response');
const text = () => all().length > before
  ? [...all()].at(-1).querySelector('message-content')?.innerText || '' : '';
let prev = -1, stable = false;
await new Promise(r => setTimeout(r, 3000));
const t0 = Date.now();
while (!stable && Date.now() - t0 < 35000) {
  await new Promise(r => setTimeout(r, 2500));
  const len = text().length;
  stable = !busy() && len > 0 && len === prev;
  prev = len;
}
window.__ans = text();
({ done: stable, len: window.__ans.length, status: [...all()].at(-1)?.innerText.slice(0, 150) })
```

Call it again until `done` is true, and don't batch slice reads with a wait
that may not have finished. On a high thinking level Gemini may not create the
new `model-response` for a minute or more, so `status` still shows the
previous answer. That means it is still thinking, not stuck. A finished
answer's `status` begins with just the header ("Gemini said" / "Treść
wiadomości Gemini"). Answers often end with an offer ("Want me to draft…?")
followed by a stray "Yes"; ignore both.

While it works, `status` shows the current step ("Searching the web",
"Finding the current stable software release"). On the highest thinking level
a reply usually takes 30 s – 3 min. **If the same status line stays for more
than about 5 minutes, the turn has stalled.** **Real-click** the "Stop response" button and send the message in a new chat. In Research mode, resend the same
brief. In Consult mode, follow "Moving to a new chat" in consult.md. Stalls
happen both when a chat has used up its search calls and on long reasoning
turns that need no search.

## 5. Read

The wait loop stored the answer in `window.__ans`. Read it in slices, one
JS call each (batch them if your tool can):

```js
window.__ans.slice(0, 800)      // then slice(800, 1600), slice(1600, 2400), …
```

```js
[...[...document.querySelectorAll('model-response')].at(-1).querySelectorAll('a[href]')]
  .map(a => a.href)
  .filter((v, i, s) => s.indexOf(v) === i && !v.includes('google.com/search'))
```

Check the first lines of the answer for "could not search", "0 search calls
remaining", or "tool-call limit". Gemini says this plainly and then answers
from memory. Treat everything after it as unverified, and resend the brief in a
new chat.

## New chat

Navigate to `https://gemini.google.com/app?hl=en`. Each new chat gets a fresh
search budget.
