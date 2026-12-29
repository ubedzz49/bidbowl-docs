# Bid & Bowl: build contract

Cricket auction + tactical match game. Three modes: **Solo / same device** (offline), **Online** (strangers), **Friends** (room code).
Every repo is a sibling folder in `bidbowl-services/`. This file is the source of truth between repos.

| Folder | GitHub repo | Stack | Port (container) |
|---|---|---|---|
| engine | bidbowl-engine | TypeScript, zero deps, pure | library |
| gateway | bidbowl-gateway | Go | 8080 |
| identity-service | bidbowl-identity-service | Node 22, Fastify 5, Postgres schema `identity` | 4000 |
| matchmaking-service | bidbowl-matchmaking-service | Node 22, Fastify 5, Redis | 4001 |
| game-service | bidbowl-game-service | Node 22, `ws`, Redis | 4002 |
| stats-service | bidbowl-stats-service | Node 22, Fastify 5, Postgres schema `stats`, Redis stream | 4003 |
| web | bidbowl-web | Vite 6, React 18, TS, Tailwind 4 (built in), Three.js, Capacitor | static |
| local-dev | bidbowl-local-dev | docker compose, Caddy on **127.0.0.1:8095** | |
| e2e | bidbowl-e2e | vitest API tests, Playwright UI flows | |
| docs | bidbowl-docs | HLD, LLD, guides, store assets | |

## Rules for every repo
- Personal project. Never mention or use anything from an employer. No real player, league or franchise names anywhere, including comments, tests and commit messages.
- TypeScript strict, ESM, NodeNext. Layers: `domain/` (pure) <- `application/` (use cases) <- `infra/` (db, redis, http clients) <- `http/` or `ws/`. Domain never imports infra. Use a named pattern only where it earns its place (Strategy, State, Command, Observer, Repository, Adapter, Factory).
- Comments only where the code cannot say why. Plain English in docs, no em dashes.
- `GET /healthz` (process up) and `GET /readyz` (deps reachable) on every service. pino JSON logs with `x-correlation-id`.
- Vitest / go test; tests must be fast and must test behaviour. GitHub Actions CI on push and PR: install, typecheck/vet, test, build.
- Dockerfile: multi stage, non-root, node:22-alpine.
- Engine dependency: during development `"@bidbowl/engine": "file:../engine"`; the integrator switches it to a release tarball later. Do not vendor or copy engine code.
- Do NOT git init, commit, push or create repos. The integrator does that.

## Engine
`engine/src/types.ts` is the contract. Offline the web client runs the engine itself; online the game-service runs it. Same loop in both: `step(cmd)`, publish view + events, `setTimeout(nextWakeAt - now, TICK)`.

## Public HTTP API (through the gateway at `/api`, gateway strips `/api`)
Errors are always `{ "error": { "code": "SNAKE_CASE", "message": "human text" } }` with a fitting status.
The gateway validates `Authorization: Bearer <jwt>` (HS256, `JWT_SECRET`, claims `sub`, `name`, `kind: guest|crazygames`, `exp`) and forwards `x-user-id`, `x-user-name` (URI-encoded). It always strips those headers from the client. Services trust them only because nothing but the gateway can reach them. `/internal/*` is never routed by the gateway (404); internal calls carry `x-internal-token: INTERNAL_TOKEN`.

Identity (`/api/identity`)
- `POST /identity/guest` public `{ name?: string, deviceId: uuid, deviceSecret: string(32+) }` -> `{ token, expiresAt, user }`. Same deviceId + secret returns the same user; wrong secret 401. The secret is stored hashed.
- `POST /identity/crazygames` public `{ token }` -> same. Verifies the CrazyGames RS256 user token with their public key (`https://sdk.crazygames.com/publicKey.json`, cached 1h) and `gameId` when `CRAZYGAMES_GAME_ID` is set. Verifier is an interface so tests inject a fake.
- `GET /identity/me`, `PATCH /identity/me` `{ name?, avatar? }`. User: `{ id, name, avatar, kind, createdAt }`. Name 3-20 chars, same validation as team names (engine validateTeamName).

