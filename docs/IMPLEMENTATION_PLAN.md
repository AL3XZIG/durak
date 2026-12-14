# Durak — unified implementation plan

**Status:** approved product scope; implementation plan  
**Visual direction:** Modern Classic  
**Business model:** permanently free; no ads, subscriptions, in-app purchases, paid cosmetics, or pay-to-win  
**Platforms:** Web first, Android client after the shared game core and interaction model stabilize

This document is the single execution plan for the approved feature set. The roadmap should track delivery against these milestones; detailed rule decisions belong in `GAME_RULES.md`, while visual constraints belong in `DESIGN_SYSTEM.md`.

## 1. Approved scope

The following features are in scope:

1. Full card animation system and reliable drag-and-drop.
2. Multi-card selection and multi-card throw-ins.
3. Transfer Durak (переводной) and a pre-game rules configurator.
4. Team mode 2×2.
5. Cheaters mode (Шулеры), with challenge/accusation mechanics.
6. Multiple bot difficulty levels.
7. Additional card decks and table themes.

Existing product decisions remain binding:
- Modern Classic remains the default and reference visual style: ivory cards, deep emerald felt, restrained typography, traditional suits and J/Q/K.
- The product remains free with no monetization of any kind.
- Web and Android remain target platforms.
- Rules are selected before a match and frozen for that match.
- No cosmetic may provide a gameplay advantage. Cosmetic content must be free.

## 2. Delivery principles

- Build and test a deterministic rules engine before adding complex UI behavior.
- Keep rules, bot decisions, animation presentation, and network transport as separate modules.
- The server is authoritative for online games. A client may preview a move but cannot make it legal.
- Keep hidden cards private; clients receive only their own hand and public match state.
- Every rules option must have a defined default, validation constraints, UI description, and tests.
- Prefer feature flags or explicit mode/ruleset identifiers over scattered conditional logic.
- Preserve the current Web prototype as a playable reference while extracting reusable modules.
- Add Android only after the game-core contracts and interaction states are stable.

## 3. Target module boundaries

```text
shared-game/
  model/          cards, players, teams, match state
  rules/          podkidnoy, perevodnoy, team, cheaters
  actions/        legal actions and state transitions
  bots/           difficulty strategies
  tests/          unit, property, scenario tests

web/
  ui/             menus, table, hand, settings
  interaction/    pointer drag, multi-select, keyboard/touch
  animation/      card motion and state transitions
  themes/         card backs, table themes
  audio/          existing card Foley events

server/
  rooms/          room lifecycle and player seats
  engine/         authoritative match orchestration
  transport/      WebSocket messages
  security/       validation, rate limits, anti-cheat

android/
  app/            Kotlin + Jetpack Compose client
  interaction/    touch and accessibility actions
  animation/      Compose card transitions
  audio/          SoundPool adapter
```

The exact language/build layout may be chosen during the extraction milestone. The key requirement is that rule outcomes are not implemented independently in Web and Android.

## 4. Milestones

### M0 — Stabilize the current playable Web build

- [ ] Verify the current browser game in desktop and mobile browsers.
- [ ] Add regression tests for dealing, trump, attack, defense, taking, clearing, drawing, and game end.
- [ ] Fix any rules or interaction defects found by those tests.
- [ ] Record the current supported rules and known limitations in README.
- [ ] Add a reproducible local development/test command.

**Exit criteria:** a repeatable local game can be played from deal to result; core scenarios pass automated tests.

### M1 — Shared rules core and rules configurator

- [ ] Extract card/deck/player/match models from UI code.
- [ ] Implement a pure legal-action generator and state transition function.
- [ ] Add a versioned `RulesConfig` model with validation and named presets.
- [ ] Implement podkidnoy and perevodnoy as separate rulesets over shared primitives.
- [ ] Support configurable deck size, hand size, attack cap, first-attack rule, throw-in policy, and transfer constraints where valid.
- [ ] Add a pre-game configurator with a concise rules summary.
- [ ] Freeze the selected configuration when a match starts.
- [ ] Add unit, property, and scenario tests for each supported option.

**Exit criteria:** the same rules test suite passes independently of the Web UI; invalid configurations and illegal moves are rejected without mutating state.

### M2 — Card interaction and animation system

- [ ] Implement a responsive hand/fan layout for mouse, touch, and keyboard.
- [ ] Add pointer-based drag-and-drop with clear legal drop targets.
- [ ] Add tap/click selection as an equivalent alternative to dragging.
- [ ] Support selecting multiple cards, deselecting individual cards, and submitting a selected group.
- [ ] Validate multi-card attacks and throw-ins against rank matching, table state, defender hand size, and configured attack cap.
- [ ] Animate deal, draw, select, drag, play, beat, take, transfer, and table-clear events.
- [ ] Add reduced-motion behavior and avoid motion that hides card identity or blocks input.
- [ ] Keep animation state presentation-only; the rules engine remains authoritative.
- [ ] Add interaction tests for touch, pointer cancellation, overlapping cards, and keyboard access.

**Exit criteria:** all card actions are usable without precision dragging; animation can be reduced or disabled without changing game outcomes.

### M3 — Team mode 2×2

- [ ] Record the exact team rules in a short rules decision record before coding.
- [ ] Add four seats, team assignment, turn order, and team-aware match state.
- [ ] Implement the agreed attack/defense and teammate-assistance policies.
- [ ] Implement team victory/defeat and end-of-game handling.
- [ ] Update table layout, player indicators, hand privacy, and turn prompts.
- [ ] Add scenario tests for every seat order and end-game edge case.

