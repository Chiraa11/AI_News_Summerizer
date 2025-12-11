# AI News Summarizer

A small sample app that extracts article text from a URL and summarizes it using an LLM.

This repository contains a Vite React frontend in `fronted/vite-project/`. The app tries to extract article text using a reader service and then summarizes the text with an LLM.

This README explains how to set up and run the frontend, how to add an OpenAI API key, and recommended optional server-side proxy to avoid CORS and site-blocking issues (e.g., HTTP 451). It also covers troubleshooting steps.

---

## Table of contents

- Project overview
- Requirements
- Frontend: setup & run (Vite)
- Environment variables
- How article fetching works (Jina reader, fallback)
- Optional: local server-side proxy (recommended)
- Troubleshooting
- Security & production notes
- Next steps & improvements

---

## Project overview

- Frontend: `fronted/vite-project/` (React + Vite)
- The app extracts article text from the given URL, then sends the text to an LLM to produce a short summary.
- The project may use one of several LLM backends; by default the current code attempts to call a reader (r.jina.ai) and (depending on edits) may call an LLM provider. See `fronted/vite-project/src/App.jsx` for the exact behavior.

---

## Requirements

- Node.js (v16+ recommended)
- npm (or yarn)
- Windows PowerShell (the instructions below use PowerShell syntax)

---

## Frontend: setup & run

1. Open a PowerShell terminal and go to the frontend folder:

```powershell
cd C:\Users\chira\Desktop\AI_News_Summerizer\fronted\vite-project
```

2. Install dependencies:

```powershell
npm install
```
 # AI News Summarizer

AI News Summarizer is a small developer sample that extracts article text from a URL and summarizes it using a large language model. The project includes a Vite + React frontend and an optional server-side proxy pattern you can run locally to avoid CORS and site-blocking issues.

This README gives step-by-step setup and troubleshooting guidance (PowerShell-friendly). It also includes an example server proxy and suggestions for deploying this safely in production.

---

## Table of contents

- Project overview
- Repository layout
- Requirements
- Quick start (frontend)
- Environment variables and API keys
- How article fetching works (reader + fallback)
- Optional: local proxy (full example + Readability)
- Running frontend + server concurrently
- Troubleshooting (CORS, HTTP 451, empty output)
- Development notes and tests
- Security & production recommendations
- Contributing
- License

---

## Project overview

- Frontend: `fronted/vite-project/` (React + Vite)
- Purpose: paste a news/article URL, extract the article text, and produce a short summary.
- Fetcher: the frontend uses a reader (r.jina.ai) and may fall back to a public CORS proxy. For reliability you should run a local server proxy which fetches pages server-side and optionally runs a readability extractor.

---

## Repository layout

Top-level important files / folders:

- `fronted/vite-project/` — the React + Vite frontend
  - `src/App.jsx` — main UI and fetch / summarize logic
  - `index.html`, `package.json`, etc.
- `server/` (optional) — recommended place for a small node proxy (not created by default)
- `README.md` — this file

---

## Requirements

- Node.js v16+ (LTS recommended)
- npm (or yarn)
- Windows PowerShell (instructions below use PowerShell)

---

## Quick start — frontend

1. Open PowerShell and change to the frontend folder:

```powershell
cd C:\Users\chira\Desktop\AI_News_Summerizer\fronted\vite-project
```

2. Install dependencies:

```powershell
npm install
```

3. Start the dev server:

```powershell
npm run dev
```

Open the URL Vite reports (usually `http://localhost:5173`).

---

## Environment variables and API keys

This project may be configured to call different LLM backends (Google Gemini or OpenAI) depending on edits to `src/App.jsx`.

- If using OpenAI, create `.env.local` in `fronted/vite-project/`:

```
VITE_OPENAI_API_KEY=sk-REPLACE_WITH_YOUR_KEY
```

- If using Google Generative API (Gemini), the example code currently expects a key set as a constant in `App.jsx` (search for `GEMINI_KEY`). You can replace that with a safer server-side approach or modify `App.jsx` to read from an env var (not recommended for public builds).

Important: Do NOT commit real keys. Add `.env.local` to `.gitignore`.

---

## How article fetching works

The frontend implements a small strategy to fetch article text:

1. Jina Reader (`https://r.jina.ai/<url>`) — returns plain/markdown version of the article in many cases. Fast and convenient but some domains block anonymous access (HTTP 451) or show partial content.
2. Fallback proxy (AllOrigins) — `https://api.allorigins.win/raw?url=<url>` — public and simple but may be rate-limited/unreliable.
3. Recommended: run a local server proxy that fetches the page server-side and optionally extracts the article using readability — this is the most robust approach.

