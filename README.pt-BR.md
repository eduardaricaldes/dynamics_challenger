# Dynamics Desk

[English](README.md) · **Português**

O Dynamics Desk é um protótipo de atendimento ao cliente criado como desafio técnico para a Dynamics Labs. Ele simula uma central de suporte no estilo WhatsApp: você escolhe um cliente, escreve como esse cliente, e um agente de IA responde e classifica cada mensagem.

**Fluxo completo**

1. O chat envia a mensagem do cliente (`POST /api/chat/messages`).
2. O Google Gemini gera a resposta e classifica a mensagem como `ORDER` (pedidos, entrega, rastreamento, status) ou `OTHER`, numa única resposta JSON estruturada.
3. A mensagem do cliente, com sua intenção, e a resposta da IA são salvas no PostgreSQL (Supabase), então o histórico volta quando a conversa é reaberta.
4. O dashboard lê as classificações salvas para contar mensagens `ORDER` e `OTHER`, ao lado dos totais de clientes e mensagens e de um gráfico de conversas dos últimos 7 dias.

**Funcionalidades (confirmadas no código)**

- **Clientes** (`/clients`): criar, editar, remover e buscar clientes por nome, e-mail ou telefone. O telefone é único (a API responde `409` em duplicados).
- **Chat com IA** (`/chat`): reutiliza a conversa mais recente do cliente ou inicia uma nova, recarrega o histórico salvo e marca cada mensagem do cliente com o badge da intenção (`Pedido` = ORDER, `Outro` = OTHER).
- **Dashboard** (`/dashboard`): total de clientes, total de mensagens, contagens de `ORDER` e `OTHER`, conversas novas por dia nos últimos 7 dias e a distribuição de intenções.
- **Provider de IA substituível**: o caso de uso do chat depende só da interface `LLMProvider`. O Gemini é o padrão e um provider da OpenAI (Responses API) está pronto como alternativa. Os dois sabem que é uma demo sem acesso a um sistema real de pedidos, então não inventam status de pedido.
- **Arquitetura em camadas**: domínio, casos de uso, infraestrutura (repositórios Supabase, providers de IA) e factories que ligam tudo. As chaves de IA ficam no servidor, dentro das API Routes.
- **Ambiente local com um comando**: o Docker Compose sobe Next.js, PostgreSQL, PostgREST e um gateway nginx, e cria o schema na primeira inicialização.

A interface está em português.

---

## Rodar a demo

**Requisitos:** Docker com Docker Compose, uma [chave da API do Google Gemini](https://aistudio.google.com/apikey) e as portas `3000`, `8000` e `5432` livres.

1. **Configure a `GEMINI_API_KEY`.** Crie um arquivo `.env` na raiz do projeto. O Docker Compose lê esse arquivo e repassa a chave ao serviço `app`; o arquivo é ignorado pelo Git.

   ```env
   GEMINI_API_KEY=sua-chave-do-gemini
   # GEMINI_MODEL=gemini-3.6-flash   # opcional, este é o padrão
   ```

   Exportar a variável na shell também funciona: `export GEMINI_API_KEY=sua-chave-do-gemini`.

2. **Suba o ambiente.**

   ```bash
   docker compose up --build
   ```

   Abra **http://localhost:3000** quando o app estiver no ar (a primeira página pode levar alguns segundos para compilar). O banco começa vazio e o schema é criado automaticamente.

3. **Crie um cliente fictício.** Vá em **Clientes** → **Novo cliente**, preencha `Ana Demo`, `ana.demo@example.com` e `+55 48 90000-0001` e clique em **Salvar**.

4. **Envie uma mensagem sobre um pedido.** Vá em **Chat**, selecione *Ana Demo* e envie:

   > Oi! Meu pedido #4521 ainda não chegou. Pode verificar o status da entrega?

   O Gemini responde e sua mensagem recebe o badge **Pedido** (`ORDER`).

5. **Envie uma mensagem sobre outro assunto.**

   > Vocês têm loja física em Florianópolis?

   Essa recebe o badge **Outro** (`OTHER`). Recarregue a página e selecione *Ana Demo* de novo: a conversa volta do banco.

6. **Confira o dashboard.** Vá em **Início**. Depois dessas duas mensagens ele mostra 1 cliente, 4 mensagens (2 do cliente e 2 respostas da IA), 1 `ORDER` (*Sobre pedidos*), 1 `OTHER` (*Outro assunto*), o ponto de hoje em 1 no gráfico de 7 dias e a divisão de intenções no gráfico de pizza.

Pare com `docker compose down`; adicione `-v` para apagar também o banco.

### Usar OpenAI em vez de Gemini

O provider da OpenAI (Responses API com saída estruturada) já está implementado. Para trocar:

1. Em `src/main/factories/chat/send-message.ts`, importe `OpenAILLMProvider` de `@/infrastructure/ia/openai-llm-provider` e use `new OpenAILLMProvider()` no lugar de `new GeminiLlmProvider()`.
2. Coloque `OPENAI_API_KEY` no `.env` (e, se quiser, `OPENAI_MODEL`; o padrão é `gpt-5.6`). O Docker Compose já repassa as duas variáveis ao serviço `app`.
3. Rode `docker compose up --build` de novo.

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
├── infrastructure/             # Repositórios Supabase + providers Gemini/OpenAI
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
