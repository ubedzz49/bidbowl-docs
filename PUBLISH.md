# Publishing

## CrazyGames

CrazyGames first gives a **Basic Launch**: a small test audience, no SDK needed, no revenue. A game that keeps players gets a **Full Launch**, with ads and the SDK.

Recommended order:

1. **Offline first.** Run `npm run build:crazygames` in `web` and upload the contents of `dist-crazygames/`. With no server address set, the build has solo and same device play, which is a complete game and cannot be broken by a server.
2. Host the backend, then build with `VITE_API_BASE=https://your-domain/api` and upload again with online and friends modes.

| Form field | Value |
|---|---|
| Title | Bid & Bowl |
| Category | Sports, tags: cricket, strategy, multiplayer, 3D |
| Description | Build a cricket team in a fast live auction, then outthink the other captain ball by ball. Watch your purse, find the bargains, set your batting order and win the cup. Play the computer, pass one phone around, or invite friends. |
| Controls | Mouse or touch. Tap to bid, to pick your shot or ball, and to time the hit |
| Orientation | both, desktop and mobile |
| Covers | `store/cover-1920x1080.png`, `store/cover-800x1200.png`, `store/cover-800x800.png` |
| Videos | `store/preview-landscape.mp4`, `store/preview-portrait.mp4` |

Things only the owner can do: create the developer account, accept the terms, and submit.

What their reviewers look at first: does it start quickly, is it clear in the first minute, does it fit all their frame sizes, is the sound muted when the site asks. The numbers they publish for Basic Launch are roughly 10 minutes average play time and 10 to 15 percent of players back the next day.

Set `CRAZYGAMES_GAME_ID` on the identity service as soon as the game has an id. Until then portal logins are refused and everyone on the portal plays as a guest.

## Website

`web` builds to static files, so any static host works for the offline version. Online modes need one small server with Docker (2 GB memory is enough to start):

1. Point a domain at the server.
2. Clone the repos, run `local-dev/scripts/make-env.sh`.
3. In `local-dev/Caddyfile` replace the `:80` address with your domain; Caddy then gets the HTTPS certificate itself. Publish ports 80 and 443 for the `caddy` service in `docker-compose.yml`.
4. Set `ALLOWED_ORIGINS` to your site and the CrazyGames origins, and run `scripts/up.sh`.
5. Back up the Postgres volume.

## Android

GitHub Actions in the `web` repo builds a debug APK on every push: open the latest **android** run and download the artifact. To install it, copy it to a phone and allow installs from unknown sources.

For the Play Store you also need a developer account, a signing key (keep it safe, it can never be replaced by you alone), a signed release bundle, a privacy policy address and the data safety form.

## Before going public: names

Player names are deliberately misspelled versions of well known cricketers, with a notice that they are not related to anyone. The notice is not legal protection: a store, a player's agent or a board could still object, since the likeness is recognisable. If that happens, or to be safe before a Full Launch, replace the names in `engine/src/data/players.ts`. Nothing else depends on them.
