# Dynamics Desk

**English** · [Português](README.pt-BR.md)

Dynamics Desk is a customer-support prototype built as a technical challenge for Dynamics Labs. It simulates a WhatsApp-style help desk: you pick a client, write as that client, and an AI agent answers and classifies every message.

**End-to-end flow**

1. A client message is sent from the chat (`POST /api/chat/messages`).
2. Google Gemini generates the reply and classifies the message as `ORDER` (orders, delivery, tracking, status) or `OTHER`, in a single structured JSON response.
3. The client message, with its intent, and the AI reply are saved in PostgreSQL (Supabase), so the history comes back when the conversation is reopened.
4. The dashboard reads the saved classifications to count `ORDER` and `OTHER` messages, next to the client and message totals and a 7-day conversation chart.

**Features (confirmed in the code)**

- **Clients** (`/clients`): create, edit, delete and search clients by name, email or phone. Phone numbers are unique (the API returns `409` on duplicates).
- **AI chat** (`/chat`): reuses the client's latest conversation or starts a new one, reloads the saved history and tags each client message with its intent badge (`Pedido` = ORDER, `Outro` = OTHER).
- **Dashboard** (`/dashboard`): total clients, total messages, `ORDER` and `OTHER` counts, new conversations per day over the last 7 days and the intent split.
- **Swappable AI provider**: the chat use case depends only on an `LLMProvider` interface. Gemini is wired in by default and an OpenAI (Responses API) provider is ready as an alternative. Both are told this is a demo with no access to a real order system, so they don't invent order statuses.
- **Layered architecture**: domain, use cases, infrastructure (Supabase repositories, AI providers) and factories that wire them together. AI keys stay on the server, inside API routes.
- **One-command local stack**: Docker Compose runs Next.js, PostgreSQL, PostgREST and an nginx gateway, and creates the schema on first start.

The interface is in Brazilian Portuguese.

---

## Run the demo

