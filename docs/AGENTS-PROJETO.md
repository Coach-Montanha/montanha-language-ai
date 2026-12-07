# AGENTS — Montanha Language AI (camada específica do projeto)

> Complementa o `AGENTS.md` da raiz, que é o template genérico do Ecossistema Montanha (regras de UI/acessibilidade e armadilhas da Vercel). Este arquivo traz **só o específico deste projeto**. Em caso de conflito, vale o mais restritivo.

## O que é

Plataforma de micro-aprendizado de idiomas com IA: treinos diários de 5 min, SRS, streaks, tutores de IA. TanStack Start (SSR/Nitro) + React 19 + Tailwind v4 + Supabase.

## Comandos

```bash
bun install
bun run dev
bun run build        # vite build + scripts/postbuild.mjs
bun run test:e2e     # Playwright
bun run lint
```

## Regras específicas

- **Gerenciador de pacotes é o Bun** — não use npm para instalar/rodar.
- **Autor de commit obrigatório:** `Coach-Montanha <Coach-Montanha@users.noreply.github.com>` — outro autor bloqueia o deploy na Vercel (time `Ecossistema Montanha`, plano Hobby).
- **Salvaguardas do erro 500 no SSR (nunca remover):** `"tslib": "^2.8.1"` em `dependencies` e `nitro.externals.inline: ["tslib"]` em `vite.config.ts`.
- **Nunca mover `DEV_GUIDE.md` para `public/` ou `dist/`** — documento interno, não pode ser servido via HTTP.
- **Não reescrever o histórico publicado** (este projeto já foi conectado ao Lovable; ver aviso no `AGENTS.md` da raiz).
- **Variáveis de ambiente:** `VITE_SUPABASE_URL` + `VITE_SUPABASE_ANON_KEY` (ou `VITE_SUPABASE_PUBLISHABLE_KEY`) e as 5 chaves `VITE_*_API_KEY` de IA — ver `.env.example`.
- **Auth:** PIN de 10 dígitos e e-mail; `src/services/ecosystem-auth-service.ts` centraliza a conexão Supabase; banner de impersonação de suporte em `src/components/ImpersonationBanner.tsx`.
- **Fuso horário:** datas de treino/streak devem ser calculadas no fuso do usuário (UTC normalizado ou `date-fns`); não assuma o fuso do servidor.