The app's `fetchArticleContent` now surfaces richer error information (HTTP status, truncated response body) to help debug failures.

---

## Optional: local proxy (recommended)

Running a small server-side proxy is the recommended fix for CORS, geo-blocks, and anonymous-reader blocks. Below are two example server implementations you can use.

1) Minimal JSON proxy (returns raw HTML/text)

Create `server/server.js` with this content:

```javascript
// server/server.js
const express = require('express');
const cors = require('cors');
const helmet = require('helmet');
const rateLimit = require('express-rate-limit');
const fetch = (...args) => import('node-fetch').then(({ default: f }) => f(...args));

const app = express();
app.use(helmet());
app.use(cors({ origin: ['http://localhost:5173'] }));
app.use(rateLimit({ windowMs: 60 * 1000, max: 30 }));

app.get('/api/fetch', async (req, res) => {
  const { url } = req.query;
  if (!url) return res.status(400).json({ error: 'Missing url parameter' });

  try {
    const parsed = new URL(url);
    const resp = await fetch(parsed.toString(), { headers: { 'User-Agent': 'AI-News-Summarizer/1.0' }, redirect: 'follow' });
    const body = await resp.text();
    return res.json({ status: resp.status, statusText: resp.statusText, contentType: resp.headers.get('content-type'), body });
  } catch (err) {
    console.error('proxy error', err && err.message);
    return res.status(500).json({ error: 'Failed to fetch URL', message: err && err.message });
  }
});

const port = process.env.PORT || 3001;
app.listen(port, () => console.log(`Proxy server listening on http://localhost:${port}`));
```

Install and run (PowerShell):

```powershell
npm init -y
npm install express cors helmet express-rate-limit node-fetch
# create server.js with the code above, then run:
node server.js
```

2) Optional: add Readability (cleaner article extraction)

If you want the proxy to return the cleaned article text rather than raw HTML, you can integrate `jsdom` and `@mozilla/readability` in `server/server.js`:

```javascript
const { JSDOM } = require('jsdom');
const { Readability } = require('@mozilla/readability');

// inside the successful fetch block (after getting `body`):
const dom = new JSDOM(body, { url: parsed.toString() });
const article = new Readability(dom.window.document).parse();
return res.json({ status: resp.status, title: article?.title, excerpt: article?.excerpt, content: article?.textContent });
```

Install the extra packages:

```powershell
npm install jsdom @mozilla/readability
```

This produces a JSON payload with cleaned article text that the frontend can display and summarize.

---

## Running frontend + proxy together

Open two terminals (PowerShell):

- Terminal A: start the proxy

```powershell
cd C:\Users\chira\Desktop\AI_News_Summerizer\server
node server.js
```

- Terminal B: start the frontend

```powershell
cd C:\Users\chira\Desktop\AI_News_Summerizer\fronted\vite-project
npm run dev
```

The frontend will attempt `/api/fetch?url=...` (relative path) first; with the server running on a different port you may need to adjust CORS origin in `server.js`.

---

## Troubleshooting

- "TypeError: Failed to fetch": often a CORS or network error. Try running the local proxy and re-testing.
- HTTP 451 in error message: indicates the reader or origin blocked anonymous access. Open the URL in a browser to confirm. The server proxy can sometimes fetch it, but some sites actively block scrapers.
- Empty or short article content: try the URL in the browser or use the Readability extraction on the server proxy to see if the article was detected.
- OpenAI or Gemini API errors: ensure your API key is valid and not exposed publicly. For OpenAI, set `VITE_OPENAI_API_KEY` and restart Vite.

Log output: check the browser console and the server logs (if running the proxy) for helpful diagnostics.

---

## Development notes & tests

- The repo does not include automated tests by default. Add unit tests for the fetch and summarization flows if you plan to productionize.
- Consider adding E2E tests that run against a stable test page (hosted HTML) to validate summarization behavior.

---

## Security & production recommendations

- Never store API secrets in frontend source or `.env` files that are shipped with the build. Use a backend to call LLM APIs.
- Add authentication and rate-limiting to any public proxy endpoints.
- Sanitize and validate incoming `url` parameters strictly on any proxy.

---

## Contributing

Contributions welcome. Open a PR with a clear description and tests where relevant. Keep secrets out of commits.

---

## License

This sample is provided as-is. Add a proper license if you plan to publish or share it publicly.

---

If you want, I can add the `server/server.js` file, `server/package.json`, and a `.env.local.example` for the frontend; or switch the frontend to use OpenAI by default. Tell me which of these you'd like me to add and I will create them.

