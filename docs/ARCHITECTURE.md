# Technical architecture

## Current state

The repository currently contains a single-file, static HTML/CSS/JavaScript prototype in index.html. It is a visual exploration, not a complete game implementation.

## Target system

```text
Web client / Android client
          |
       HTTPS
          |
   API + Authentication
          |
   Matchmaking / Rooms
          |
    WebSocket Gateway
          |
 Authoritative Game Engine
       /       \
 PostgreSQL   Redis
```

## Client responsibilities

- Render the current public game state and the local player's private hand.
- Send player intents (play card, defend, transfer, take, pass).
- Display server-confirmed actions and turn timers.
- Recover from temporary network loss and request a fresh state snapshot.
- Never decide whether a move is legal or declare a match result locally.

## Server responsibilities

- Own the authoritative state of every match.
- Validate identity, room membership, turn order, card ownership, and legal moves.
- Keep hidden information private: each player receives only their own hand and public table state.
- Sequence actions and reject stale or duplicate commands.
- Persist accounts, match results, ratings, and relevant audit events.
- Support reconnect tokens and safe room recovery.

## Suggested technology choices

| Layer | Initial choice | Notes |
|---|---|---|
| Web prototype | HTML, CSS, JavaScript | Fast iteration on layout and interaction |
| Android | Kotlin + Jetpack Compose | Native Android UI |
| Backend | Kotlin + Ktor | Shared language with Android; WebSocket support |
| Realtime | WebSocket | Bidirectional match updates |
| Relational data | PostgreSQL | Accounts, profiles, match records |
| Ephemeral state | Redis, optional | Matchmaking queues, presence, short-lived room data |

These are proposed choices, not implemented dependencies.

## Suggested repository evolution

```text
web/
  index.html
  css/
  js/
  assets/
server/
  src/
  tests/
android/
  app/
docs/
  ARCHITECTURE.md
  GAME_RULES.md
  ROADMAP.md
```

Move the current prototype into web/ only when the project is ready for the first structural refactor; keep the root entry point convenient for GitHub Pages if browser demos are desired.

## Security and integrity

- Use TLS in production.
- Store password hashes with a modern password-hashing algorithm; never store plaintext passwords.
- Validate all client input on the server.
- Apply per-user and per-IP rate limits to authentication, room creation, and actions.
- Do not expose opponents' private cards in API or WebSocket payloads.
- Use server-generated shuffle entropy and keep shuffle/deal logic out of clients.
- Record enough server-side events to investigate disputes and suspected cheating.

## Testing strategy

- Unit tests for card comparison and each ruleset.
- Property tests for deck integrity, card ownership, and state invariants.
- Integration tests for room lifecycle and WebSocket synchronization.
- Reconnect tests for duplicate, delayed, and out-of-order messages.
- UI tests across mobile portrait, mobile landscape, tablet, and desktop sizes.
