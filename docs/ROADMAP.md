# Development roadmap

## Phase 0 — Product foundation

- [x] Create repository.
- [x] Add first responsive HTML interface prototype.
- [x] Document project goals and initial architecture.
- [ ] Review the prototype on common mobile and desktop viewport sizes.
- [ ] Establish a visual design system: spacing, typography, colors, card dimensions, and motion.
- [ ] Split the single-file prototype into HTML, CSS, JavaScript, and asset directories.

## Phase 1 — Local playable game

- [ ] Implement a standard 36-card deck and deterministic shuffle abstraction.
- [ ] Deal six cards to each player.
- [ ] Implement trump selection and deck draw order.
- [ ] Implement legal attack and defense moves.
- [ ] Implement podkidnoy rules.
- [ ] Implement perevodnoy rules.
- [ ] Implement beating, taking, end-of-round, and winner/loser conditions.
- [ ] Add automated unit tests for the rules engine.
- [ ] Add simple local bots for testing.

## Phase 2 — Web application

- [ ] Add menu, game setup, settings, profile, and match history screens.
- [ ] Add responsive layouts and accessibility improvements.
- [ ] Add polished card movement, selection, and turn animations.
- [ ] Add localization structure.
- [ ] Add error states and reconnect-friendly UI states.

## Phase 3 — Online multiplayer

- [ ] Design server-authoritative game state and action protocol.
- [ ] Implement player identity and authentication.
- [ ] Implement private rooms and invite codes.
- [ ] Implement matchmaking and room lifecycle.
- [ ] Implement WebSocket synchronization.
- [ ] Handle disconnects, reconnects, timeouts, and abandoned games.
- [ ] Add anti-cheat validation and server-side move verification.
- [ ] Add integration and load tests.

## Phase 4 — Accounts and progression

- [ ] Player profiles and statistics.
- [ ] Friends and invitations.
- [ ] Match history.
- [ ] Rating and seasonal leaderboard.
- [ ] Cosmetic card backs and table themes.
- [ ] Reporting and moderation tools.

## Phase 5 — Android

- [ ] Build native Android client with Kotlin and Jetpack Compose.
- [ ] Reuse the documented game protocol and backend.
- [ ] Add lifecycle-safe reconnect behavior.
- [ ] Test on a range of Android screen sizes and performance tiers.
- [ ] Prepare signed release builds and store assets.

## Release criteria

A milestone is complete only when its core flows are tested, documented, and usable on a real device. Online features must be validated against a running server; mock opponents must never be presented as real players.
