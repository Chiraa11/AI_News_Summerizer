# AI News Summarizer 📰🤖

Ever found a great article but didn't have the time to read the whole thing? This app is a developer sample designed to fix that. It extracts the core text from any URL and uses an LLM (OpenAI or Gemini) to give you a concise "TL;DR" in seconds.

## 📂 Project Structure
* **fronted/vite-project/**: The React + Vite dashboard.
* **server/**: (Optional) A Node.js proxy to help bypass CORS and site-blocking issues.

---

## 🚀 Quick Start (Frontend)

1.  **Navigate to the project folder:**
    Open PowerShell and head into the frontend directory:
    ```powershell
    cd C:\Users\chira\Desktop\AI_News_Summerizer\fronted\vite-project
    ```

2.  **Install dependencies:**
    ```powershell
    npm install
    ```

3.  **Launch the app:**
    ```powershell
    npm run dev
    ```
    Follow the local link provided (usually `http://localhost:5173`).

---

## 🔑 API Keys & Environment Variables

The app needs a "brain" to summarize the text.

1.  Create a file named `.env.local` in `fronted/vite-project/`.
2.  Add your OpenAI key:
    ```text
    VITE_OPENAI_API_KEY=your_sk_key_here
    ```
3.  **Important:** If you are using Google Gemini, you can set the key directly in `App.jsx` (look for `GEMINI_KEY`), but remember to never commit real keys to a public repository!

---

## 🛠 How Article Fetching Works

Fetching article text from a browser is tricky because many sites block "bot-like" behavior. This app uses a tiered strategy:

1.  **Jina Reader (r.jina.ai):** Our primary choice. It converts URLs into clean Markdown.
2.  **AllOrigins Fallback:** A public CORS proxy used if Jina is blocked.
3.  **Local Proxy (Recommended):** By running the included server, you can fetch pages server-side, which is much more reliable and avoids "HTTP 451" or CORS errors.

---

## 🛡 Running the Local Proxy (The Pro Way)

If you find that many sites are blocking your requests, run the server-side proxy:

1.  Navigate to the `server/` folder.
2.  Install the proxy requirements:
    ```powershell
    npm install express cors helmet jsdom @mozilla/readability node-fetch
    ```
3.  Start the proxy:
    ```powershell
    node server.js
    ```
4.  The frontend is pre-configured to check for this proxy to handle "hard-to-reach" articles.

---

## 📑 Troubleshooting

* **"TypeError: Failed to fetch":** This is usually a CORS error. Starting the local proxy server usually fixes this.
* **HTTP 451 Error:** This means the website is blocking anonymous scrapers. Use the local proxy to mimic a real browser request.
* **Empty Output:** Some websites are built entirely in JavaScript (SPAs). If the reader can't find the main text, the AI won't have anything to summarize.

---

## 🔒 Security & Production Tips

* **Protect your Keys:** In a real-world app, never call LLM APIs directly from the frontend. Always route them through your backend to keep your API keys hidden.
* **Rate Limiting:** The included server example includes basic rate limiting to prevent abuse.

---

## 💡 Future Improvements
- [ ] Support for PDF uploads.
- [ ] Multi-language summary support.
- [ ] Integration with Slack or Discord webhooks.

---
*Developed as a sample project for AI-powered web extraction.*