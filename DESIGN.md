# Bid & Bowl: visual direction

**Idea:** a village auction house set up on a floodlit cricket ground at dusk. Cream lot cards, brass hammer, turf stage, leather-ball red. Chunky, tactile, playful. It must read as a *game*, not a dashboard and not a neon-on-black template.

## Tokens (CSS variables in `web/src/styles/tokens.css`, mapped into Tailwind 4 `@theme`)
| token | value | use |
|---|---|---|
| `--night` | #10231D | deepest background, text on cream |
| `--turf` | #1C5A3E | main stage |
| `--turf-lit` | #2F8557 | raised turf, mowing stripes |
| `--dusk` | #F0875A | sky glow, secondary accent |
| `--cream` | #FBF1DC | cards, primary surface for content |
| `--cream-2` | #F0E0BF | card insets, dividers |
| `--brass` | #E8AE3C | primary action, money, winners |
| `--leather` | #C5352C | wicket, danger, hammer about to fall |
| `--sky` | #4C9BD6 | info, bowling side |
Text on cream is `--night`; text on turf/night is `--cream`. Contrast at least 4.5:1. Team colours come from the engine's TEAM_COLORS and appear as a solid band plus emblem, never as the only signal.

## Type
One family, bundled locally with `@fontsource-variable/archivo` (use the file with the width axis). Display: weight 850-900, width 115-125, sentence case, tight line height. Body: width 100, 500-600. All numbers that change use `font-variant-numeric: tabular-nums`. Minimum 12px, 14px for anything you must read to play.

## Shape and motion
- Cards: 18px radius, 3px `--night` outline, solid offset shadow (0 6px 0) instead of blurred glows. Buttons physically press down 4px.
- Role shapes: bat, gloves, ball, bat+ball icons, drawn as inline SVG. No emoji in the UI anywhere.
- Motion carries meaning: lot card is dealt in, bid number stamps, hammer slams on SOLD and the card flies to the buyer's paddle, coin flips at the toss, scoreboard digits roll. 150-450ms, spring or ease-out. Respect `prefers-reduced-motion`.
- Player portraits: procedural SVG cricketer (helmet/cap in tier colour, varied skin tone, facial hair, glasses, build from the player id). Never a likeness of anybody.
- Tier: legend = brass foil edge, elite = red, gold = mustard, silver = grey-green.

## Layout
Everything must be playable with no page scroll at 907x510, 821x462, 800x450 (phone landscape), 1366x768, 1920x1080, and phone portrait 390x844 and 360x640. Panels may scroll inside. Touch targets 44px. Safe-area insets respected. `user-select: none` on the game, `touch-action: manipulation`.
- **shell = web** (website): a real landing page (hero with the live 3D scene behind, Play button first, how it works, modes, footer with disclaimer, privacy, terms), then the game fills the window.
- **shell = app** (installed PWA / Android): opens straight to the game home, bottom tab bar in portrait or left rail in landscape (Play, Career, Ranks, Settings), haptics, hardware back button handled.
- **shell = portal** (CrazyGames): no landing page, no outbound links, no fullscreen button, straight to the home with one-tap "Play now".

## Screens
Home (mode cards: Play now, Same device, Online, Friends) · Setup (format, teams, difficulty; Same device also asks how many people) · Queue (seats filling, countdown) · Room (code big enough to read aloud, share, seats) · Auction · Squads review · Line-up · Toss · Match (3D scene full bleed with HUD over it) · Over/innings break · Scorecard · Bracket/table · Awards (podium, best and flop buys) · Career · Ranks · Settings · How to play.

- **Auction, landscape:** lot card centre with hammer ring timer and big bid; my paddle (BID +amount, PASS) bottom centre within thumb reach; rivals as paddles across the top that raise when they bid; my squad needs (keeper, bowlers, slots, purse) on the left; last sales on the right. Portrait: rivals strip, card, needs strip, paddle.
- **Match:** scoreboard top, batter and bowler plates bottom corners, choices bottom centre: four intents when batting, four deliveries when bowling, with quota pips and a small "beats / loses to" hint. Timing bar (offline, batting only) during the run-up: a marker sweeps, tap in the brass zone.

## Copy
Plain, short, friendly cricket English. Buttons say what they do: "Bid 1.55 Cr", "Pass", "Lock line-up". Errors say what to do next.

## Ownership (parallel work, do not edit outside your folders)
- **web-foundation agent:** package.json, configs, index.html, `src/main.tsx`, `src/app/**`, `src/styles/**`, `src/ui/**`, `src/platform/**`, `src/session/**`, `src/store/**`, `src/api/**`, `src/screens/{Landing,Home,Setup,Queue,Room,Career,Ranks,Settings,HowTo,Legal}*`, `android/`, `public/`.
- **web-game agent:** `src/game/**` (every in-game screen; root component `src/game/GameRoot.tsx`, `export default function GameRoot(props: { session: GameSession; onExit(reason?: string): void; onRematch?(): void })`), `src/tutorial/**`.
- **scene agent:** `src/scene/**`, `src/audio/**`.

### Shared UI primitives (`src/ui/index.ts`, foundation agent creates these FIRST)
`Button {variant: 'brass'|'turf'|'cream'|'leather'|'ghost', size: 'sm'|'md'|'lg', icon?, block?, loading?}` · `Card {tone: 'cream'|'turf'|'night', tier?}` · `Modal {open, title, onClose, footer?}` · `Sheet` (bottom sheet on portrait, side panel on landscape) · `Portrait {playerId, size, teamColor?}` · `RoleIcon {role, size}` · `Flag {country, size}` (bundled SVG) · `TeamBadge {team: {name,color,emblem}, size}` · `Emblem {id, color, size}` · `Money {lakhs}` · `RingTimer {endsAt, total, now: () => number, size}` · `Meter {value, max, tone}` · `Tabs` · `Toggle` · `Stepper` · `toast(msg, tone)` · `Icon {name}` · hooks `useSession(session)`, `useNow(fn, fps?)`, `useOrientation()`, `useReducedMotion()`.
