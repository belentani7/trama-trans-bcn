# AGENTS.md — trama-trans-bcn

Contexto breve y determinista para agentes que trabajen en este repositorio.

## Stack
- Tipo detectado por auditoría: react
- Dependencias clave: react, vite, typescript, tailwindcss
- Ecosistemas: npm, github-actions

## Comandos
- `npm run build` — vinext build
- `npm run db:generate` — drizzle-kit generate
- `npm run dev` — vinext dev
- `npm run lint` — eslint app tests vite.config.ts next.config.ts eslint.config.mjs drizzle.config.ts db worker --ignore-pattern dist --ignore-pattern .next
- `npm run start` — vinext start
- `npm run test` — node --test tests/product-source.test.mjs
- `npm run test:rendered` — node --test tests/rendered-html.test.mjs

## Reglas para agentes
- No reescribir historia ni hacer force-push.
- No tocar assets de audio, vídeo, letras, prompts ni composiciones.
- Cambios pequeños y verificables; ejecutar lint/test si existen.
- No commitear secretos ni ficheros `.env`.
