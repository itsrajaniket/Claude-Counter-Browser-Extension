# How Token Tracker for Claude Works (In Detail)

This extension, **Token Tracker for Claude**, is a browser extension designed to enhance the Claude.ai user interface by adding useful metrics that aren't natively visible. Specifically, it shows:
1. **Approximate Token Count:** How many tokens your current conversation is using.
2. **Cache Timer:** A countdown for how long your context is cached (cached messages are much cheaper/faster).
3. **Usage Bars:** Progress bars for your 5-hour session limits and 7-day weekly usage, along with timers for when they reset.

Here's a complete breakdown of how the extension is built, its architecture, and how it works behind the scenes:

## The Architecture (Content Script vs. Injected Script)
Browser extensions operate in an "Isolated World" for security. This means a normal content script can read the DOM (the visual elements on the page), but it **cannot** directly intercept the website's network requests or read its internal Javascript variables.

To get around this limitation and intercept Claude's network traffic, the extension uses a classic two-part "Bridge" pattern:
* **The Content Scripts (`src/content/*.js`):** These run in the extension's isolated world. They read the URL, build the UI (progress bars, text), and interact safely with the browser DOM.
* **The Injected Script (`src/injected/bridge.js`):** The content script injects this directly into Claude.ai's main page environment by creating a `<script>` tag (allowed via `web_accessible_resources` in `manifest.json`). This script runs as if Claude's own developers wrote it, giving it full access to the page's internal functions.

These two worlds communicate with each other by passing messages back and forth using `window.postMessage`. 

## 1. How `injected/bridge.js` Intercepts Data (The "Spy")
The injected script is essentially a spy. It "Monkey-Patches" (overrides) built-in browser functions to see what Claude is doing:

* **Intercepting Network Requests (`window.fetch`):** It wraps the browser's native `fetch` command. Every time the Claude web app tries to get data from the server, the extension looks at the URL:
  * If it sees a request to `/completion`, it knows Claude is starting to generate a response.
  * If it sees a `/chat_conversations/` request, it intercepts the returned JSON (the conversation history/tree) to calculate token lengths later.
  * It also spies on the streaming response (`event-stream`) to catch `"message_limit"` updates in real-time as Claude streams text back to you.
* **Intercepting Navigation (`history.pushState` & `replaceState`):** Because Claude.ai is a Single Page Application (SPA), clicking a link doesn't actually reload the page. To know when you change chats, the script wraps the browser's history API and broadcasts a custom `cc:urlchange` event anytime the URL changes.

## 2. How `main.js` Coordinates Everything (The "Brain")
Inside the extension's safe space (`src/content/main.js`), the main orchestrator pieces everything together:
* **Initialization:** It listens for the URL changes sent by the spy. Once the URL changes to a chat, it grabs the `Conversation ID` from the URL.
* **Fetching Data:** It asks the `bridge-client` to go fetch data. Specifically, it requests your current API limits from `https://claude.ai/api/organizations/.../usage` which returns data about your 5-hour and 7-day usage limits.
* **Tick Loop:** It runs a loop every 1 second (`setInterval(tick, 1000)`) to ensure the cache countdowns and limit reset timers constantly update on the screen.

## 3. How `tokens.js` and Tokenization Works (The "Math")
To estimate how much "space" you are taking up, the extension needs to count tokens. You'll notice `manifest.json` loads `src/vendor/o200k_base.js`. This is a pre-calculated token dictionary (often associated with OpenAI's tiktoken models, but is a good open-source standard for approximating LLM tokens).
* When the interceptor fetches the raw conversation tree JSON, `main.js` passes it to `tokens.js`.
* `tokens.js` parses the raw text of the messages and runs it through this generic tokenizer algorithm to sum up the tokens. It subtracts standard invisible system prompts and hands the total count (e.g., `~12,000 tokens`) to the UI.

## 4. How `ui.js` Renders the Interface (The "Face")
This file is purely dedicated to putting things on your screen without breaking Claude's own design.
* It defines a `CounterUI` class that programmatically creates `div` and `span` elements.
* It uses `MutationObserver` (a tool that watches the DOM for changes) to wait until Claude's chat menu and model selector dropdown load on the screen.
* Once they load, it creatively "attaches" its own UI elements next to them. 
* It constantly updates CSS widths (`width: 45%`) on the progress bars based on the percentage of your usage (from the `/usage` api call), and turns them **Red** (`cc-warn`) or **Faded** (`cc-full`) if you get too close to the limit.

**In summary:** It injects a script into the page to actively spy on your network traffic and navigation. It captures the raw data Claude's servers send you, does math on it (like counting tokens), formats it into neat progress bars and timers, and forces those elements onto the webpage's toolbar.
