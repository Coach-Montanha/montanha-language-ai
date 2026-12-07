# Política de segurança

## Reportar uma vulnerabilidade

Não abra uma issue pública com os detalhes. Abra um **GitHub Security Advisory** neste repositório (aba Security) ou contate o mantenedor (@Coach-Montanha) descrevendo o problema, o impacto e, se possível, como reproduzir.

## Regras

- Nunca commite chaves de API, tokens, senhas ou credenciais — use `.env` (veja `.env.example`) e nunca suba o `.env`.
- As chaves de IA (`VITE_*_API_KEY`) são expostas no cliente por desenho do app atual: não coloque nelas permissões além do necessário e prefira chaves restritas por domínio/uso quando o provedor permitir.
- Mudanças em autenticação, RLS do Supabase ou no modo de impersonação (suporte técnico) exigem revisão.
