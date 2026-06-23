# CRM Imobiliario com Campanhas WhatsApp, IA e n8n

SaaS full-stack para imobiliarias criarem campanhas outbound, atenderem leads com agente de IA, acompanharem conversas em Inbox, controlarem um CRM interno e integrarem automacoes com n8n, Meta WhatsApp, Uazapi e HauzApp.

Este repositorio foi preparado para ser uma base reutilizavel, sem credenciais reais. Configure todos os tokens pelo `.env.local`, pela Vercel ou pelas telas internas do sistema.

## O Que Tem No Sistema

- Login com Supabase Auth.
- Dashboard operacional com metricas de contatos, mensagens, respostas, campanhas, jobs e agentes.
- Campanhas outbound por Meta WhatsApp Cloud API ou Uazapi.
- Campanhas inbound para leads vindos do HauzApp.
- Importacao de contatos por CSV/XLSX, lista colada ou reaproveitamento de contatos antigos sem envio.
- Normalizacao de telefone brasileiro para `55DDDNUMERO`.
- Inbox com conversas, midias, resposta manual, status da IA e contexto do lead.
- Agentes de IA configuraveis pelo front-end.
- CRM interno em Kanban.
- Cadastro de corretores e regras de follow-up.
- Integracao HauzApp para importacao, movimentacao de etapa e envio para corretor.
- Webhooks para Meta, Uazapi e Canal Pro.
- Automacoes n8n versionadas em `n8n-mcp-main/pointer-campanhas-workflows`.

## Stack

- Next.js App Router
- TypeScript
- TailwindCSS
- Supabase Auth
- Supabase Postgres
- Supabase Storage
- OpenAI API
- Meta WhatsApp Cloud API
- Uazapi
- HauzApp
- QStash/Upstash ou n8n para filas e automacoes
- Vercel

## Estrutura Principal

```txt
src/app/(auth)/login              Login
src/app/(app)/dashboard           Dashboard
src/app/(app)/campaigns           Campanhas
src/app/(app)/campaigns/new       Criacao guiada de campanha
src/app/(app)/inbox               Inbox de atendimento
src/app/(app)/crm                 CRM interno
src/app/(app)/settings/agents     Agentes de IA
src/app/(app)/settings/whatsapp   Instancias WhatsApp/Uazapi
src/app/api/webhooks/meta         Webhook Meta
src/app/api/webhooks/uazapi       Webhook Uazapi
src/app/api/jobs/process          Processador de jobs
supabase/migrations               Schema do banco
n8n-mcp-main/pointer-campanhas-workflows  Automacoes n8n
```

## Como Rodar Localmente

1. Instale dependencias:

```bash
npm install
```

2. Crie o arquivo local de ambiente:

```bash
cp .env.example .env.local
```

