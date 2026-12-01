# Marketing Intelligence Agent

A chat app that answers plain-English questions about a demo marketing dataset by sending them to Claude with a fixed data briefing as the system prompt.

**Live demo:** https://marketing-intelligence-agent.vercel.app

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=flat&logo=anthropic&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

> **Note:** All data in this demo is publicly available or synthetically generated for demonstration. It does not represent any company's proprietary or internal data.

## Why it exists

Marketing data usually lives in dashboards that answer the questions someone thought of in advance. This project tests a lighter pattern: summarize the key numbers once into a structured text briefing, then let a language model answer ad hoc questions against it ("Which channel has the best ROI?", "Compare DFW vs FRE performance") in short, leadership-style answers. There is no database and no retrieval step. The whole briefing (about 17 KB of text) goes into every request.

## Features

- Chat UI with four suggested starter questions
- Answers grounded in one briefing file. The system prompt tells the model to use only the figures in the briefing and to say so when it does not have the data. This is a prompt instruction, not a hard guarantee.
- Briefing covers campaign KPIs by market, channel, segment and product category, monthly revenue and seasonality, store and ZIP coverage, census field inventory, Google Trends for competitor brands and furniture categories, results from a revenue prediction model, and a list of recommendations
- Multi-turn conversation: the browser sends the full chat history with each request
- Chat history and light/dark theme saved in `localStorage`, with a clear-chat button
- Typing effect and skeleton loader while waiting for a reply
- Runs locally on Express or as a Vercel serverless function, using the same handler

## Architecture

```mermaid
flowchart LR
    U[Browser chat UI<br/>public/index.html] -->|POST /api/chat<br/>full message history| H[Request handler<br/>api/chat.js]
    D[data/campaign_context.js<br/>text briefing] -->|system prompt| H
    H -->|messages.create| C[Claude API<br/>claude-sonnet-4-20250514]
    C -->|text reply| H -->|JSON response| U
```

`server.js` (local) and Vercel (deployed) both route `POST /api/chat` to the same handler in `api/chat.js`. The handler checks for an API key, validates that `messages` is an array, calls the Anthropic Messages API with `max_tokens: 1024`, and returns the text.

## Tech stack

| Layer | Tools |
|-------|-------|
| Backend | Node.js, Express 4 (`server.js`) |
| Serverless | Vercel Node function (`api/chat.js`) |
| LLM | Claude via `@anthropic-ai/sdk` |
| Frontend | Single HTML file with vanilla JS and CSS (`public/index.html`) |

## Setup and run

Requires Node.js (18 or newer recommended, last verified on Node 26) and an Anthropic API key.

```bash
git clone https://github.com/nitesht2/marketing-intelligence-agent.git
cd marketing-intelligence-agent
npm install
cp .env.example .env    # then replace the placeholder with your ANTHROPIC_API_KEY
npm start               # http://localhost:3000
```

Without a key the server still starts, serves the UI, and logs `API Key: MISSING`. Any chat request then returns a clear "API key not configured" error instead of calling Claude. Getting real answers needs a valid key, and each question is a paid API call.

### Deploy to Vercel

```bash
vercel --prod
```

Set `ANTHROPIC_API_KEY` in the Vercel project's environment variables. `vercel.json` routes `/api/chat` to the serverless function and serves everything else from `public/`.

## Configuration

| Variable | Required | Purpose |
|----------|----------|---------|
| `ANTHROPIC_API_KEY` | Yes, for answers | Anthropic API key used by `api/chat.js` |
| `PORT` | No | Local server port, defaults to `3000` |

To change what the agent knows, edit the briefing text in `data/campaign_context.js`. To change the model or reply length, edit `model` and `max_tokens` in `api/chat.js`.

## Project structure

```
api/chat.js               Request handler: validates input, calls Claude, returns text
data/campaign_context.js  System prompt: answer rules plus the full data briefing
public/index.html         Chat interface (HTML, CSS and JS in one file)
server.js                 Local Express server, serves public/ and POST /api/chat
vercel.json               Vercel build and routing config
.env.example              Template for the API key
```

## Limitations

- The data is a fixed text snapshot. Updating numbers means editing `data/campaign_context.js` by hand.
- The `/api/chat` endpoint has no authentication or rate limiting, so a public deployment spends the owner's API credits on every request.
- There are no automated tests.

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Nitesh Thapa ([@nitesht2](https://github.com/nitesht2)).
