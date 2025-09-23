# NextJS Kickstart (Minimal)

This repository contains a minimal Next.js project configured to demonstrate Contentstack OAuth integration and basic Contentstack usage. It's trimmed to the essentials for a clean, production-ready starting point.
Contents
- app/ — Next.js app routes and pages (minimal demo UI and OAuth demo page)
- lib/ — small library helpers (Contentstack helper, types)
- package.json, package-lock.json — project dependencies and scripts
- tsconfig.json — TypeScript configuration
- next.config.mjs, postcss.config.mjs — Next.js and PostCSS config
- .env.example — example environment variables (do NOT commit secrets)

Quick start (local)
1. Copy `.env.example` to `.env.local` and fill in your Contentstack credentials:

  - CONTENTSTACK_CLIENT_ID
  - CONTENTSTACK_CLIENT_SECRET
  - CONTENTSTACK_REDIRECT_URI (e.g. http://localhost:3000/api/oauth/callback)
  - CONTENTSTACK_OAUTH_BASE_URL (e.g. https://eu-app.contentstack.com)
  - CONTENTSTACK_API_BASE_URL (e.g. https://eu-api.contentstack.com)

2. Install dependencies and run the dev server:
```powershell
npm install
npm run dev
```

3. Visit `http://localhost:3000/oauth-demo` and click "Login with Contentstack" to run the OAuth flow.
Deployment (Vercel)
- Build: `npm run build`
- Set the same environment variables in Vercel and set `CONTENTSTACK_REDIRECT_URI` to `https://<your-vercel-domain>/api/oauth/callback`.
Security & notes
- This branch intentionally excludes secrets — never commit `.env.local` or other credential files.
- Cookie security is enabled in production by default in the code (secure cookies).
- Use a cryptographically secure state value for OAuth in production (replace Math.random with `crypto` utilities).

Contact
- If you need assistance deploying or updating environment variables, run the CLI commands in this repo's root or ask for guidance.

---
This README was updated for the minimal-publish branch.
# Chat Agent Platform for Developers

A plug-and-play platform to help developers create custom chat agents powered by LLMs (like Groq) and Contentstack content.

## Features

- **LLM Model API**:

  - Sends and receives chat messages (supports streaming responses)
  - Lets developers switch between LLM providers (Groq, Gemini, Cohere, etc.)
  - Connects to Contentstack Delivery APIs (via MCP) to fetch content based on user questions

- **Chat SDK**:
  - Lightweight React Hook and embeddable component
  - Easy to use in any website or app
  - Connects to the LLM Model API to power conversations

## Usage

### 1. LLM Model API

- The API is available at `/api/chat`
- Supports POST requests with:
  - `messages`: Array of `{ role: "user" | "assistant", content: string }`
  - `provider`: `"groq" | "gemini" | "cohere"`
- Returns a chat response from the selected LLM provider, optionally enriched with Contentstack content via MCP.

### 2. Chat SDK

#### React Hook

```tsx
import { useChatAgent } from "./lib/sdk/useChatAgent";

const { messages, loading, provider, setProvider, sendMessage } =
  useChatAgent();
```

#### Embeddable Component

```tsx
import ChatAgent from "./lib/sdk/ChatAgent";

export default function MyPage() {
  return <ChatAgent provider="groq" title="My Custom Chat Agent" />;
}
```

### 3. Contentstack Integration

- Configure Contentstack and MCP credentials in your `.env` file.
- The backend will query Contentstack via MCP to answer domain-specific questions.

## Example

On a travel website using Contentstack, the chatbot can answer:

> "What tours are available for Italy?"

The platform will:

- Understand the question
- Query Contentstack for relevant content
- Return a useful response

## Setup

1. Install dependencies:

   ```
   npm install
   ```

2. Configure environment variables in `.env` (see `.env.example`).

3. Start the development server:

   ```
   npm run dev
   ```

4. Embed the chat agent in your app using the SDK.

## Contentstack Products Used

- **CMS**: Model and manage structured content
- **Launch**: Build or embed your chat UI using its APIs
- **Contentstack MCP**: Connect to the content delivery layer and pull live content
- **Developer Hub (OAuth)**: Register the app and access stack-level APIs

## Example API request/response for POST /api/chat

**Request:**

```json
POST /api/chat
{
  "provider": "gemini", // or "groq", "cohere"
  "messages": [
    { "role": "user", "content": "What tours are available for Italy?" }
  ],
  "contentstack": {
    "queryType": "tours",
    "queryParams": { "country": "Italy" }
  }
}
```

**Streaming Response (SSE or chunked):**

```json
{
  "content": "Here are the available tours for Italy: ...",
  "source": "contentstack+llm",
  "provider": "gemini"
}
```

---

## Example React Hook usage (frontend SDK)

```tsx
import { useChatAgent } from "../lib/sdk/useChatAgent";

const { messages, sendMessage, isLoading } = useChatAgent({
  provider: "gemini", // or "groq", "cohere"
  contentstack: {
    queryType: "tours",
    queryParams: { country: "Italy" },
  },
});

// In your component:
sendMessage("What tours are available for Italy?");
```

---

## End-to-end test case (Italy tours)

1. User: "What tours are available for Italy?"
2. Backend detects Contentstack query intent.
3. Backend queries Contentstack MCP Delivery API for tours in Italy.
4. Backend feeds results + user question to LLM.
5. LLM generates answer, backend streams response to UI.
6. UI displays: "Here are the available tours for Italy: [tour list]"

---

## .env/.env.example additions

See `.env.example` for required variables:

- GEMINI_API_KEY, GEMINI_MODEL, GEMINI_MAX_TOKENS
- GROQ_API_KEY, GROQ_MODEL
- COHERE_API_KEY, COHERE_MODEL
- CONTENTSTACK_MCP_URL, CONTENTSTACK_MCP_TOKEN, CONTENTSTACK_STACK_API_KEY
- CONTENTSTACK_CLIENT_ID, CONTENTSTACK_CLIENT_SECRET, CONTENTSTACK_OAUTH_REDIRECT_URI

## Contentstack MCP Server Setup (Cursor IDE)

To enable live Contentstack content retrieval via MCP, follow these steps:

1. Open Cursor IDE → Cursor Settings → Tools & Integrations → New MCP Server
2. Paste the configuration below and replace the placeholder values with your actual API key and project ID:

```json
{
  "mcpServers": {
    "launch": {
      "command": "npx",
      "args": ["-y", "@contentstack/mcp"],
      "env": {
        "CONTENTSTACK_API_KEY": "blt11d984835e4cd59a",
        "CONTENTSTACK_LAUNCH_PROJECT_ID": "nextjs-kickstart.eu-contentstackapps.com",
        "GROUPS": "launch"
      }
    },
    "cma": {
      "command": "npx",
      "args": ["-y", "@contentstack/mcp"],
      "env": {
        "CONTENTSTACK_API_KEY": "blt11d984835e4cd59a",
        "GROUPS": "cma"
      }
    }
  }
}
```

After starting the MCP server, ensure your `.env` has:

```
MCP_URL=http://localhost:YOUR_MCP_PORT/mcp
MCP_TOKEN=your_mcp_token
```

and restart your backend.
