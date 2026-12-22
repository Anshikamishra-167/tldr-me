# TL;DR Me 🎚️

> Drag a slider and watch text adapt across five levels of complexity — from a simple, child-friendly explanation to PhD-level academic language.

## Live application

- **Frontend:** [https://tldr-me.vercel.app/](https://tldr-me.vercel.app/)
- **Backend:** `ADD_YOUR_RENDER_SERVICE_URL_HERE`

> Replace the backend placeholder with the exact public URL shown in your Render service dashboard. Do not guess this URL.

## Overview

TL;DR Me is a web application that rewrites user-provided text at a selected reading and technical-complexity level. The user pastes text, moves the complexity slider, and receives a streamed rewrite.

## Complexity levels

| Level | Intended audience | Writing style |
|---|---|---|
| 🧒 5-Year-Old | Young children | Simple words, short sentences, playful comparisons |
| 🎒 Middle School | Ages 12–14 | Everyday language and relatable examples |
| 🎓 College | Undergraduate readers | Structured, analytical, accessible explanations |
| 💼 Expert | Domain specialists | Precise technical vocabulary and information-dense writing |
| 🔬 PhD | Academic readers | Rigorous language, nuanced arguments and domain terminology |

## Features

- **Five complexity levels:** Choose the desired level using the slider.
- **Live rewriting:** The frontend waits briefly after text or slider changes before requesting a rewrite.
- **Streaming output:** The backend forwards model output as Server-Sent Events (SSE), allowing text to appear progressively.
- **Request cancellation:** The frontend uses an `AbortController` to cancel an in-flight request when a newer rewrite is started.
- **Input validation:** The backend rejects text shorter than 10 characters and limits the prompt input to 4,000 characters.
- **Copy output:** Copy the rewritten result from the interface.

## Technology stack

### Frontend
- React 18
- Vite 5
- JavaScript
- Custom debounce hook
- Fetch API, `AbortController` and streaming response reader

### Backend
- Node.js
- Express
- CORS
- Server-Sent Events (SSE)
- Groq Chat Completions API
- Model: `openai/gpt-oss-120b`

## Architecture

```text
User
  |
  v
React + Vite frontend (Vercel)
  |
  | POST /api/rewrite
  | JSON: { "text": "...", "level": 0 }
  v
Express backend (Render)
  |
  | Groq Chat Completions API
  v
openai/gpt-oss-120b
  |
  | streamed model output
  v
Express SSE response
  |
  v
React displays rewritten text progressively
```

## API

### Health check

`GET /health`

A successful response:

```json
{
  "status": "ok",
  "message": "TL;DR Me server is running"
}
```

### Rewrite text

`POST /api/rewrite`

Request body:

```json
{
  "text": "Text to rewrite goes here.",
  "level": 0
}
```

`level` accepts values from `0` to `4`:

- `0` — 5-Year-Old
- `1` — Middle School
- `2` — College
- `3` — Expert
- `4` — PhD

The endpoint streams the response as SSE events. Text chunks are sent as JSON data events; completion is indicated by `data: [DONE]`.

## Run locally

### Prerequisites

- Node.js (LTS recommended)
- npm
- A Groq API key

### 1. Clone the repository

```bash
git clone https://github.com/Anshikamishra-167/tldr-me.git
cd tldr-me
```

### 2. Configure and start the backend

```bash
cd server
npm install
```

Create a `server/.env` file:

```env
GROQ_API_KEY=your_groq_api_key
PORT=3001
```

Start the backend:

```bash
npm start
```

The backend runs locally at `http://localhost:3001`.

### 3. Configure and start the frontend

Open a second terminal:

```bash
cd client
npm install
```

Create or update `client/.env.local`:

```env
VITE_API_URL=http://localhost:3001
```

Start the frontend:

```bash
npm run dev
```

Vite prints the local frontend URL in the terminal (usually `http://localhost:5173`).

## Deployment

### Backend — Render

Create a **Web Service** connected to this GitHub repository with:

| Setting | Value |
|---|---|
| Runtime | Node |
| Branch | `main` |
| Root Directory | `server` |
| Build Command | `npm install` |
| Start Command | `npm start` |

Add this environment variable in the Render dashboard:

```env
GROQ_API_KEY=your_groq_api_key
```

Render supplies the `PORT` environment variable for the running service. After deployment, test `https://YOUR-RENDER-SERVICE-URL/health`.

### Frontend — Vercel

Import the same GitHub repository into Vercel and configure the frontend project:

| Setting | Value |
|---|---|
| Root Directory | `client` |
| Framework | Vite |
| Build Command | `npm run build` |
| Output Directory | `dist` |

Set the following environment variable in Vercel for Production (and Preview if required):

```env
VITE_API_URL=https://tldr-me.onrender.com
```

Replace the example URL with the exact Render service URL. Redeploy the frontend after changing environment variables.

**Frontend configuration note:** The frontend should read the API base URL from `import.meta.env.VITE_API_URL` rather than hardcoding a Render URL in `App.jsx`. For example:

```js
const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:3001'
```

Keep the local URL in `client/.env.local` and configure the production URL in Vercel's Environment Variables.

## Environment variables and security

| Variable | Used by | Purpose |
|---|---|---|
| `GROQ_API_KEY` | Render backend | Authenticates requests to Groq |
| `VITE_API_URL` | Vercel/frontend build | Sets the backend base URL |
| `PORT` | Render backend | Port provided by the hosting platform |

- Never commit API keys or secrets to GitHub.
- Keep `GROQ_API_KEY` only in the backend environment (Render or local `server/.env`).
- Do not expose the Groq key through frontend code or a `VITE_` variable.
- Keep `.env`, `.env.local` and other secret-bearing files out of version control.

## Project structure

```text
tldr-me/
├── client/
│   ├── src/
│   │   ├── components/
│   │   │   ├── ComplexitySlider.jsx
│   │   │   ├── OutputBox.jsx
│   │   │   └── TextInput.jsx
│   │   ├── constants/
│   │   │   └── levels.js
│   │   ├── hooks/
│   │   │   └── useDebounce.js
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── index.html
│   └── package.json
├── server/
│   ├── routes/
│   │   └── rewrite.js
│   ├── index.js
│   └── package.json
└── README.md
```

## Known hosting limitation

Render free web services can spin down after inactivity. The first request after an idle period may take noticeably longer while the service starts again. This is a hosting-plan limitation, not necessarily an application error.

## Author

**Anshika Mishra**  
B.Tech — Computer Science & Engineering (Cybersecurity & Digital Forensics), VIT Bhopal

- [Portfolio](https://anshikamishraportfolio.vercel.app/)
- [LinkedIn](https://www.linkedin.com/in/anshika-mishra268/)
- [GitHub](https://github.com/Anshikamishra-167)

---

If you find a bug or have a suggestion, feel free to open an issue in the repository.