**Requirements:** Docker with Docker Compose, a [Google Gemini API key](https://aistudio.google.com/apikey), and free ports `3000`, `8000` and `5432`.

1. **Configure `GEMINI_API_KEY`.** Create a `.env` file in the project root. Docker Compose reads it and passes the key to the `app` service; the file is git-ignored.

   ```env
   GEMINI_API_KEY=your-gemini-api-key
   # GEMINI_MODEL=gemini-3.6-flash   # optional, this is the default
   ```

   Exporting the variable in your shell also works: `export GEMINI_API_KEY=your-gemini-api-key`.

2. **Start the stack.**

   ```bash
   docker compose up --build
   ```

   Open **http://localhost:3000** when the app is up (the first page can take a few seconds to compile). The database starts empty and its schema is created automatically.

3. **Create a fictional client.** Go to **Clientes** → **Novo cliente**, enter `Ana Demo`, `ana.demo@example.com` and `+55 48 90000-0001`, then click **Salvar**.

4. **Send a message about an order.** Go to **Chat**, select *Ana Demo* and send:

   > Hi! My order #4521 hasn't arrived yet. Can you check the delivery status?

   Gemini replies, and your message gets the **Pedido** badge (`ORDER`).

5. **Send a message about something else.**

   > Do you have a physical store in Florianópolis?

   This one gets the **Outro** badge (`OTHER`). Reload the page and select *Ana Demo* again: the conversation comes back from the database.

6. **Check the dashboard.** Go to **Início**. After these two messages it shows 1 client, 4 messages (2 from the client and 2 AI replies), 1 `ORDER` (*Sobre pedidos*), 1 `OTHER` (*Outro assunto*), today's point at 1 on the 7-day chart and the intent split in the pie chart.

Stop with `docker compose down`; add `-v` to also delete the database.

### Use OpenAI instead of Gemini

An OpenAI provider (Responses API with structured output) is already implemented. To switch:

1. In `src/main/factories/chat/send-message.ts`, import `OpenAILLMProvider` from `@/infrastructure/ia/openai-llm-provider` and use `new OpenAILLMProvider()` instead of `new GeminiLlmProvider()`.
2. Add `OPENAI_API_KEY` to `.env` (and optionally `OPENAI_MODEL`; the default is `gpt-5.6`). Docker Compose already passes both variables to the `app` service.
3. Run `docker compose up --build` again.

---

## Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16.3 (App Router) |
| Frontend | React 19 + TypeScript + Tailwind CSS v4 |
| Backend | Next.js API Routes (same application) |
| Database | Supabase (PostgreSQL) |
| AI | Google Gemini (default) · OpenAI Responses API (alternative) |
| Charts | Recharts |
| Icons | lucide-react |
| Validation | Zod |

---

## Option A — Run with Docker (recommended)

Runs everything locally: Next.js + PostgreSQL + PostgREST + nginx gateway.

### Prerequisites

- Docker + Docker Compose installed
- A Gemini API key (or an OpenAI key — see "AI provider")

### 1. Environment variables

Export them before starting:

```bash
export GEMINI_API_KEY=...
export GEMINI_MODEL=gemini-3.6-flash   # optional
```

Or create a `.env` file in the project root:

```env
# Current provider: Gemini
GEMINI_API_KEY=...
GEMINI_MODEL=gemini-3.6-flash         # optional
```

`docker-compose.yml` passes these variables to the `app` service. To use OpenAI, set `OPENAI_API_KEY` (and optionally `OPENAI_MODEL`) the same way and switch the provider in the factory (see "AI provider").

### 2. Start the containers

```bash
docker compose up --build
```

Open: **http://localhost:3000**

The database is created automatically on the first start with the full schema (`supabase/migrations/001_schema.sql`).

### 3. Stop / reset the database

```bash
# Stop and keep the data
docker compose down

# Stop and delete the database (full reset)
docker compose down -v
```

### Container architecture

```
browser → localhost:3000 (Next.js dev)
               ↓ API routes (server-side)
          gateway:8000 (nginx)
               ↓ /rest/v1/ strip prefix
           rest:3000 (PostgREST)
               ↓
            db:5432 (PostgreSQL)
```

---

## Option B — Run with Supabase Cloud

### 1. Create a Supabase project

Go to [supabase.com](https://supabase.com), create a project and wait for it to be provisioned.

### 2. Create the schema

In the Supabase dashboard **SQL Editor**, run:

```sql
-- Tables
CREATE TABLE IF NOT EXISTS clients (
  id         UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
  name       TEXT        NOT NULL,
  email      TEXT        NOT NULL,
  phone      TEXT        NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  CONSTRAINT clients_phone_unique UNIQUE (phone)
);

CREATE TABLE IF NOT EXISTS conversations (
  id         UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
  client_id  UUID        NOT NULL REFERENCES clients(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS messages (
  id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
  conversation_id UUID        NOT NULL REFERENCES conversations(id),
  role            TEXT        NOT NULL CHECK (role IN ('user', 'assistant')),
  content         TEXT        NOT NULL,
  intent          TEXT        CHECK (intent IS NULL OR intent IN ('ORDER', 'OTHER')),
  created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Disable RLS (development)
ALTER TABLE clients       DISABLE ROW LEVEL SECURITY;
ALTER TABLE conversations DISABLE ROW LEVEL SECURITY;
ALTER TABLE messages      DISABLE ROW LEVEL SECURITY;
```

> If clients with duplicate phone numbers already exist, run this deduplication migration before adding the constraint:
>
> ```sql
> DO $$
> DECLARE
>     dup_phone TEXT;
>     kept_id   UUID;
>     dup_id    UUID;
> BEGIN
>     FOR dup_phone IN
>         SELECT phone FROM clients GROUP BY phone HAVING COUNT(*) > 1
>     LOOP
>         SELECT id INTO kept_id FROM clients
>         WHERE phone = dup_phone ORDER BY created_at ASC LIMIT 1;
>
>         FOR dup_id IN
>             SELECT id FROM clients WHERE phone = dup_phone AND id <> kept_id
>         LOOP
>             UPDATE conversations SET client_id = kept_id WHERE client_id = dup_id;
>             DELETE FROM clients WHERE id = dup_id;
>         END LOOP;
>     END LOOP;
> END $$;
>
> ALTER TABLE clients ADD CONSTRAINT clients_phone_unique UNIQUE (phone);
> ```

### 3. Get the credentials

In the Supabase dashboard: **Project Settings → API**

| Variable | Where to find it |
|-------|---------------|
| `NEXT_PUBLIC_SUPABASE_URL` | Project URL |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | `anon` `public` key |

### 4. Install dependencies

```bash
npm install
```

### 5. Configure environment variables

Create `.env.local` in the project root:

```env
NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=eyJhbGci...

# Current AI provider: Gemini
GEMINI_API_KEY=...
GEMINI_MODEL=...          # optional — default: gemini-3.6-flash

# To use OpenAI instead of Gemini, see "AI provider"
# OPENAI_API_KEY=...
# OPENAI_MODEL=...
```

### 6. Run

```bash
npm run dev
```

Open: **http://localhost:3000**

---

## Features

### Dashboard (`/dashboard`)
- Total registered clients
- Total messages handled
- Count of ORDER (orders) and OTHER (other subjects) intents
- Area chart: conversations per day over the last 7 days
- Pie chart: intent distribution

### Clients (`/clients`)
- List with search by name, email or phone
- Avatar with initials and a deterministic color per name
- Create, edit and delete clients
- Unique phone per client (409 on duplicates)
- Skeleton loading and empty states

### Chat (`/chat`)
- Client list on the left with search
- Selecting a client reuses the existing conversation or creates a new one
- Message history loaded from the database when the chat opens
- Each client message gets the badge of the intent classified by the AI: **Pedido** (ORDER) or **Outro** (OTHER)
- Enter to send, Shift+Enter for a new line
- Responsive layout: on mobile, the list and the chat are shown one at a time

---

## Architecture

```
src/
├── app/
│   ├── api/
│   │   ├── clients/            # Client CRUD
│   │   ├── chat/
│   │   │   ├── start/          # POST — starts or reuses a conversation
│   │   │   ├── messages/       # POST — sends a message, returns the AI reply
│   │   │   └── conversations/  # GET  — conversation history
│   │   └── dashboard/          # GET  — metrics and chart data
│   ├── chat/
│   ├── clients/
│   └── dashboard/
├── domain/                     # Entities and interfaces (no external deps)
├── application/                # Use cases + domain errors
├── infrastructure/             # Supabase repositories + Gemini/OpenAI providers
├── main/factories/             # Dependency wiring
├── presentation/presenters/    # HTTP serialization
├── services/                   # Client-side services (call /api)
├── components/                 # React components
└── types/                      # Shared types
```

---

## API

| Method | Endpoint | Description |
|--------|----------|-----------|
| GET | `/api/clients` | Lists all clients |
| POST | `/api/clients` | Creates a client (409 on duplicate phone) |
| GET | `/api/clients/:id` | Finds a client by ID |
| PUT | `/api/clients/:id` | Updates a client (409 on duplicate phone) |
| DELETE | `/api/clients/:id` | Deletes a client |
| POST | `/api/chat/start` | Starts or reuses a conversation by phone |
| POST | `/api/chat/messages` | Sends a message and gets the AI reply |
| GET | `/api/chat/conversations/:id` | Conversation history |
| GET | `/api/dashboard` | Metrics and chart data |

---

## AI provider

The project implements two LLM providers, both following the `LLMProvider` contract:

```
SendMessageUseCase
        ↓
    LLMProvider (interface)
        ↑
GeminiLlmProvider   ←  current provider
OpenAILLMProvider   ←  available alternative
```

`SendMessageUseCase` doesn't depend on Gemini or OpenAI directly — only on the `LLMProvider` interface. The concrete implementation is chosen in the factory:

```
src/main/factories/chat/send-message.ts
```

This lets you switch providers without touching the chat business rules.

---

### Current provider — Gemini

The project is configured with Gemini:

```ts
// src/main/factories/chat/send-message.ts
import { GeminiLlmProvider } from "@/infrastructure/ia/gemini-llm-provider";

const llmProvider = new GeminiLlmProvider();
```

Required environment variables:

```env
GEMINI_API_KEY=...
GEMINI_MODEL=...          # optional — default: gemini-3.6-flash
```

---

### Alternative — OpenAI

To use OpenAI, edit only the factory above:

```ts
// src/main/factories/chat/send-message.ts
import { OpenAILLMProvider } from "@/infrastructure/ia/openai-llm-provider";

const llmProvider = new OpenAILLMProvider();
```

And set the matching variables:

```env
OPENAI_API_KEY=...
OPENAI_MODEL=...          # optional — default: gpt-5.6
```

With Docker, put these variables in the root `.env` (or export them in your shell): `docker-compose.yml` already passes them to the `app` service.

No other file needs to change.

---

## Security

- AI keys exist only on the server — never in `NEXT_PUBLIC_` variables
- All LLM communication happens in API Routes (server-side)
- No secret is exposed to the browser
- `.env*` files stay out of Git (`.gitignore`) and out of the Docker build context (`.dockerignore`)

---

## Scripts

```bash
npm run dev      # Development server
npm run build    # Production build
npm run start    # Production server
npm run lint     # Lint with ESLint
```
