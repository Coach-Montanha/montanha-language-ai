# Como contribuir

## Fluxo

1. Crie uma branch a partir da `main`.
2. Antes de abrir o PR, rode `bun run build` e `bun run lint` — só envie com ambos verdes.
3. Commite com o autor `Coach-Montanha <Coach-Montanha@users.noreply.github.com>` (a Vercel bloqueia deploys de outros autores).
4. Abra o PR para a `main` descrevendo o que mudou e como foi testado. **Não mergeie direto na `main`.**

## Regras

- Não commite chaves, tokens ou credenciais — veja [SECURITY.md](SECURITY.md).
- Não remova `"tslib": "^2.8.1"` de `dependencies` nem o `inline: ["tslib"]` do Nitro — sem eles o SSR dá erro 500 na Vercel.
- Não mova `DEV_GUIDE.md` para `public/` ou `dist/` (documento interno; exposição via HTTP).
- Siga as regras do [AGENTS.md](AGENTS.md) e do específico [docs/AGENTS-PROJETO.md](docs/AGENTS-PROJETO.md).