Matchmaking (`/api/play`)
- `POST /play/queue` `{ team: { name, color, emblem } }` -> Ticket. Idempotent for a user already queued.
- `GET /play/queue` -> Ticket (client polls every 1.5s; polling is also the heartbeat, 12s without a poll drops the player).
- `DELETE /play/queue` leave.
- `POST /play/queue/ready` ask to start early.
- Ticket: `{ status: 'waiting'|'matched'|'expired'|'none', players: [{ name, color, emblem, ready, you }], needed: 4, max: 6, startsAt: epochMs, game?: GameTicket, message? }`
- Queue rule: the window opens when the first player joins and lasts 180s (`QUEUE_WINDOW_MS`). 6 players: start now. 4+ and everyone ready: start now. Window over with 4+: start. Window over with fewer than 4: status `expired`, message "Not enough players online right now. Play against the computer or invite your friends." If the first player leaves, the window keeps the oldest remaining player's join time.
- `POST /play/rooms` `{ team, format, maxPlayers 2-8, fillWithCpu, tournament }` -> Room. `GET /play/rooms/:code`, `POST /play/rooms/:code/join` `{ team }`, `PATCH /play/rooms/:code/team`, `PATCH /play/rooms/:code/settings` (host), `POST /play/rooms/:code/ready`, `POST /play/rooms/:code/start` (host, 2+ humans), `POST /play/rooms/:code/leave` (host leaving passes the host to the next player), `POST /play/rooms/:code/kick` `{ userId }` (host), `POST /play/rooms/:code/rematch` (after a game: room goes back to open with the same people).
- Room: `{ code, status: 'open'|'playing'|'closed', hostId, format, tournament, maxPlayers, fillWithCpu, players: [{ userId, name, team, ready, host, online }], game?: GameTicket }`. Code: 6 chars from `ABCDEFGHJKMNPQRSTUVWXYZ23456789`. Rooms expire after 30 min idle.
- A user is in one place at a time and the latest choice wins: joining the queue or a room leaves the old waiting room or queue. Only a match under way answers 409 `IN_GAME`.
- `GET /play/active` -> `{ game: GameTicket | null, roomCode? }` so a reopened app can rejoin. `DELETE /play/active` -> 204: quit the live game (and its room) for good; the computer plays the seat on.
- GameTicket: `{ gameId, seat, ticket, wsPath }`. `ticket` = base64url(JSON{gameId, seat, userId, exp}) + "." + base64url(HMAC-SHA256(payload, TICKET_SECRET)), valid 3h. `wsPath` = `/api/game/ws`.
- Two players may not have the same team name (case-insensitive) or colour in one game: append " 2" / pick a free colour when the game is created.

Game service
- `POST /internal/games` `{ gameId, source: 'online'|'friends', roomCode?, format, tournament, seats: [{ userId|null, name, color, emblem, control }] }` -> 201. Idempotent on gameId.
- `POST /internal/games/:id/quit` `{ userId }`: the seat goes to the computer for good, its socket closes and the result no longer counts for that user.
- `GET /internal/games/:id` -> `{ status: 'live'|'finished'|'gone' }`.
- `GET /game/ws?ticket=...` WebSocket. JSON messages:
  - client -> `{ t: 'cmd', id: number, cmd: Command }`, `{ t: 'ping', ts }`, `{ t: 'emote', key }` (keys: gg, wow, sweat, laugh, fire, clap; 1 per 2s)
  - server -> `{ t: 'hello', now, view, seat, seatsOnline: number[] }`, `{ t: 'update', now, seq, view, events }`, `{ t: 'reject', id, code, message }`, `{ t: 'pong', ts, now }`, `{ t: 'emote', seat, key }`, `{ t: 'presence', seatsOnline }`, `{ t: 'bye', reason }`
  - The server overwrites `seat` in commands with the ticket's seat and only accepts player commands (BID, PASS, READY, SET_LINEUP, TOSS_CHOICE, PICK_*, BAT_CHOICE, BOWL_CHOICE, IMPACT_SWAP). `timing` is dropped.
  - A new socket for a seat replaces the old one (`bye: replaced`). Seat offline for 15s -> SET_AWAY true (computer plays on); back -> false. No humans connected for 120s -> game abandoned. Heartbeat ping every 20s. Max message 4 KB, 20 msg/s per socket.
