# Marketing Intelligence Agent

**A web-based AI analyst that answers natural-language questions about marketing performance** — campaigns, store footprint, demographics, competitive landscape, and a predictive model — grounded in a structured data briefing and powered by Claude.

Ask *"Which market has the better ROI?"* or *"Where should we open the next store?"* and get a sharp, numbers-backed answer with a follow-up question to keep the analysis moving.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=flat&logo=anthropic&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)

> **Note:** All data in this demo is publicly available or synthetically generated for demonstration. It does **not** represent any company's proprietary or internal data.

---

## What it does

- **Conversational analytics** — ask questions in plain English, get leadership-ready answers
- **Grounded in data** — the agent only uses numbers from its briefing; it never invents figures
- **Interactive** — answers exactly what was asked, then suggests a relevant follow-up
- **Multi-domain** — campaigns, markets, channels, stores, census demographics, Google Trends, competitor brands, a predictive model, seasonality, and customer segments

## Architecture

```mermaid
flowchart LR
    U[Browser chat UI<br/>public/index.html] -->|POST /api/chat| H[chat handler<br/>api/chat.js]
    H -->|system prompt =<br/>campaign briefing| C[Claude<br/>Anthropic SDK]
    C -->|grounded answer| H --> U
    subgraph Context
      D[data/campaign_context.js<br/>campaigns · geo · census · trends · model]
    end
    D -.injected as system prompt.-> H
```

The full data briefing lives in [`data/campaign_context.js`](data/campaign_context.js) and is passed to Claude as the system prompt, so every answer is constrained to the real figures it contains.

## Tech stack

| Layer | Tools |
|-------|-------|
| Backend | Node.js, Express (`server.js`) |
| Serverless | Vercel function (`api/chat.js`) |
| LLM | Claude (Anthropic SDK, `@anthropic-ai/sdk`) |
| Frontend | Vanilla HTML/JS chat UI (`public/index.html`) |

## Project structure

```
api/chat.js              → serverless handler: builds the Claude request
data/campaign_context.js → the data briefing injected as the system prompt
public/index.html        → chat interface
server.js                → local Express server
vercel.json              → routes /api/chat + static hosting
```

## Quick start

```bash
git clone https://github.com/nitesht2/marketing-intelligence-agent.git
cd marketing-intelligence-agent
npm install

cp .env.example .env          # then add your key:
echo "ANTHROPIC_API_KEY=sk-ant-..." >> .env

npm start                     # http://localhost:3000
```

## Deploy (Vercel)

```bash
vercel --prod
```

Set `ANTHROPIC_API_KEY` as an environment variable in the Vercel project settings. Routing is handled by `vercel.json` — `/api/chat` hits the serverless function, everything else is served from `public/`.

## License

MIT
