# Stack y arquitectura actual

> Relevado el 2026-12-29 sobre `dev` (`1111d6f`), a partir del código.

Este documento muestra qué tecnologías usa Viaggiamo y cómo se conectan. Los recorridos de usuario están en [Flujos actuales](../flows.md).

## Stack tecnológico

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/stack-dark.png">
  <img alt="Stack tecnológico de Viaggiamo: frontend, backend, repositorio y entorno local" src="diagrams/stack.png">
</picture>

| Capa | Tecnologías |
|---|---|
| Frontend | Next.js 14, React 18, TypeScript, Tailwind CSS, React Hook Form, Zod, `graphql-request`, `next-pwa` |
| Backend | Python 3.11, FastAPI, Strawberry GraphQL, SQLAlchemy 2 (async), Alembic, PyJWT, Argon2, `slowapi` |
| Datos | PostgreSQL 15 con `pg_trgm` y `unaccent`; catálogo georef-ar importado desde CSV |
| Identidad | Email y contraseña, o Google |
| Calidad | pytest, Ruff, mypy, ESLint, Vitest, pre-commit, GitHub Actions |
| Entorno | Docker Compose, `uv`, `pnpm`, `just` |

- **Redis** está en Compose y en la configuración, pero ningún código lo usa. El rate limit se guarda en memoria del proceso.
- **`axios`** está instalado en el frontend, pero no se importa.
- **Deploy:** Vercel está conectado al repo y genera un preview por cada PR. Railway tiene su configuración en `backend/railway.json`, pero no se verificó si está activo. El detalle está en el [plan de deploy](../deploy/2026-05-01-deploy-produccion.md).
- **CI** corre en los PR y push a `main`, no en los PR a `dev`. Vitest no forma parte del CI.
- **`frontend/Dockerfile`** instala con `npm` y sin lockfile, aunque el proyecto usa `pnpm`.

## Arquitectura

![Arquitectura: el navegador llama a la API GraphQL, que resuelve el usuario, ejecuta los resolvers y accede a PostgreSQL](diagrams/architecture.svg)

- El navegador llama directo a `/graphql`; Next.js entrega la app y no hace de intermediario.
- `get_context` abre una sesión de base por pedido y resuelve el usuario a partir del JWT. Si el token es inválido, el pedido sigue como anónimo.
- La mayoría de las reglas vive en los resolvers. Solo los estados de reserva y el chat tienen un servicio propio (`app/services/`).

## Modelo de datos

![Modelo de datos: cuentas, viajes, seguimiento, chat y catálogo](diagrams/data-model.svg)

El diagrama muestra las claves y las columnas principales, no todas. Para que se lea, tampoco dibuja las líneas a `users` desde reservas, seguimiento y chat, que sí aparecen como FK dentro de cada tabla.

## Cómo actualizar los diagramas

Editá la fuente y volvé a generar la imagen. Commiteá las dos cosas.

| Imagen | Fuente | Herramienta |
|---|---|---|
| `diagrams/<nombre>.svg` | `diagrams/<nombre>.<tipo>.json` | [archify](https://github.com/tt-a1i/archify) v3.5.0 |
| `diagrams/stack.png`, `stack-dark.png` | `diagrams/stack.draft.html` | [stack-diagram](https://github.com/caru-ini/stack-diagram) |

Desde una carpeta temporal, con `ARCHIFY` apuntando a la carpeta `bin` de archify:

```bash
node $ARCHIFY/archify.mjs finalize sequence flow-chat.sequence.json flow-chat.html --quality showcase
node $ARCHIFY/export-svg.mjs flow-chat.html flow-chat.svg light
```

`data-model` usa `--quality standard`. Para comparar dos versiones de la arquitectura: `archify.mjs compare architecture <antes.json> <después.json>`.

Para el stack, con `STACK` apuntando a la carpeta de stack-diagram (necesita Playwright):

```bash
python3 $STACK/scripts/fetch_icons.py icons nextjs react typescript tailwindcss zod fastapi \
  strawberry=https://raw.githubusercontent.com/strawberry-graphql/strawberry/main/.github/logo.png \
  sqlalchemy postgresql redis docker github ghactions:github-actions railway vercel google uv pnpm user:lucide/user
python3 $STACK/scripts/build.py stack.draft.html icons stack.html --fonts $STACK/assets/fonts
python3 $STACK/scripts/render_png.py stack.html stack.png --selector .canvas --scale 2
```
