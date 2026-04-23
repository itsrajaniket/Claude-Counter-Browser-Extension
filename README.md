# Claude Counter

A minimal, privacy-first browser extension for Claude.ai that brings absolute transparency to your token usage and rate limits. 

Claude's interface hides critical optimization metrics like context window usage, message limits, and cache expiry. **Claude Counter** solves this by injecting a native-feeling UI directly into the chat header, providing real-time token tracking, exact 5-hour/7-day API usage bars, and countdowns for your 5-minute context cache. 

**Value Proposition:** Take control of your Claude session by seeing exactly how many tokens you are burning, how much of your usage limit remains, and precisely when your context cache will expire.

---

## 2. Live Demo & Visuals

[Live Demo Link (Placeholder)](#)

### Previews
![Dashboard View](./screenshot.png)
*(Replace/Add more screenshots as needed)*

---

## 3. Tech Stack & Choices

| Technology | Version | Why Chosen |
|------------|---------|------------|
| Vanilla Javascript | ES6+ | Completely avoids build-step overhead, ensures maximum performance, and keeps the extension bundle incredibly lightweight. |
| Manifest V3 | v3 | Modern, mandatory standard for secure browser extensions ensuring long-term compatibility across Chromium and Firefox. |
| gpt-tokenizer (o200k_base) | N/A | Provides an open-source, local token approximation algorithm that runs directly in the browser without making external API calls. |
| CSS Variables | Level 3 | Allows the injected UI to seamlessly adapt to Claude.ai's native Dark and Light mode themes organically. |
| Web APIs (MutationObserver, Proxy) | Native | Ideal for attaching elements reliably within a complex, highly dynamic React Single Page Application (SPA). |

---

## 4. Core Features

- ⭐ **Local Token Counting Pipeline:** Intercepts Claude's raw conversation tree JSON responses and parses them locally via a custom TokenCache and the `o200k_base` logic. Skips non-countable content (like `thinking` and `image` types) to provide a highly accurate context token approximation.
- ⭐ **Context Cache Timer:** Automatically calculates the 5-minute cache lifespan from the last `assistant` message. Displays a real-time countdown so users know when their context gets dumped and becomes expensive to re-process.
- **Native Usage Bars:** Spies on Claude's internal `message_limit` Server-Sent Events (SSE) and `/usage` endpoints to plot accurate 5-hour session and 7-day weekly usage limit bars. 
- **Time-to-Reset Countdowns:** Calculates exact reset times from API payload timestamps and provides a rolling countdown (e.g., `resets in 2h 15m`).
- **Seamless UI Engine:** Injects non-destructive, responsive UI elements (mini progress bars, hovering tooltips) by anchoring to existing Claude toolbar elements. 
- **Privacy-Isolated Architecture:** Operates entirely locally. The extension never contacts external servers or telemetry; it simply "reads" the encrypted traffic between your browser and Claude.

---

## 5. Project Structure

```text
claude-counter/
├── manifest.json              # Extension permissions and configurations
├── HOW_IT_WORKS.md            # Detailed architectural documentation
├── src/
│   ├── content/               # Isolated world scripts (UI, state, logic)
│   │   ├── constants.js       # Global DOM selectors, constants, and theme colors
│   │   ├── main.js            # Primary orchestrator for URL changes and polling
│   │   ├── ui.js              # DOM manipulation, tooltips, and progress bars
│   │   ├── tokens.js          # Token counting math and content filtering logic
│   │   └── bridge-client.js   # Secure messaging client to talk to injected bridge
│   ├── injected/              # Scripts injected into the main page context
│   │   └── bridge.js          # Network/History fetch interceptor ("Monkey-patcher")
│   ├── vendor/
│   │   └── o200k_base.js      # Token dictionary library
│   └── styles.css             # Extension-specific styling and CSS variables
└── icons/                     # Extension icon assets
```

### Key Folders & Files
- **`src/injected/bridge.js`**: The "Spy" that lives alongside Claude's code to override `fetch` and intercept streaming response data.
- **`src/content/main.js`**: The "Brain" that manages the 1-second interval loop updating the UI countdowns and coordinating data fetches.
- **`src/content/ui.js`**: The "Face" containing `CounterUI`, which carefully renders HTML elements into Claude's React DOM structure.

---

## 6. State Management & Data Flow

State in this architectural pattern is fundamentally decentralized, heavily relying on DOM events, `window.postMessage`, and closure variables inside `main.js`. 

**Critical Global State (`main.js`):**
- `usageState`: Stores the raw, normalized snapshots of the user's 5-hour and 7-day API utilization limits.
- `usageResetMs`: Cached, parsed UNIX timestamps dictating when the current usage windows reset.
- `currentConversationId`: Tracks the active chat session by scraping the SPA URL path.

**Step-by-Step Data Flow (Sending a Message):**
1. **Action:** The user types a message and hits send.
2. **Intercept:** The page's network layer calls `window.fetch`. `src/injected/bridge.js` intercepts this call. It detects a `POST` to `/completion` and immediately broadcasts a `cc:generation_start` event via `window.postMessage` to the isolated world.
3. **Pending UI:** `main.js` hears the event and calls `ui.setPendingCache(true)` which grays out the context cache timer.
4. **Stream Parsing:** As the network response streams back, `bridge.js` parses the `event-stream` text chunks looking for `message_limit` updates. If found, it emits a `cc:message_limit` event.
5. **Tree Intercept:** When the message finishes, Claude's app naturally requests the updated chat tree (`/chat_conversations/...`). `bridge.js` intercepts the JSON response, clones it, and broadcasts `cc:conversation`.
6. **Token Math:** `main.js` passes the parsed conversation to `tokens.js`. `tokens.js` strips out invisible thoughts, runs the remaining text through `o200k_base.js`, and caches the hashes.
7. **Render:** `ui.js` receives the updated token count and the timestamp of the new assistant message, rescales the token progress bar, and re-starts the 5.00-minute cache countdown timer.

---

## 7. Browser APIs & Technical Highlights

This project utilizes several advanced DOM and Browser capabilities to safely bypass the security limitations inherited by browser extension architectures:

| API / Library | File Location | How It Works & Why Chosen |
|---------------|---------------|---------------------------|
| **`window.fetch` (Monkey Patching)** | `src/injected/bridge.js` | Modifies the native `fetch` object to spy on network requests without blocking them. Chosen because standard Content Scripts cannot read `fetch` streams or JSON responses made by the host page. |
| **`history.pushState`** | `src/injected/bridge.js` | Overrides native browser history tracking. Chosen because Claude is a Single Page Application (SPA), meaning URL changes do not visually "reload" the page. This guarantees we detect when a user switches chats. |
| **`window.postMessage`**| `bridge.js`, `bridge-client.js` | Facilitates secure, cross-boundary communication. Chosen because the 'Injected' script and the 'Content' script operate in completely different security execution environments (Main World vs. Isolated World). |
| **`MutationObserver`** | `src/content/ui.js` | Actively watches the `document.body` for specific elements (like `[data-testid="chat-menu-trigger"]`) to appear in the DOM. Chosen as it is orders-of-magnitude more performant than using `setInterval` to poll for dynamic React rendering. |
| **`crypto.subtle.digest`** | `src/content/tokens.js` | Utilizes the native Web Crypto API to generate SHA-256 hashes of message strings. Used to fingerprint chat bubbles in the `TokenCache` to avoid sluggish recalculation of thousands of tokens every time the tree updates. |

---
**Disclaimer**: This project operates via DOM traversal and network interception; it may require updates if Anthropic alters internal API endpoints or UI class structures.
