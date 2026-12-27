# Boreallis

Boreallis is an AI receptionist for local businesses. She sits in the corner of a website as a round animated face. A visitor taps her, and she opens into a chat window where they can type or talk. She glows as she speaks.

Built by Nicolas Zapater-Lamadrid for [WebHub Apps](https://webhubapps.com).

**Where she stands today: her brain is built and waiting for its API key.** Until the key is added, she tells visitors she isn't connected yet.

## What works and what doesn't

| Part | Status |
| --- | --- |
| Animated face, chat window, phone and computer layouts | Done |
| Typing to her | Done |
| Speaking out loud | Done, with the voice built into the visitor's browser |
| Talking to her | Done, in browsers that support it. The microphone hides itself in the others |
| Real AI answers | Built with Claude Haiku 5.5. Needs the API key and a real test |
| Knowing a business's facts | Done for WebHub Apps, in `api/_business.mjs` |
| Passing a visitor to a real person | Not started. She says honestly that she can't yet |
| Saving conversations | Not started. A chat is gone when the page reloads |
| Her own name, greeting and quick questions for each business | Not started. They are written into the code for WebHub Apps |

## How she works

1. A visitor types or says something.
2. The message goes to one function, `getReply`, in `boreallis.js`.
3. `getReply` sends the chat to `/api/agent`, a small server function that holds the key, knows the business's facts and asks Claude.
4. She shows the answer, says it and glows along.

## The last milestone: give her a real brain

She is ready to sell when every box is checked.

- [x] **Backend:** a small server address, `/api/agent`, that receives the visitor's message and returns an answer. The AI key stays there and never goes in `boreallis.js`, because anyone can read that file.
- [ ] **One AI:** Claude Haiku 5.5 is wired in. Add the key to finish.
- [x] **One business's facts:** WebHub Apps, taken from its website.
- [ ] **Honest answers:** when the facts don't cover a question, she says so. Offering to take a message comes with the handoff below.
- [ ] **Real handoff:** the visitor's name, contact details and question reach the owner by email or text.
- [ ] **Limits:** 8 messages a minute and 80 a day per visitor, and 1,000 a day in total, are built in. They are approximate, so also set a monthly spending limit on the AI account and a rate limit in the hosting firewall.
- [ ] **Her words for that business:** its own greeting and quick questions, and the "Prototype with sample replies" note removed.
- [ ] **Real test:** put her on one business's site and ask her 20 questions their customers really ask.

**Not in this milestone:** the Bot Studio, choosing between several AIs, client sign-in and client-supplied API keys. Those can wait until a business is paying for her.

## Decisions

- **First business:** WebHub Apps.
- **AI:** one main AI, Claude Haiku 5.5. A backup and a weekly review can come later.
- **Still open:** where messages for the owner go, and the monthly price.

## What's in this folder

| File | What it is |
| --- | --- |
| `boreallis.js` | All of her: design, animation, voice and chat |
| `api/agent.mjs` | Her brain: the server function that talks to Claude |
| `api/_business.mjs` | Her facts. Edit this for each business |
| `index.html` | A small demo page to see her on |
| `assets/` | The font, its license and the W logo |

---

# For developers

## Try it

Run `python3 -m http.server 3000` in this folder and visit http://localhost:3000. There is nothing to build or install. Her answers need the server function, so on a plain local server she apologizes instead of answering.

## Add her to a page

```html
<script src="boreallis.js" defer></script>
```

Her styles live in a shadow root, so they don't clash with the page. She uses the `Jakarta` font if the page loads it (see `index.html`), and a system font otherwise.

## Connect her brain

1. Copy `boreallis.js` and the `api` folder into the website's project on Vercel.
2. Edit `api/_business.mjs` with that business's facts.
3. Add `ANTHROPIC_API_KEY` to the project's environment variables in Vercel, marked as sensitive. Never put it in a file.
4. Redeploy.

`POST /api/agent` takes `{history: [{role: 'user' | 'agent', text}]}` and returns `{text}`. It only answers the website it is hosted on, reads the last 12 messages and trims each to 1,000 characters. Errors: 400 bad request, 403 another website, 413 too long, 429 over the limit, 502 the AI failed, 503 no key yet. Logs never include what visitors write.

`getReply(history)` in `boreallis.js` may also return `{text, audio}` where `audio` is a URL. Audio from another domain needs CORS headers.

## Controls

| Call | What it does |
| --- | --- |
| `Boreallis.open()` / `Boreallis.close()` | Opens or closes the card |
| `Boreallis.setBadge(3)` | Shows 3 new messages; 0 clears it |
| `Boreallis.say(text, audio)` | Makes her say something |
| `Boreallis.setState('thinking')` | `idle`, `listening`, `thinking` or `speaking` |
| `Boreallis.setLevel(0.6)` | Sets the glow, from 0 to 1 |
| `Boreallis.connectStream(stream)` / `disconnectStream()` | The glow follows a live voice stream |

Without `audio`, she uses the browser's own voice and the glow follows an estimated rhythm.
