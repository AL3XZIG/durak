# Technical architecture

## Status and source of truth

The repository currently has a playable browser implementation in the root `index.html`. It is the first Web client/prototype, not yet the final multi-platform architecture.

The approved feature scope and delivery sequence are defined in [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md). This document describes the intended technical boundaries.

## Target system

```text
Web client                         Android client
   |                                    |
   +---------- HTTPS / WebSocket -------+
                      |
              API + Authentication
                      |
               Rooms / Matchmaking
                      |
             Authoritative Game Engine
                /              \
          Rules Core          Bot Engine
                |
          Match State Store
             /       \
        PostgreSQL   Redis (optional)
```

## Core boundaries

### Shared game core

The game core owns:
- Card, deck, player, team, and match-state models.
- Rules configuration and validation.
- Legal-action generation and state transitions.
- Podkidnoy, perevodnoy, team 2×2, and Cheaters rulesets.
- Match completion and result calculation.
- Bot decision interfaces and information boundaries.

The rules core should be deterministic and independent of UI frameworks. Randomness such as shuffling and bot tie-breaking must be injectable/seedable for tests.

### Web client

- Render public match state and only the local player's private hand.
- Handle pointer/touch drag-and-drop, multi-card selection, and keyboard alternatives.
- Render card animations as presentation of confirmed game events.
- Provide the pre-game rules configurator and cosmetic theme selection.
- Respect reduced-motion and accessibility preferences.

### Android client

- Kotlin + Jetpack Compose.
- Reuse the same game protocol, rules configuration schema, and theme identifiers.
- Provide touch-first card interaction and accessibility actions.
- Use lifecycle-safe reconnect behavior and locally bundled audio assets.

### Server

- Own the authoritative state of online matches.
- Validate identity, room membership, turn order, card ownership, and legal actions.
- Resolve challenges in Cheaters mode on the authoritative state.
- Keep hidden information private: each player receives only their own hand and public table state.
- Sequence actions and reject stale or duplicate commands.
- Handle reconnects, timeouts, abandoned games, and match recovery.

## Suggested repository evolution

```text
shared-game/
  model/
  rules/
  actions/
  bots/
  tests/

web/
  ui/
  interaction/
  animation/
  themes/
  audio/

server/
  rooms/
  engine/
  transport/
  security/

android/
  app/
  interaction/
  animation/
  audio/

docs/
  IMPLEMENTATION_PLAN.md
  ARCHITECTURE.md
  GAME_RULES.md
  ROADMAP.md
  DESIGN_SYSTEM.md
```

The exact build tooling and language for the shared core can be selected during M1. Avoid duplicating rule logic in Web and Android; if a fully shared runtime is impractical, define a conformance suite that both clients/server implementations must pass.

## Bots

Bots use the same legal-action interface as human players. A bot must not receive hidden opponent hands or any information unavailable to a human player. Difficulty strategies:
- Easy: randomized legal action selection.
- Normal: heuristic evaluation.
- Hard: bounded look-ahead or sampled hidden-information search.

Every strategy must obey a response-time budget and support seeded tests.

## Cosmetic themes

Card faces/backs and table surfaces are presentation assets registered by stable theme identifiers. Themes must not change card identity, rank, suit, trump state, hit targets, or game rules. Modern Classic is the default theme. All included themes are free.

## Suggested technology choices

| Layer | Initial choice | Notes |
|---|---|---|
| Web | HTML, CSS, JavaScript | Current client and fast iteration |
| Android | Kotlin + Jetpack Compose | Native Android UI |
| Backend | Kotlin + Ktor | Shared ecosystem with Android; WebSocket support |
| Realtime | WebSocket | Bidirectional match updates |
| Relational data | PostgreSQL | Accounts, profiles, match records |
| Ephemeral state | Redis, optional | Matchmaking queues, presence, short-lived room data |

These are target choices, not a claim that all dependencies or services are implemented.

## Security and integrity

- Use TLS in production.
- Store password hashes with a modern password-hashing algorithm; never store plaintext passwords.
- Validate every client action on the server.
- Apply per-user and per-IP rate limits to authentication, room creation, and actions.
- Never expose opponents' private cards in API or WebSocket payloads.
- Use server-generated shuffle entropy for online matches.
- Keep Cheaters-mode challenge resolution authoritative and auditable.
- Record sufficient server-side events to investigate disputes without exposing hidden information.

## Testing strategy

- Unit tests for card comparison, each ruleset, config validation, and bot decisions.
- Property tests for deck integrity, card ownership, and state invariants.
- Scenario tests for multi-card throws, transfers, team seats, accusations, penalties, and end-game edge cases.
- Integration tests for room lifecycle and WebSocket synchronization.
- Reconnect tests for duplicate, delayed, and out-of-order messages.
- UI tests across mobile portrait, mobile landscape, tablet, and desktop sizes.
- Cross-client conformance tests for Web, Android, and server rule outcomes.