3. Preencha as variaveis obrigatorias no `.env.local`:

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
OPENAI_API_KEY=
APP_URL=http://localhost:3000
```

4. Aplique as migrations no Supabase:

```bash
supabase db push
```

5. Rode o projeto:

```bash
npm run dev
```

6. Acesse:

```txt
http://localhost:3000/login
```

## Configuracao Do Supabase

Crie um projeto no Supabase e rode todas as migrations em `supabase/migrations`.

O sistema usa RLS por `organization_id`. Depois do primeiro login, garanta que o usuario tenha um registro em `profiles` vinculado a uma `organization`.

Tabelas principais:

- `organizations`
- `profiles`
- `campaigns`
- `contacts`
- `conversations`
- `messages`
- `leads`
- `brokers`
- `broker_assignments`
- `followup_rules`
- `scheduled_jobs`
- `integrations`
- `ai_agents`
- `whatsapp_instances`

## Variaveis De Ambiente

Use `.env.example` como referencia. Nunca suba `.env.local`, `.env`, `.env.vercel.local` ou qualquer arquivo com segredo real.

Principais grupos:

- Supabase: URL, anon/publishable key e service role.
- OpenAI: chave e modelo.
- Meta: verify token, app secret, access token e phone number ID.
- Uazapi: base URL, token e instancias cadastradas pelo sistema.
- HauzApp: base URL, API key e IDs das etapas.
- QStash/n8n: URLs e chaves para filas e webhooks.
- Google Calendar: opcional, para agenda.

## Primeiro Uso Pelo Cliente

1. Criar conta/login.
2. Abrir `Configuracoes > Agentes IA`.
3. Criar um agente de atendimento para leads.
4. Abrir `Configuracoes > WhatsApp`.
5. Conectar Meta ou cadastrar instancias Uazapi.
6. Abrir `Campanhas > Nova campanha`.
7. Escolher:
   - Outbound por lista.
   - Inbound HauzApp.
8. Selecionar agente, canal e origem dos contatos.
9. Criar campanha.
10. Entrar no detalhe da campanha e enfileirar disparos.
11. Acompanhar respostas na Inbox.
12. Mover leads no CRM ou enviar ao corretor.

## Campanhas Outbound

Uma campanha outbound pode usar:

- Meta oficial: usa template aprovado da Meta para abrir conversa.
- Uazapi: usa instancias conectadas no sistema e alterna numeros para simular envio humanizado.

Origem dos contatos:

- Nova planilha CSV/XLSX.
- Lista colada manualmente.
- Base antiga: reaproveita contatos ainda sem mensagem outbound enviada.

Regra importante:

- Numeros sem DDD nao devem ser enviados.
- Meta exige template aprovado para iniciar conversa fora da janela de 24h.
- A IA continua o atendimento depois que o cliente responde.

## Campanhas Inbound HauzApp

A campanha inbound monitora leads na etapa configurada do HauzApp, importa para o CRM interno e ativa atendimento por IA.

Fluxo esperado:

1. Lead entra no HauzApp.
2. n8n sincroniza o lead.
3. IA inicia ou continua atendimento conforme configuracao.
4. Quando qualificado, lead muda de etapa.
5. Sistema atribui ou prepara envio para corretor.
6. Follow-ups e escalonamentos rodam via automacao.

## Inbox

A Inbox mostra:

- Conversas por canal.
- Busca por nome, telefone ou campanha.
- Filtros por Meta, Uazapi e IA ativa.
- Historico de mensagens e midias.
- Resposta manual.
- Pausar/ativar IA.
- Qualificar lead.
- Enviar ao corretor.
- Painel lateral com contexto, score, HauzApp e corretor.

## Agentes De IA

Em `Configuracoes > Agentes IA`, configure:

- Nome.
- Tipo do agente.
- Modelo.
- Prompt do sistema.
- Instrucoes de humanizacao.
- Materiais de apoio, como links, PDFs e imagens publicas.

O prompt deve explicar o produto, tom de voz, objetivos, regras de qualificacao e criterios para visita/corretor.

## CRM Interno

O CRM interno serve como espelho operacional para acompanhar leads mesmo quando o HauzApp estiver instavel ou indisponivel.

Etapas usadas no produto:

- Novo
- Em atendimento IA
- Interessado
- Qualificando
- Qualificado
- Enviado ao corretor
- Em atendimento corretor
- Sem resposta
- Perdido
- Ganho

## Automacoes n8n

Os workflows ficam em:

```txt
n8n-mcp-main/pointer-campanhas-workflows
```

Fluxos incluidos:

- `01-campaign-dispatch-router.mjs`: roteia disparos de campanha.
- `02-meta-inbound-lead-agent.json`: entrada de mensagens Meta.
- `03-uazapi-inbound-router.json`: entrada de mensagens Uazapi.
- `04-hauzapp-prospection-sync.mjs`: sincroniza HauzApp.
- `05-broker-sla-orchestrator.json`: follow-ups e SLA de corretor.
- `06-whatsapp-instance-health.json`: saude/contadores das instancias.
- `07-lead-ai-brain.mjs`: cerebro IA compartilhado.

Para publicar no seu n8n:

```bash
cd n8n-mcp-main/pointer-campanhas-workflows
export N8N_API_KEY
N8N_BASE_URL="https://seu-n8n.example.com" \
POINTER_APP_URL="https://seu-app.vercel.app" \
node scripts/deploy-workflows.mjs
```

Depois copie as URLs dos webhooks criados para a Vercel ou para as telas internas do sistema.

## Deploy Na Vercel

1. Crie o projeto na Vercel.
2. Configure as variaveis de ambiente.
3. Rode o deploy.
4. Configure os webhooks externos:
   - Meta: `/api/webhooks/meta` ou webhook n8n correspondente.
   - Uazapi: `/api/webhooks/uazapi` ou webhook n8n correspondente.
   - HauzApp: via automacao n8n/sync.

## Checklist De Seguranca

- Nunca exponha `SUPABASE_SERVICE_ROLE_KEY` no frontend.
- Nunca commit `.env.local`.
- Use service role apenas no servidor/API/n8n.
- Configure RLS no Supabase.
- Use webhook secret para chamadas n8n.
- Revise logs antes de publicar tokens em prints.

## Comandos Uteis

```bash
npm run lint
npm run build
npm run dev
```

Processar jobs manualmente:

```bash
curl -X POST https://seu-app.vercel.app/api/jobs/process \
  -H "Authorization: Bearer SEU_TRIGGER_SECRET"
```

## Licenca

Defina a licenca conforme o uso desejado do projeto.