- Snapshot of the state to Redis `bidbowl:game:{id}` (TTL 2h), debounced 500ms and on phase changes; on boot the service resumes live games.
- When finished (or abandoned): XADD to stream `bidbowl:events` field `data` = JSON `{ type: 'game.finished'|'game.abandoned', gameId, source, format, finishedAt, seats: [{ seat, userId, teamName, color, emblem, rank, wins, losses }], awards }`. Matchmaking also reads this stream (own consumer group) to clear `active` and reopen rooms.

Stats (`/api/stats`)
- `GET /stats/leaderboard?period=week|all` public -> `{ rows: [{ rank, userId, name, avatar, points, titles, games }], you? }`. Points: champion 100, runner-up 60, then 30, 20, 10, 10. Friends games count for history, not the leaderboard.
- `GET /stats/me` -> `{ games, titles, wins, losses, bestRank, history: last 20 }`.
- `GET /stats/save`, `PUT /stats/save` `{ version, data }` cloud save of offline progress, max 64 KB, optimistic `version`.
- Names on the leaderboard: snapshot of `x-user-name` / event data; no call to identity needed.

## Gateway routes
`/identity/*` -> identity (guest and crazygames public), `/play/*` -> matchmaking, `/game/ws` -> game-service (public at the gateway, the ticket authenticates; must support WebSocket upgrade with no read/write timeout), `/stats/*` -> stats (leaderboard public, but forward the user when a valid token is present). CORS from `ALLOWED_ORIGINS` (comma list, supports `https://*.example.com`). Per-IP and per-user token bucket rate limits by env.

## Local stack
`http://localhost:8095` web, `/api/*` gateway. Compose project `bidbowl`, one Postgres (schema + role per service), one Redis with password, `scripts/make-env.sh` generates random secrets to a gitignored `.env`. It must share nothing with other stacks on the machine.

## Web client
`GameSession` (Strategy) hides where the engine runs:
```ts
interface GameSession {
  readonly mode: 'local' | 'online';
  getSnapshot(): { view: GameView; online: number[]; connection: 'ok' | 'reconnecting' | 'closed' };
  subscribe(onChange: () => void): () => void;
  onEvents(cb: (events: GameEvent[], view: GameView) => void): () => void;
  send(cmd: Command): void;
  now(): number;            // server-corrected or pausable clock
  pause?(): void; resume?(): void;
  localSeats: number[];     // seats this device controls
  leave(): void;
}
```
`PlatformAdapter` (Adapter): `web`, `crazygames`, `native` (Capacitor). `init`, `gameplayStart`, `gameplayStop`, `loadingStop`, `happyTime`, `getUser`, `getUserToken`, `showInterstitial`, `showRewarded`, `saveItem/loadItem`, `invite(roomCode)`, `incomingRoomCode()`, `muted()`, `haptic(kind)`, `shell: 'web' | 'app' | 'portal'`.

3D match scene, `web/src/scene/`:
```ts
export interface MatchSceneApi {
  setTeams(batting: TeamLook, bowling: TeamLook): void; // TeamLook = { color: string; accent: string }
  setPlayers(p: { striker: string; nonStriker: string; bowler: string; bowlStyle: 'pace' | 'spin' }): void;
  idle(): void;
  playBall(ball: BallResult, durationMs: number): Promise<void>; // whole delivery + shot + outcome inside durationMs
  celebrate(kind: 'four' | 'six' | 'wicket' | 'win'): void;
  setQuality(q: 'low' | 'medium' | 'high'): void;
  resize(): void;
  dispose(): void;
}
export function createMatchScene(canvas: HTMLCanvasElement, opts: { quality?: 'low'|'medium'|'high'; onContact?: () => void; onOutcome?: (b: BallResult) => void }): MatchSceneApi;
```
Sounds, `web/src/audio/`: everything synthesised with WebAudio at runtime, no audio files:
```ts
export const sound: { unlock(): void; play(k: SoundKey): void; crowd(level: 0|1|2|3): void; music(on: boolean): void; setVolumes(v: { sfx: number; music: number }): void; setMuted(m: boolean): void };
type SoundKey = 'tap'|'bid'|'outbid'|'tick'|'hammer'|'sold'|'unsold'|'coin'|'bat'|'four'|'six'|'wicket'|'over'|'win'|'lose'|'whoosh'|'error';
```
