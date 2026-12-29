# Low level design

## Engine

`step(state, command, now)` returns the new state and a list of events. It has no clock, no network and no randomness of its own: the random seed is part of the state. That is why it can run in a browser, on a server and in a test at a thousand games a second.

```mermaid
stateDiagram-v2
  [*] --> auction
  auction --> squads: pool finished, short squads filled
  squads --> tournament
  tournament --> finished: final played
```

One match:

```mermaid
stateDiagram-v2
  [*] --> lineup
  lineup --> toss
  toss --> pickBowler
  pickBowler --> ball
  ball --> ballAnim: both captains chose
  ballAnim --> ball
  ballAnim --> pickBatter: wicket
  pickBatter --> ball
  ballAnim --> overBreak: over done
  overBreak --> pickBowler
  ballAnim --> inningsBreak
  inningsBreak --> pickBowler
  ballAnim --> result
  result --> [*]
```

Every waiting phase has a deadline when the clock is live. `nextWakeAt(state)` tells the caller when to send the next `TICK`; a tick past the deadline makes a sensible choice for whoever did not answer.

## Patterns, and where each one is used

| Pattern | Where | What it buys |
|---|---|---|
| Command | engine commands | one path for touch, network, computer and test input |
| State | engine phases | a command that does not fit the phase is refused in one place |
| Strategy | `GameSession`: local or online | screens do not know where the game runs |
| Strategy | computer bidding styles | teams that behave differently |
| Adapter | `PlatformAdapter`: web, CrazyGames, native | one code base, three builds |
| Observer | sessions and scene callbacks | sound, 3D and HUD react to the same events |
| Repository | identity, stats, matchmaking stores | tests use memory, production uses Postgres or Redis |
| Ports and layers | every service: domain, application, infra, http | rules can be tested with no network |

## Data

- Postgres schema `identity`: users, with the device secret stored as a hash.
- Postgres schema `stats`: results per user and game (unique on both, so a repeated event changes nothing), and one save per user with a version number.
- Redis: queue, rooms, active game per user, game snapshots (2 hours), stream `bidbowl:events`.

Each service has its own database role that can only reach its own schema.

## Security

- Tokens are HS256 and checked at the gateway, which removes any identity header a client sends.
- Seat tickets are HMAC signed with a different secret and last 3 hours.
- Service to service calls carry an internal token, and `/internal` is never routed from outside.
- Rate limits per address and per user, plus 20 messages a second and 4 KB per message on a socket.
- Team names go through one validator, in the client and again on the server: length, characters, rude words, real team names.

## When things go wrong

| Failure | What the player sees |
|---|---|
| Lost connection | "Reconnecting", then the same game. The computer covers after 15 seconds |
| Game service restarts | the same, resumed from the snapshot |
| Stats down | the game is not affected; results wait in the stream |
| No server at all | solo and same device modes still work |
| Two devices write the same save | the later stale write gets a 409 and the client merges |
