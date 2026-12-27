# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Project

Arcade Vault — an online gaming platform where users play and compete for points. The UI copy is in Spanish.

## Commands

```bash
npm run dev           # dev server on port 3000
npm run build         # production build
npm run start         # serve the production build
npm run lint          # ESLint over the whole repo, including references/
npx eslint app components lib   # lint application code only
npx tsc --noEmit      # type check
npm run format        # Prettier write over the whole repo
npm run format:check
```

No test runner is configured. Verify changes with lint, type check, build and the spec's acceptance criteria. Format only the files you touch: `npm run format` rewrites many unrelated ones.

Environment variables go in `.env.local` (see `.env.template`): Supabase URL and publishable key, plus `RESEND_API_KEY`.

## Spec Driven Design

Features start as a numbered spec in `specs/NN-slug.md`, written with `/spec` and implemented with `/spec-impl` (sources in `.agents/skills/`). A spec moves `Borrador` → `Aprobado` → `Implementado`; only the human marks it `Aprobado`, and implementation happens on a branch `spec-NN-slug`. Read the latest specs before extending a feature: they record why things are the way they are.

## Skills

Usa siempre /frontend-design para diseñar la interfaz de usuario.

## Architecture

Next.js 16 App Router, React 19, TypeScript, Supabase, Resend. `@/*` maps to the repo root.

### Data

- Games and scores live in the Supabase tables `games` and `scores`; row types are hand-written in `lib/supabase/types.ts`. There are no migrations in the repo, so schema changes happen on the remote project (Supabase MCP server in `.mcp.json`).
- Server Components read with `await createClient()` from `lib/supabase/server.ts`; Client Components use `createClient()` from `lib/supabase/client.ts`. A page can do both: `/hall-of-fame` renders the first tab on the server and fetches the other tabs in the browser.
- The server client's `setAll` has no `try/catch` and there is no `proxy.ts` refreshing sessions; both matter once Supabase Auth is added.
- There is no real auth and no RLS yet. `UserContext` is a mock login stored in `localStorage` (`av_user`); the name saved with a score is a separate key (`av_player_name`), and `scores.user_id` is `null`.
- `app/data/*.ts` are empty leftovers of the old mock data.

### Game routes

- `/games/[id]` is the detail page and leaderboard for every game, driven by the `games` row.
- `/games/[id]/play` is a **placeholder**: a timer invents the score and nothing is saved.
- A real game gets a static route that overrides it, as `app/games/asteroids/play/page.tsx` does.

A game is split in two: a canvas component (`components/games/AsteroidsGame.tsx`) that owns the game loop, and a play page that owns the HUD, pause, game-over modal and score insert. The component is loaded with `dynamic(..., { ssr: false })`, takes `paused` and `onScoreChange`/`onLivesChange`/`onLevelChange`/`onGameOver`, reads them through refs so the loop effect runs once, and is restarted by changing its `key`.

Adding a game also needs a `games` row whose `id` matches the route folder and whose `cover` names a CSS cover class in `app/globals.css`.

### Styling

Tailwind v4 is imported, but screens are styled with the hand-written classes in `app/globals.css` (`av-*`, `btn`, `neon-*`, theme variables in `:root`) plus some inline styles. Follow that rather than introducing utility-class styling.

### Reference material

`references/templates/` holds the HTML/JSX design prototypes the screens were ported from, and `references/started-games/` holds vanilla JS games still to be integrated. Neither is part of the app.

## Gotchas

- `.claude/settings.json` runs `.claude/hooks/format-and-lint.sh` after each edit, but on Windows it exits without doing anything (backslash paths fail its project-directory check). Run Prettier and ESLint on edited files yourself.
- `.claude/skills/spec` and `spec-impl` are committed as plain files containing a path, not as symlinks, so those commands may not load. Follow `.agents/skills/*/SKILL.md` directly if so.
