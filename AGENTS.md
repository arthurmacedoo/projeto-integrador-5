# Expo HAS CHANGED

Read the exact versioned docs at https://docs.expo.dev/versions/v57.0.0/ before writing any code.

---

# Guia para agentes e colaboradores — TchôEduca

App de educação financeira contra golpes (Pix e WhatsApp) para a Baixada Cuiabana.
Expo SDK 57 + Expo Router, TypeScript estrito, Zustand e Firebase (Auth + Firestore).

## Comandos

- `npm run web` — roda no navegador
- `npm run typecheck` — validação de tipos; rode antes de cada commit
- `npm run deploy:gh-pages` — publica no GitHub Pages
- `node --env-file=.env scripts/seed.mjs` — popula o Firestore

## Convenções

- Imports com o alias `@/` (ex.: `@/services/trail.service`).
- Lógica de negócio (XP, nível, progresso) fica em `store/` e `services/`; as telas em `app/` só exibem o estado.
- Estilo com `StyleSheet`/estilos inline usando os tokens de `constants/theme.ts` (`useAppTheme`). Não use cores fixas: o modo de alto contraste depende dos tokens.
- Todo elemento tocável precisa de `accessibilityRole` e `accessibilityLabel` quando o texto não for autoexplicativo.
- O conteúdo das lições existe em dois lugares: `constants/lessons.ts` (fallback offline) e `scripts/seed.mjs` (Firestore). Ao alterar uma lição, atualize os dois.
- Textos da interface, comentários e mensagens de commit em português.
- Nunca commite o `.env`.
