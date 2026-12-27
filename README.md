# Boreallis

Boreallis is an AI receptionist for local businesses. She sits in the corner of a website as a round animated face. A visitor taps her, and she opens into a chat window where they can type or talk. She glows as she speaks.

Built by Nicolas Zapater-Lamadrid for [WebHub Apps](https://webhubapps.com).

**Where she stands today: she looks and sounds finished, but she doesn't have a real brain yet.** Her answers are samples written into the code. The last milestone below fixes that.

## What works and what doesn't

| Part | Status |
| --- | --- |
| Animated face, chat window, phone and computer layouts | Done |
| Typing to her | Done |
| Speaking out loud | Done, with the voice built into the visitor's browser |
| Talking to her | Done, in browsers that support it. The microphone hides itself in the others |
| Real AI answers | Not started. She matches keywords to six sample replies |
| Knowing a business's hours, prices and services | Not started |
| Passing a visitor to a real person | Not started. She says she will, but no message is sent |
| Saving conversations | Not started. A chat is gone when the page reloads |
| Her own name, greeting and quick questions for each business | Not started. They are written into the code for WebHub Apps |

## How she works

1. A visitor types or says something.
2. The message goes to one function, `getReply`, in `boreallis.js`.
3. `getReply` hands back an answer. **Today it picks a sample. This is the only spot where the AI gets connected.**
4. She shows the answer, says it and glows along.

## The last milestone: give her a real brain

She is ready to sell when every box is checked.

- [ ] **Backend:** a small server address, `/api/agent`, that receives the visitor's message and returns an answer. The AI key stays there and never goes in `boreallis.js`, because anyone can read that file.
- [ ] **One AI:** connect one provider first. Others can come later.
- [ ] **One business's facts:** hours, prices, services, address and common questions, kept on the server.
- [ ] **Honest answers:** when the facts don't cover a question, she says so and offers to take a message.
- [ ] **Real handoff:** the visitor's name, contact details and question reach the owner by email or text.
- [ ] **Limits:** a cap on messages per visitor and per month, so nobody can run up the AI bill.
- [ ] **Her words for that business:** its own greeting and quick questions, and the "Prototype with sample replies" note removed.
- [ ] **Real test:** put her on one business's site and ask her 20 questions their customers really ask.

**Not in this milestone:** the Bot Studio, choosing between several AIs, client sign-in and client-supplied API keys. Those can wait until a business is paying for her.

## Questions to answer first

1. Which business tries her first?
2. Which AI answers for her?
3. Where should messages for the owner go: email, text or both?
4. What is the monthly price, and how many messages does it include?

## What's in this folder

| File | What it is |
| --- | --- |
| `boreallis.js` | All of her: design, animation, voice and chat |
| `index.html` | A small demo page to see her on |
| `assets/` | The font, its license and the W logo |

---

# For developers

## Try it

Run `python3 -m http.server 3000` in this folder and visit http://localhost:3000. There is nothing to build or install.

## Add her to a page

```html
<script src="boreallis.js" defer></script>
```

Her styles live in a shadow root, so they don't clash with the page. She uses the `Jakarta` font if the page loads it (see `index.html`), and a system font otherwise.

## Connect the backend

Edit `getReply(message, history)` near the top of the script in `boreallis.js`. Return a string, or `{text, audio}` where `audio` is a URL. A commented-out `fetch('/api/agent')` example is already there.

- `history` is a list of `{role: 'user' | 'agent', text}` and already includes the new message, so don't add it twice.
- If `getReply` throws an error, she apologizes and asks the visitor to try again. `fetch` doesn't throw on a 4xx or 5xx response, so check `r.ok`.
- Audio from another domain needs CORS headers.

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
