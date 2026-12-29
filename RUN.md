# Run and test it locally

You need Docker, Node 22 or newer, and all the repos cloned next to each other **without** the `bidbowl-` prefix:

```
mkdir bidbowl && cd bidbowl
for r in engine gateway identity-service matchmaking-service game-service stats-service web local-dev e2e docs; do
  git clone https://github.com/ubedzz49/bidbowl-$r $r
done
cd local-dev && ./scripts/up.sh
```

Open http://localhost:8095. To try online play alone, open the friends mode in one normal and one private window and share the room code.

To try the online queue without waiting 3 minutes, add `QUEUE_WINDOW_MS=20000` to `local-dev/.env` and run `up.sh` again.

Phone on the same Wi-Fi: the stack only listens on this machine. Run the web dev server instead (`cd web && npm run dev -- --host`) and use solo or same device mode.

## Tests

```
cd engine && npm install && npm test        # each service has the same command
cd e2e && npm install
npm run test:api                              # bots play through the real stack
FULL_GAME=1 npm run test:api                  # also one complete game, about 10 minutes
SHORT_WINDOW=1 npm run test:api               # also the "not enough players" case, needs the short window above
npm run test:ui                               # real browser
```

Stop with `./scripts/down.sh`. Add `-v` to delete the data too.
