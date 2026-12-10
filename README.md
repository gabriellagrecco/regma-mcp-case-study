# Regma MCP: an AI agent running a SaaS as the signed-in user

The official MCP (Model Context Protocol) server for [Regma](https://regma.com.br), the multi-tenant SaaS I build for content agencies. Claude, from the Claude app or from Claude Code, can work inside the product as the person who connected it, under the same rules and permissions that person has in the app.

**33 tools · 5 product areas · in-house OAuth 2.1 server · 2 access levels · live since December 9, 2026**

![Cover](images/page-01.png)

> The product source code is private. This repository documents the project. Full case study (PDF, 10 pages): [English](case-study-regma-mcp-en.pdf) · [Português](estudo-de-caso-mcp-regma-pt.pdf)

## The problem

Regma brings together a CRM, a content calendar with client approval, client files, tasks, finance and WhatsApp. Its users spend the day switching screens. The goal was to let them ask Claude in plain language and have it do the work directly in Regma.

Plugging an API into Claude is the easy part. The hard part is deciding what the agent must not do. When it acts, Regma shows the action as done by the user, and to the agency's client, the user is the one who sent the message. Three questions shaped the design:

1. Who is the agent when it acts?
2. How far does it go without asking?
3. How do you cut its access instantly?

## What I built

| Area | Tools | What they do |
|---|---|---|
| Content | 8 | `listar_clientes_conteudo`, `listar_pecas`, `ver_peca`, `criar_peca`, `atualizar_peca`, `comentar_peca`, `enviar_para_aprovacao`, `apagar_peca` |
| CRM | 8 | `buscar_contatos`, `ver_contato`, `listar_fases_do_funil`, `criar_contato`, `atualizar_contato`, `registrar_atividade`, `enviar_mensagem_ao_cliente`, `apagar_contato` |
| Productivity | 8 | `listar_tarefas`, `criar_tarefa`, `atualizar_tarefa`, `apagar_tarefa`, `listar_anotacoes`, `criar_anotacao`, `atualizar_anotacao`, `apagar_anotacao` |
| Client files | 5 | `preparar_envio_de_arquivo`, `salvar_material_do_cliente`, `anexar_arte_na_peca`, `listar_materiais_do_cliente`, `apagar_material` |
| Finance | 4 | `resumo_financeiro`, `listar_lancamentos`, `criar_lancamento`, `apagar_lancamento` |

Tool names are in Portuguese, like the product. Files go from the user's computer straight to storage through a signed upload link, so they never hit the serverless body limit.

## How it works

```mermaid
flowchart TD
    A["Claude app or<br>Claude Code"] -->|"1. dynamic client<br>registration"| B["Regma OAuth 2.1<br>server"]
    B -->|"2. Regma login +<br>consent screen (level)"| C["Access token<br>1 h, rotating refresh"]
    C -->|"3. every request"| D["/api/mcp<br>33 tools"]
    D -->|"4. same routes<br>the app uses"| E["Regma routes<br>permissions + ownership"]
    E --> F[("PostgreSQL<br>multi-tenant")]
    G["Settings → AI Connections"] -.->|"5. disconnect: next<br>request is refused"| D
```

The key decision is step 4. The tools call the same route handlers the app calls when a person clicks, so there is no second copy of the business rules for the agent. It hits the same guardrails as the user.

![How it works](images/page-05.png)

## Security model

![Consent screen and access levels](images/page-06.png)

- **Two levels, chosen at connect time.** *Limited* reads, creates, edits, moves stages and uploads files, but deletes nothing and sends no free-form message to the client. *Full* adds deleting and free-form WhatsApp messages, and only the account owner can grant it.
- **Inherited permissions.** A team member without access to Finance gets an agent without access to Finance.
- **Ownership on every record.** Every action checks that the client, task or entry belongs to the requesting account.
- **Structure out of reach.** Code, database and schema never go through the MCP, not even at the Full level.
- **Tokens that expire.** Access tokens last 1 hour and refresh tokens rotate on every use. Only hashes are stored. Unused connections lapse, and reconnecting revokes the previous grant.
- **Instant disconnect.** The connection is checked on every request, so disconnecting in Settings cuts access on the very next call.
- **One more layer, in the agent.** The server instructs Claude to confirm before messaging a client or deleting. It is an extra layer, not the only one.

![Guardrails and AI Connections](images/page-07.png)

## A production bug: a request stuck for 60 seconds, every minute

The night it went live, the Vercel logs showed one `Task timed out` per minute.

The code assumed Claude Code spoke the 2025 version of the protocol. It was already on the July 2026 version, which opens a permanent notification channel when the server says its tool list may change. A stateless serverless function never sends that notice, so the channel stayed open until the 60-second limit and then reopened.

The fix was to stop announcing what the server would never deliver:

```ts
capabilities: { tools: { listChanged: false } }
```

One line, plus an automated test that failed before it. In a fresh Claude Code session, no request got stuck. From going live (10:20 PM) to the fix in production (11:32 PM): 1 hour 12 minutes.

![Production bug](images/page-08.png)

## Results

- Live since December 9, 2026, at `regma.com.br/api/mcp`.
- Connected in the Claude app on the phone (Limited) and in Claude Code (Full).
- First real use: a client's PDFs saved to their folder, from a conversation with Claude.
- Independent code review before opening it up. The findings were fixed and shipped the same night.

## How I worked

Spec → task plan → tests first → code with Claude Code → independent review → production and logs.

The spec, the plan, the code and the production deploy all happened on the same day: 1 hour 17 minutes from the server's first commit to production. An automated check runs the app's real routes against a fake database and covers login, tokens, access levels and tools.

**Stack:** Next.js 16, TypeScript, Prisma, PostgreSQL (Supabase), Vercel, the official MCP SDK, OAuth 2.1 with PKCE, Claude Code.

## About me

I'm Gabriella Grecco, founder of Regma. I build the whole product, from design to production, with Claude Code. I ran the process before I automated it. That's how I know where the agent has to stop.

What I can build for you:

- An MCP server for your product, so Claude can operate your SaaS or internal system as the signed-in user.
- Secure access for AI agents: OAuth, access levels, inherited permissions and instant disconnection.
- From process to shipped product: spec, tested code and deployment.
