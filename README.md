# Mirro

Mirro is a collaborative infinite canvas for team workshops. People can create an account, create a board, invite teammates with a six-character join code, and edit sticky notes and diagrams together.

## Features

- Infinite canvas with pan and zoom, sticky notes, text, rectangles, ellipses, frames, and connectors
- Selection, moving, resizing, and per-user undo and redo
- Live collaboration with Yjs document updates and cursor presence
- Accounts, board membership, join codes, and owner, editor, commenter, and viewer roles
- Comments and mentions on boards
- Asynchronous facilitator actions for sticky-note summaries, clustering, and text-to-diagram
- Board snapshots and incremental Yjs update logs when using persistent local storage
- Optional evaluation endpoints for automated board tests

The facilitator currently uses local heuristics and does not require an AI API key.

## Run locally

Requirements: Node.js 22 or later.

```sh
npm install
npm run dev
```

Open <http://localhost:5173>. The Express API and WebSocket sync service run on port `8787`. For a production build served by the local API:

```sh
npm run build
npm start
```

## Accounts and join codes

Create an account with a name, email address, and password of at least eight characters. Create a board from the workspace home, then share its join code with teammates. New members create accounts and enter the code to join as editors.

Locally, `DATA_DIR` (default `./data`) stores account records and salted scrypt password hashes, sessions, board memberships, join codes, Yjs snapshots, and update logs. Set `DATA_DIR` to a persistent directory if you run the server outside local development.

## API evaluation hooks

Set `ENABLE_EVAL=1` to enable the test session endpoint:

```sh
ENABLE_EVAL=1 npm start
```

`POST /api/eval/session` returns `board_id` and owner, editor, commenter, and viewer bearer tokens. Use the token in `Authorization: Bearer <token>` for `/api/boards/{board_id}/objects`. REST object writes update the same Yjs document used by the canvas, so connected clients receive them through realtime sync.

## Live deployment

- **Frontend:** <https://mirro-canvas.vercel.app>
- **Backend health:** <https://mirro-canvas.vercel.app/api/health>
- **Repository:** <https://github.com/codeM2-hub/accro_job2>

The Vercel deployment uses Neon for durable account metadata and Yjs update storage. Evaluation hooks are enabled in production with `ENABLE_EVAL=1`.

## Architecture

- **Web client:** React and Vite
- **API and sync server:** Express, HTTP, and WebSockets
- **Shared board state:** one Yjs document per board; concurrent document updates merge through CRDT state
- **Local persistence:** snapshots plus an append-only update log, compacted into snapshots every 80 updates
- **AI worker:** asynchronous jobs add ordinary board objects through the shared document, making their results collaborative and undoable

## Deployment limits

The Vercel API stores account and board metadata, plus Yjs snapshots and update logs, in Neon. Local runs use the `DATA_DIR` file store. Realtime fanout across multiple instances still needs a shared pub/sub service. Comments and version history are currently held in process memory.

The current diagram and summary actions are local heuristics rather than calls to an external AI model. They work without an API key.
