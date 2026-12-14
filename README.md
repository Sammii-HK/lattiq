<div align="center">

# Lattiq

**A local-first writing room. Your words are saved in the browser first, and merge with other people's when a room server is running.**

[Open the live demo](https://lattiq.vercel.app) · [Watch the tour (MP4)](docs/media/tour.mp4) · [Contributing](CONTRIBUTING.md) · [MIT licence](LICENSE)

![Two browsers editing one document at the same time, each showing the other person's named cursor and selection](docs/media/hero.gif)

</div>

> [!NOTE]
> The hosted demo is **device-only**: it has no room server, so your edits are not shared with other visitors. To try live collaboration, [run it locally](#quick-start). The recording above is from a local run.

Lattiq is a rich text editor built with [Next.js](https://nextjs.org), [Lexical](https://lexical.dev) and [Yjs](https://yjs.dev). There is no account and no database.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/home-dark.png">
  <img alt="The Lattiq home page: a headline reading Room to think, space to write, beside a note explaining where documents are stored" src="docs/media/home-light.png">
</picture>

## Contents

- [Why local-first](#why-local-first)
- [Features](#features)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [How it works](#how-it-works)
- [Measurements](#measurements)
- [Project structure](#project-structure)
- [Limitations](#limitations)
- [Contributing](#contributing)
- [Licence](#licence)

## Why local-first

In most web editors the server holds the document and your browser borrows it. Lattiq turns that round, following the ideas in Ink & Switch's [local-first software](https://www.inkandswitch.com/local-first/) essay: the copy in your browser is a full document in its own right, and the server is only there to pass changes between people.

That works because the document is a CRDT (conflict-free replicated data type). Two copies can be edited separately and combined later without anyone having to pick a winner.

It is also a learning project: the sync provider, room server and seed pipeline are written by hand and commented to be read.

## Features

### Write together

With the room server running, edits appear in every open copy of a document. You see other people's carets, selections and names, and who is in the room. Undo only reverses your own changes.

### Keep writing when the server goes away

Every change is written to IndexedDB. If the room server is unreachable, the status changes to **Offline, saved locally** and you carry on. When it returns, each side sends what the other is missing and the edits merge, even if you reloaded in between (the app itself still needs to be reachable to reload).

![The room server is stopped, two browsers each add a line, and both lines appear in both browsers once the server is back](docs/media/offline.gif)

### Rich text

Bold, italic, underline, three heading levels, bulleted and numbered lists, code blocks, quotes and links. Undo and redo use the usual keyboard shortcuts.

<img src="docs/media/formatting.gif" alt="Writing a roadmap with a heading, a bulleted list and a quote, then making a line bold and italic" width="760" />

### A reading shelf

Three public domain books ship with the app, so you can try the editor on something long: _The Yellow Wallpaper_ (about 6,000 words), _Alice's Adventures in Wonderland_ (about 27,000) and _Pride and Prejudice_ (about 127,000). Alongside them are a welcome page and three blank documents.

<img src="docs/media/shelf.gif" alt="Scrolling from the home page to the reading shelf, opening The Yellow Wallpaper and scrolling through it" width="760" />

## Quick start

You need Node.js 20 or newer and pnpm. `corepack enable` picks up the pnpm version pinned in `package.json`.

```bash
git clone https://github.com/Sammii-HK/lattiq.git
cd lattiq
pnpm install

pnpm dev        # terminal 1: the app on http://localhost:3000
pnpm dev:ws     # terminal 2: the room server on ws://localhost:3001
```

Open the same document in two browser windows and type in both. Then stop the room server, keep typing, and start it again.

No environment variables are needed for this. Without the room server, documents still work and save locally.

### Scripts

| Command | What it does |
| --- | --- |
| `pnpm build` | Production build |
| `pnpm start` | Serve the production build |
| `pnpm start:ws` | Run the room server |
| `pnpm lint` | Icon lint and ESLint |
| `pnpm typecheck` | TypeScript, no output |
| `pnpm test` | Tests for the icon lint |
| `pnpm test:e2e` | Production build, then Playwright: two-client sync, offline merge, seeds, access control and page errors. Uses your installed Google Chrome |
| `pnpm seed [docId]` | Regenerate `public/seed/*.yjs`. Book texts are downloaded once into `.lattiq-cache/` |
| `pnpm bench` | Run the benchmarks and overwrite `bench/results.json`. Run `pnpm seed` first, as it reads the cached book text |

## Configuration

| Variable | Read by | Purpose |
| --- | --- | --- |
| `NEXT_PUBLIC_WS_URL` | App, at **build time** | Room server URL. Unset in development means the local server; unset in production means device-only |
| `LATTIQ_ROOM_SECRET` | App and room server | Signs and checks room tokens. Unset means the room server accepts anyone |
| `ALLOWED_ORIGINS` | Room server | Comma-separated browser origins allowed to connect |
| `PORT` or `WS_PORT` | Room server | Port, 3001 by default |
| `LATTIQ_DATA_DIR` | Room server | Where rooms are saved, `.lattiq-data` by default |
| `LATTIQ_SEED_DIR` | Room server | Starting content for new rooms, `public/seed` by default |
| `NEXT_DIST_DIR` | App | Build output directory, `.next` by default |
| `BENCH`, `BENCH_RUNS`, `BENCH_KEYSTROKES`, `BENCH_MERGE_RUNS` | Playwright | Benchmark mode and sample sizes |

### Hosting live collaboration

The room server holds sockets and rooms in memory, so it needs a long-running host with a persistent disk; serverless functions will not do. Run a single instance, expose it over `wss://`, point health checks at `/healthz`, set `LATTIQ_ROOM_SECRET` (the same value for the app and the server), `ALLOWED_ORIGINS` and `LATTIQ_DATA_DIR`, then rebuild the app with `NEXT_PUBLIC_WS_URL`. More detail is in the [live sync report](docs/live-sync-report.md#what-deploying-would-need). The public demo does not run one.

## How it works

```mermaid
flowchart LR
  subgraph Browser
    L[Lexical editor] <--> Y[Y.Doc]
    Y <--> I[(IndexedDB)]
    S[Seed file] -- applied once --> Y
    Y <--> P[CollaborationProvider]
  end
  P <-- "WebSocket, signed token" --> R[Room server]
  R <--> F[(.yjs file per room)]
```

1. **Open.** The provider loads the document from IndexedDB and, the first time, applies its seed. Only then does it connect.
2. **Edit.** Lexical's Yjs binding turns each change into a Yjs update. It is written to IndexedDB and, when connected, relayed to everyone else in the room.
3. **Reconnect.** Both sides swap state vectors (a short summary of what each already has) and send only the difference. There is no separate queue of offline edits.

Some details worth reading in the code:

- **Seeds cannot duplicate.** Each is generated by a headless Lexical editor with a fixed Yjs client ID, so the browser and the server can both apply one and end up with a single copy.
- **The provider never gives up.** It reconnects with capped, jittered backoff and uses a heartbeat to spot sockets that have silently died.
- **Room names are checked.** Only `doc-` plus a lowercase slug is accepted, because the name becomes a file name. With a secret set, each connection also needs a one-hour HMAC token for that exact room.

The longer explanations are in [`docs/concepts/`](docs/concepts/README.md). These are study notes written around the project, and [`plan.md`](plan.md) is the original plan; both mention ideas that were never built.

## Measurements

Recorded on 20 November 2026 with a production build, two headless Chrome contexts and the room server, all on one Apple M3 with no network throttling. They predate the current interface and have not been re-run since.

| What was timed | Median |
| --- | --- |
| Open Pride and Prejudice from IndexedDB, room server down | 213 ms |
| Open it on a first visit (seed over HTTP, then sync) | 269 ms |
| Keystroke in one client to the character in the other | 1.4 ms |
| Offline edits from two clients merged, once both had reconnected | 21 ms |

These are localhost figures, so add real network round trips. The last row excludes the wait before reconnecting. Method and raw results: [live sync report](docs/live-sync-report.md), [`bench/results.json`](bench/results.json).

## Project structure

```text
src/
  app/                  home page, document page, token route
  components/editor/    editor, toolbar, presence, sync status, theme
  hooks/                opens a document session for the editor
  lib/
    yjs/                provider (sync, presence, reconnect) and document session
    seed/               seeded document list, Gutenberg client, text parser
    constants.ts        the document catalogue
    room-token.ts       HMAC room tokens and the room name rule
server/index.ts         room server
scripts/                seed builder and icon lint
public/seed/            generated seed files, committed
e2e/                    Playwright tests and benchmarks
bench/                  benchmark results
docs/                   reports, study notes and README media
```

## Limitations

- **Not an offline web app.** There is no service worker. An open page keeps working without a connection, but loading or reloading needs the app to be reachable.
- **No accounts or permissions.** Names are random per tab. A token shows that a connection was issued for a real document, not who holds it: anyone who can reach the app can get one, and everyone on a deployment shares the same rooms.
- **A fixed set of documents.** You cannot create, rename or delete documents, and there is no export.
- **Browser storage is not a backup.** Clearing site data removes local documents.
- **One room server instance**, with up to 50 clients per room.
- **Block buttons need some text.** In a completely empty document, the heading button does nothing until you have typed.
- **Books were imported from plain text.** _The Yellow Wallpaper_ has no formatted headings, _Pride and Prejudice_ is full of illustration markers from its source, and _Alice_ starts with one.

## Contributing

Issues and pull requests are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

[MIT](LICENSE). Copyright (c) 2026 Sammii Kellow.

The licence covers this project's own code. The book texts, template logos and dependencies are not covered; see [NOTICE.md](NOTICE.md).
