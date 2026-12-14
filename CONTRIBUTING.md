# Contributing to Lattiq

Bug reports, fixes and small, focused features are all welcome.

## Reporting a bug

[Open an issue](https://github.com/Sammii-HK/lattiq/issues) with what you did, what you expected and what happened. Say which browser you used, whether a room server was running and what the status indicator above the editor showed.

## Set up

You need Node.js 20 or newer and pnpm (the version is pinned in `package.json`, so `corepack enable` picks it up).

```bash
git clone https://github.com/Sammii-HK/lattiq.git
cd lattiq
pnpm install
pnpm dev        # terminal 1: the app on http://localhost:3000
pnpm dev:ws     # terminal 2: the room server on ws://localhost:3001
```

For a pull request, fork the repository first and clone your fork.

## Before you open a pull request

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm test:e2e
```

`pnpm test:e2e` makes a production build and runs Playwright against it. It drives your installed Google Chrome and needs ports 3100 and 3101 to be free.

## Guidelines

- Keep each pull request to one change, and say why it is needed.
- Changes to sync, persistence, seeding or room access need a test in [`e2e/sync.spec.ts`](e2e/sync.spec.ts).
- The wire protocol is implemented twice, in [`collaboration-provider.ts`](src/lib/yjs/collaboration-provider.ts) and [`server/index.ts`](server/index.ts). Change both together.
- If you change the welcome text or the text parser, run `pnpm seed` and commit the new files. A changed seed does not merge cleanly into documents people already have, so raise it in an issue first.
- UI icons come from `lucide-react`. `pnpm lint` rejects typed symbols, emoji and other icon libraries.
- The interface follows the system light or dark setting, so check both.
- Write interface copy and documentation in UK English.
- If a change alters what the README images show, update them in `docs/media/`.

## Licence

By contributing, you agree that your contribution is licensed under the [MIT licence](LICENSE).
