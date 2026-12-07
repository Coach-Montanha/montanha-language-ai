# Montanha Language AI

Plataforma de aprendizado de idiomas com IA do Ecossistema Montanha, focada em **micro-aprendizado de alta retenção**: treinos diários de 5 minutos com imersão contextual, repetição espaçada (SRS), reconhecimento de padrões de conversação e correção de pronúncia e gramática, com tutores de IA, streaks de aprendizado e histórico de respostas.

- **Produção:** https://montanha-language-ai.vercel.app
- **Guia técnico completo:** [DEV_GUIDE.md](DEV_GUIDE.md) — arquitetura, regras críticas de build/deploy e troubleshooting.
- **Regras específicas deste projeto para agentes:** [docs/AGENTS-PROJETO.md](docs/AGENTS-PROJETO.md) (complementa o [AGENTS.md](AGENTS.md) genérico do ecossistema).

## Stack

TanStack Start (SSR via Nitro, preset Vercel) + React 19 + TanStack Router + Tailwind CSS v4 + Supabase + tutores de IA. Gerenciador de pacotes **Bun** (não npm). Testes E2E com Playwright (`e2e/`, `tests/`).

## Desenvolvimento local

```bash
bun install        # instalar dependências
bun run dev        # servidor de desenvolvimento
bun run build      # build de produção (vite build + scripts/postbuild.mjs)
bun run test:e2e   # testes E2E com Playwright
bun run lint       # eslint
bun run format     # prettier
```

Pré-requisito: Bun. Não use `npm i` / `npm run dev` — o projeto usa Bun + TanStack Start.

## Variáveis de ambiente

Copie `.env.example` para `.env` e preencha. Variáveis confirmadas no código (`src/services/ecosystem-auth-service.ts`, `src/components/MasterAdminDashboard.tsx`, roteador de LLM):

| Variável | Uso |
|---|---|
| `VITE_SUPABASE_URL` | URL do projeto Supabase |
| `VITE_SUPABASE_ANON_KEY` | Chave anônima/publicável do Supabase (aceita também `VITE_SUPABASE_PUBLISHABLE_KEY`) |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Alias aceito para a chave do Supabase |
| `VITE_GEMINI_API_KEY` | Provedor de IA |
| `VITE_GROQ_API_KEY` | Provedor de IA |
| `VITE_CEREBRAS_API_KEY` | Provedor de IA |
| `VITE_SAMBANOVA_API_KEY` | Provedor de IA |
| `VITE_OPENROUTER_API_KEY` | Provedor de IA |

## Build e deploy

- Deploy na Vercel (time `Ecossistema Montanha`, plano Hobby), `vercel.json` com `buildCommand: bun run build`.
- Commite com o autor `Coach-Montanha <Coach-Montanha@users.noreply.github.com>` — a Vercel bloqueia deploys de outros autores.
- Duas salvaguardas obrigatórias contra o erro 500 no SSR: `"tslib": "^2.8.1"` em `dependencies` e `nitro.externals.inline: ["tslib"]` em `vite.config.ts`. Não remova nenhuma das duas.

Detalhes e troubleshooting em [DEV_GUIDE.md](DEV_GUIDE.md).

## Estrutura

```
├── src/
│   ├── routes/          # rotas (index, auth, boost, create, eco, master-admin)
│   ├── components/      # UI do tutor + ui/ (Radix)
│   ├── integrations/supabase/  # conexão Supabase
│   └── services/        # ecosystem-auth-service, serviços de IA
├── e2e/ tests/          # testes Playwright
├── public/              # PWA (manifest, sw.js, icons, robots.txt, sitemap.xml)
└── vite.config.ts       # Vite + Nitro (preset Vercel)
```

## Licença

[MIT](LICENSE)
