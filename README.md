# Dify + DeepSeek V3 — Node.js Starter (v0.2)

> **Updated for current Dify API**: You **do not** need an App ID. Your **API Key is scoped to the App** you created. Endpoints:
>
> - **Chat App** → `POST {BASE}/chat-messages`
> - **Workflow App** → `POST {BASE}/workflows/run`
>
> Use the Base URL shown in your App's **API Access** page, e.g. `http://<your-host>/v1`.

## What’s inside
- `src/index.js` — Express server with `/api/chat` and `/api/workflow`
- `src/dify.js` — Minimal client for both Chat and Workflow APIs
- `src/config.js` — Environment loader/validator
- `postman/*.json` — Ready-to-import collections
- `.env.example` — Example environment variables

## Quick Start

```bash
npm install
cp .env.example .env
# Edit .env with:
# DIFY_BASE_URL=http://<your-ip-or-domain>/v1
# DIFY_API_KEY=app-xxxxxxxxxxxx
npm run dev
```

### Test Chat App (if you created a Chatbot app)
```
curl -X POST http://localhost:3000/api/chat \  -H "Content-Type: application/json" \  -d '{"userId":"u_demo","message":"สวัสดี Dify!"}'
```

### Test Workflow App (if you created a Workflow app)
```
curl -X POST http://localhost:3000/api/workflow \  -H "Content-Type: application/json" \  -d '{"userId":"u_demo","inputs":{"text":"hello from client"}}'
```

## Environment variables
```
PORT=3000
DIFY_BASE_URL=http://122.8.157.195/v1
DIFY_API_KEY=app-xxxxx
```

> If you later reverse-proxy with Nginx/HTTPS, the base may be `https://your.domain/v1`.

## Routes
- `POST /api/chat` → relays to `{BASE}/chat-messages`
- `POST /api/workflow` → relays to `{BASE}/workflows/run`
- `GET  /health`

## Next Steps
1. Connect to DB (MongoDB/MySQL) and enrich prompts with real data.
2. Add LINE Messaging API webhook → forward messages to `/api/chat`.
3. Deploy to Huawei ECS with systemd + Nginx + HTTPS.
# dify-line-ai-starter