**Initial proposed profile to validate:** partners sit opposite each other; attacks target the opposing team; teammate assistance is an explicit setting; the team loses when the agreed losing condition is met. Do not silently assume one universal 2×2 rules convention.

**Exit criteria:** four-player local simulations pass deterministic scenarios and the UI clearly identifies partners and current opponents.

### M4 — Cheaters mode (Шулеры)

- [ ] Finalize the mode's exact rules and user-facing explanation before implementation.
- [ ] Represent a suspected cheat as a distinct game action, not as a client-side accusation shortcut.
- [ ] Add server/core validation of the challenged action and its consequences.
- [ ] Implement the agreed outcomes for a correct and incorrect accusation.
- [ ] Add a clear challenge window, timeout behavior, and event history.
- [ ] Ensure all players see the same public resolution while hidden hands remain private.
- [ ] Add scenario tests for legal bluff, illegal move, correct accusation, false accusation, and timeout.

**Proposed baseline for the first rules decision:** a player may attempt a concealed illegal play; another player may challenge it during a defined window. A correct challenge rolls back the illegal card(s) and applies the configured penalty; a false challenge applies its own configured penalty. The precise penalties, rollback scope, and whether a player can cheat again must be explicit configuration or fixed documented rules—not improvised in UI code.

**Exit criteria:** challenge resolution is deterministic, auditable, and identical for all clients.

### M5 — Bot difficulty levels

- [ ] Define a common bot interface that receives only information a human player is allowed to know.
- [ ] Add Easy: legal moves with lightweight randomized choices.
- [ ] Add Normal: heuristic choices based on card value, trump conservation, hand shape, and table risk.
- [ ] Add Hard: deeper look-ahead or sampled hidden-information search, bounded by a strict time budget.
- [ ] Make difficulty selectable before a match.
- [ ] Keep bot randomness seedable for reproducible tests.
- [ ] Add benchmark scenarios and verify that Hard does not access opponents' hidden cards.

**Exit criteria:** each difficulty is observably distinct, always produces legal actions, and stays within the configured response-time budget.

### M6 — Free cosmetic content

- [ ] Add a theme registry for card faces/backs and table surfaces.
- [ ] Create a small set of coherent free decks and table themes that preserve Modern Classic readability.
- [ ] Keep rank, suit, trump, selection, and accessibility indicators consistent across themes.
- [ ] Add a pre-game or settings preview and persistent local selection.
- [ ] Ensure themes are presentation-only and cannot alter card identity or gameplay.
- [ ] Document asset sources and licenses; bundle production assets locally.
- [ ] Add visual regression checks at phone, tablet, and desktop sizes.

**Exit criteria:** users can switch among the included free themes; all remain legible and fair. Modern Classic remains the default.

### M7 — Online and Android integration

- [ ] Integrate the same rules core with an authoritative server and WebSocket protocol.
- [ ] Add room synchronization for 2×2, transfer, and Cheaters mode.
- [ ] Add reconnect, timeout, and match-recovery handling.
- [ ] Add Android client screens and touch interactions against the same protocol.
- [ ] Reuse the same rules configuration schema and theme identifiers.
- [ ] Run cross-client conformance tests: Web vs Android vs server.
- [ ] Validate privacy, anti-cheat, and hidden-information boundaries.

**Exit criteria:** supported modes behave consistently across Web and Android; server validation is authoritative; disconnect/reconnect does not corrupt a match.

## 5. Rules decisions required before implementation

Track these as explicit decisions in `GAME_RULES.md`:

| Decision | Required definition |
|---|---|
| Transfer | Single/multi-card transfer, next defender constraints, transfer chaining, pass/decline behavior |
| Configurator | Valid combinations, defaults, presets, and which options are mode-specific |
| 2×2 | Seat order, attack target, teammate assistance, throw-ins, team loss condition |
| Cheaters | What counts as a cheat, challenge window, rollback scope, penalties, repeat attempts |
| Multi-card actions | Rank requirements, card cap, defender hand-size cap, partial selection behavior |
| Bots | Information boundary, time budget, deterministic seed behavior |

## 6. Quality gates

Every milestone must include:
- Unit tests for rules and state transitions.
- Scenario tests for normal and edge-case match flows.
- UI tests for the relevant interactions and responsive layouts.
- Accessibility checks, including keyboard/touch alternatives and reduced motion.
- Documentation of defaults, unsupported combinations, and known limitations.

For online play, additionally require server-authoritative validation, hidden-hand privacy tests, reconnect tests, and WebSocket integration tests.

## 7. Non-goals and permanent constraints

- No ads, subscriptions, donations that unlock features, paid cosmetics, loot boxes, or in-app purchases.
- No pay-to-win or gameplay-affecting cosmetic bonuses.
- No requirement to register for local play.
- No replacing the Modern Classic art direction with a cartoon/arcade style.
- No claim that a mode is implemented until its rules, UI, tests, and end-to-end flow are complete.

## 8. Definition of done

A feature is complete only when:
1. Its rules and edge cases are documented.
2. The core implementation is covered by automated tests.
3. The UI supports mouse/touch and accessibility alternatives where applicable.
4. It works in a real match, not only in a showcase/demo.
5. It does not violate the free/no-monetization or Modern Classic product constraints.
6. README and roadmap accurately reflect its implementation status.
