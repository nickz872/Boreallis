# Boreallis

A floating customer service agent for voice and text. She sits in the corner as a round profile picture with a chat badge, opens into a glass card, and glows as she speaks.

## Try it

Run `python3 -m http.server 3000` in this folder and visit http://localhost:3000. There is nothing to build or install.

## Add her to a page

```html
<script src="boreallis.js" defer></script>
```

Her styles live in a shadow root, so they don't clash with the page. She uses the `Jakarta` font if the page loads it (see `index.html`), and a system font otherwise.

## Connect your backend

Replies are samples for now. Edit `getReply(message, history)` near the top of `boreallis.js` and return a string, or `{text, audio}` where `audio` is a URL. Keep API keys on your server, never in this file. Audio from another domain needs CORS headers.

## Controls

| Call | What it does |
| --- | --- |
| `Boreallis.open()` / `Boreallis.close()` | Opens or closes the card |
| `Boreallis.setBadge(3)` | Shows 3 new messages; 0 clears it |
| `Boreallis.say(text, audio)` | Makes her say something |
| `Boreallis.setState('thinking')` | `idle`, `listening`, `thinking` or `speaking` |
| `Boreallis.setLevel(0.6)` | Sets the glow, from 0 to 1 |
| `Boreallis.connectStream(stream)` / `disconnectStream()` | The glow follows a live voice stream |

Without `audio`, she uses the browser's own voice and the glow follows an estimated rhythm. The microphone button only shows in browsers with speech recognition.
