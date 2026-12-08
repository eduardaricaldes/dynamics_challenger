# Dynamics Desk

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
- **Swappable AI provider**: the chat use case depends only on an `LLMProvider` interface. Gemini is wired in by default and an OpenAI (Responses API) provider is ready as an alternative.
- **Layered architecture**: domain, use cases, infrastructure (Supabase repositories, AI providers) and factories that wire them together. AI keys stay on the server, inside API routes.
- **One-command local stack**: Docker Compose runs Next.js, PostgreSQL, PostgREST and an nginx gateway, and creates the schema on first start.

**Stack:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Supabase (PostgreSQL), Google Gemini and Recharts. The interface is in Brazilian Portuguese.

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

## Documentação detalhada (pt-BR)

Central de atendimento ao cliente com IA — Desafio Técnico Dynamics Labs.

Simula uma ferramenta de suporte estilo WhatsApp: lista de clientes, chat com IA classificando intenções e dashboard com métricas reais.

---

## Stack

| Camada | Tecnologia |
|--------|-----------|
| Framework | Next.js 16.3 (App Router) |
| Frontend | React 19 + TypeScript + Tailwind CSS v4 |
| Backend | Next.js API Routes (mesma aplicação) |
| Banco de dados | Supabase (PostgreSQL) |
| IA | Google Gemini (padrão) · OpenAI Responses API (alternativa) |
| Gráficos | Recharts |
| Ícones | lucide-react |
| Validação | Zod |

---

## Opção A — Rodar com Docker (recomendado)

Sobe tudo localmente: Next.js + PostgreSQL + PostgREST + nginx gateway.

### Pré-requisitos

- Docker + Docker Compose instalados
- Chave da API do Gemini (ou da OpenAI — veja "Provider de IA")

### 1. Variáveis de ambiente

Exporte antes de subir:

```bash
export GEMINI_API_KEY=...
export GEMINI_MODEL=gemini-3.6-flash   # opcional
```

Ou crie um arquivo `.env` na raiz:

```env
# Provider atual: Gemini
GEMINI_API_KEY=...
GEMINI_MODEL=gemini-3.6-flash         # opcional
```

O `docker-compose.yml` repassa essas variáveis ao serviço `app`. Para usar OpenAI, defina `OPENAI_API_KEY` (e, se quiser, `OPENAI_MODEL`) do mesmo jeito e troque o provider na factory (veja "Provider de IA").

### 2. Subir os containers

```bash
docker compose up --build
```

Acesse: **http://localhost:3000**

O banco é criado automaticamente na primeira inicialização com o schema completo (`supabase/migrations/001_schema.sql`).

### 3. Parar / resetar banco

```bash
# Parar sem apagar dados
docker compose down

# Parar e apagar o banco (reset completo)
docker compose down -v
```

### Arquitetura dos containers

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

## Opção B — Rodar com Supabase Cloud

### 1. Criar projeto no Supabase

