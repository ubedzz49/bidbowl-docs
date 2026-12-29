# High level design

## What it has to do

| Mode | Where the rules run | Needs a server |
|---|---|---|
| Solo against the computer | in the browser | no |
| Friends on one device | in the browser | no |
| Online with 4 to 6 strangers | game-service | yes |
| Online with friends by room code | game-service | yes |

The same engine package runs in both places, so a rule can never differ between offline and online play.

```mermaid
flowchart LR
  subgraph Client
    W[Web, CrazyGames or Android build<br/>React, Three.js, engine]
  end
  W -->|HTTPS and WebSocket| C[Caddy]
  C --> G[gateway<br/>Go]
  G --> I[identity-service]
  G --> M[matchmaking-service]
  G -->|WebSocket| P[game-service<br/>engine]
  G --> S[stats-service]
  M -->|create game| P
  I --> DB[(Postgres)]
  S --> DB
  M --> R[(Redis)]
  P -->|snapshots, finished games| R
  R -->|event stream| S
  R -->|event stream| M
```

## Who owns what

| Service | Owns | Why it is separate |
|---|---|---|
| gateway | token check, rate limits, CORS, WebSocket proxy | one door; the others never face the internet |
| identity | guests, CrazyGames users, names | the only one that sees credentials |
| matchmaking | the 3 minute queue, rooms, who is in which game | short lived state, scales with people waiting |
| game | live games | the only one holding long connections, scales with people playing |
| stats | leaderboard, history, cloud saves | can be slow or down without hurting a live game |

## Life of an online game

```mermaid
sequenceDiagram
  participant A as Players
  participant M as matchmaking
  participant G as game
  participant S as stats
  A->>M: join queue, then poll every 1.5s
  Note over M: starts at 6 players, or 4 or more all ready,<br/>or 4 or more when 3 minutes are over
  M->>G: create game
  M-->>A: signed ticket for one seat
  A->>G: WebSocket with the ticket
  loop auction and matches
    A->>G: command
    G-->>A: own view of the state, and events
  end
  G->>S: game.finished, through a Redis stream
```

## Main decisions

- **The server decides everything online.** Clients send intentions. The server sets the seat from the signed ticket and strips each player's view, so hidden lineups and the coming auction order never leave the server.
- **Whole views, not patches.** A blitz view is small, and sending all of it makes reconnecting the same as connecting.
- **Snapshots in Redis.** If the game service restarts, live games carry on.
- **Dropping out never stops a game.** After 15 seconds the computer plays for the missing player, who can come back at any time.
- **Queue polling instead of a second socket.** The poll doubles as the heartbeat, and only the game service has to deal with long connections.
- **Events for results.** Matchmaking and stats each read the stream at their own pace. A result is stored once, by game id.

## Growing

Gateway, identity, matchmaking and stats keep no state in memory and can run as several copies. A live game lives in one game-service process. To run more than one, route `/game/ws` by game id (the ticket already carries it) and give each game an owner in Redis. This is not built, since one process is enough to launch.