Acesse [supabase.com](https://supabase.com), crie um projeto e aguarde o provisionamento.

### 2. Criar o schema

No **SQL Editor** do painel do Supabase, execute:

```sql
-- Tabelas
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

-- Desabilitar RLS (desenvolvimento)
ALTER TABLE clients       DISABLE ROW LEVEL SECURITY;
ALTER TABLE conversations DISABLE ROW LEVEL SECURITY;
ALTER TABLE messages      DISABLE ROW LEVEL SECURITY;
```

> Se já existirem clientes com telefone duplicado, execute a migration de deduplicação antes de adicionar a constraint:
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

### 3. Obter as credenciais

No painel do Supabase: **Project Settings → API**

| Campo | Onde encontrar |
|-------|---------------|
| `NEXT_PUBLIC_SUPABASE_URL` | Project URL |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | `anon` `public` key |

### 4. Instalar dependências

```bash
npm install
```

### 5. Configurar variáveis de ambiente

Crie `.env.local` na raiz:

```env
NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=eyJhbGci...

# Provider de IA atual: Gemini
GEMINI_API_KEY=...
GEMINI_MODEL=...          # opcional — padrão: gemini-3.6-flash

# Para usar OpenAI em vez de Gemini, veja a seção "Provider de IA"
# OPENAI_API_KEY=...
# OPENAI_MODEL=...
```

### 6. Rodar

```bash
npm run dev
```

Acesse: **http://localhost:3000**

---

## Funcionalidades

### Dashboard (`/dashboard`)
- Total de clientes cadastrados
- Total de mensagens atendidas
- Contagem de intenções ORDER (pedidos) e OTHER (outros)
- Gráfico de área: atendimentos por dia nos últimos 7 dias
- PieChart: distribuição de intenções

### Clientes (`/clients`)
- Listagem com busca por nome, e-mail ou telefone
- Avatar com iniciais e cor determinística por nome
- Criar, editar e remover clientes
- Telefone único por cliente (409 se duplicado)
- Skeleton loading e empty states

### Chat (`/chat`)
- Lista de clientes à esquerda com busca
- Ao selecionar um cliente, reutiliza conversa existente ou cria uma nova
- Histórico de mensagens carregado do banco ao abrir
- Cada mensagem do cliente recebe o badge da intenção classificada pela IA: **Pedido** (ORDER) ou **Outro** (OTHER)
- Enter para enviar, Shift+Enter para quebrar linha
- Layout responsivo: mobile mostra lista ou chat alternadamente

---

## Arquitetura

```
src/
├── app/
│   ├── api/
│   │   ├── clients/            # CRUD de clientes
│   │   ├── chat/
│   │   │   ├── start/          # POST — inicia ou reutiliza conversa
│   │   │   ├── messages/       # POST — envia mensagem, retorna resposta IA
│   │   │   └── conversations/  # GET  — histórico de conversa
│   │   └── dashboard/          # GET  — métricas e dados dos gráficos
│   ├── chat/
│   ├── clients/
│   └── dashboard/
├── domain/                     # Entidades e interfaces (sem deps externas)
├── application/                # Casos de uso + erros de domínio
├── infrastructure/             # Supabase repositories + Gemini/OpenAI providers
├── main/factories/             # Composição de dependências
├── presentation/presenters/    # Serialização HTTP
├── services/                   # Serviços do lado cliente (chamam /api)
├── components/                 # Componentes React
└── types/                      # Tipos compartilhados
```

---

## API

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/api/clients` | Lista todos os clientes |
| POST | `/api/clients` | Cria cliente (409 se telefone duplicado) |
| GET | `/api/clients/:id` | Busca cliente por ID |
| PUT | `/api/clients/:id` | Atualiza cliente (409 se telefone duplicado) |
| DELETE | `/api/clients/:id` | Remove cliente |
| POST | `/api/chat/start` | Inicia ou reutiliza conversa pelo telefone |
| POST | `/api/chat/messages` | Envia mensagem e obtém resposta da IA |
| GET | `/api/chat/conversations/:id` | Histórico de uma conversa |
| GET | `/api/dashboard` | Métricas e dados dos gráficos |

---

## Provider de IA

O projeto implementa dois providers de LLM, ambos seguindo o contrato `LLMProvider`:

```
SendMessageUseCase
        ↓
    LLMProvider (interface)
        ↑
GeminiLlmProvider   ←  provider atual
OpenAILLMProvider   ←  alternativa disponível
```

`SendMessageUseCase` não depende diretamente de Gemini nem de OpenAI — depende apenas da interface `LLMProvider`. A implementação concreta é escolhida na factory:

```
src/main/factories/chat/send-message.ts
```

Isso permite trocar o provider sem tocar na regra de negócio do chat.

---

### Provider atual — Gemini

O projeto está configurado com Gemini:

```ts
// src/main/factories/chat/send-message.ts
import { GeminiLlmProvider } from "@/infrastructure/ia/gemini-llm-provider";

const llmProvider = new GeminiLlmProvider();
```

Variáveis de ambiente necessárias:

```env
GEMINI_API_KEY=...
GEMINI_MODEL=...          # opcional — padrão: gemini-3.6-flash
```

---

### Alternativa — OpenAI

Para usar OpenAI, edite apenas a factory acima:

```ts
// src/main/factories/chat/send-message.ts
import { OpenAILLMProvider } from "@/infrastructure/ia/openai-llm-provider";

const llmProvider = new OpenAILLMProvider();
```

E configure as variáveis correspondentes:

```env
OPENAI_API_KEY=...
OPENAI_MODEL=...          # opcional — padrão: gpt-5.6
```

No Docker, coloque essas variáveis no `.env` da raiz (ou exporte na shell): o `docker-compose.yml` já as repassa ao serviço `app`.

Nenhum outro arquivo precisa ser alterado.

---

## Segurança

- Chaves de IA existem apenas no servidor — nunca em variáveis `NEXT_PUBLIC_`
- Toda comunicação com a LLM ocorre nas API Routes (servidor)
- Nenhum segredo é exposto ao cliente
- Arquivos `.env*` ficam fora do Git (`.gitignore`) e do contexto de build do Docker (`.dockerignore`)

---

## Scripts

```bash
npm run dev      # Servidor de desenvolvimento
npm run build    # Build de produção
npm run start    # Servidor de produção
npm run lint     # Lint com ESLint
```
