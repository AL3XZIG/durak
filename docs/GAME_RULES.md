# Game rules — baseline specification

This document records the intended baseline rules. Variant details must be configurable and covered by tests before online release.

## Common setup

- Standard 36-card deck: ranks 6, 7, 8, 9, 10, Jack, Queen, King, Ace in four suits.
- 2–6 players.
- Six cards are dealt to each player.
- One card is revealed to determine the trump suit; it remains associated with the bottom of the draw pile according to the selected implementation.
- The player holding the lowest trump normally makes the first attack. The exact opening rule should be configurable if the product supports house rules.

## Card strength

Within a suit, ranks ascend from 6 to Ace. A trump beats any non-trump card. A non-trump card cannot beat a trump. Between trumps, the higher rank wins.

## Podkidnoy (throw-in) variant

- The attacker leads with one or more cards of the same rank, subject to the selected table limit.
- The defender covers each attacking card with a higher card of the same suit or with a trump.
- Additional cards may be thrown in only when their rank matches a rank already present on the table.
- The total number of attacking cards cannot exceed the defender's hand size at the start of the defense and the configured attack limit.
- If the defender covers all cards and the attack ends, the cards are discarded.
- If the defender cannot or chooses not to cover, the defender takes all cards on the table.
- Players draw back up to six cards in turn order while cards remain in the deck.

## Perevodnoy (transfer) variant

- The defender may transfer an attack by playing a card of the same rank as the current attack card, subject to the number-of-cards and next-player constraints.
- The next player becomes the defender and must cover the transferred attack.
- A transfer cannot be made if it would exceed the next defender's hand size or any configured attack limit.
- Exact behavior for multi-card transfers must be specified and tested as a separate ruleset.

## End of game

- Once the draw pile is empty, players continue with the cards remaining in their hands.
- A player who gets rid of all cards is out, provided the game-ending conditions are satisfied.
- The last player holding cards loses and is the durak.
- In a two-player game, the first player to empty their hand wins and the other player loses.

## Implementation requirements

- Rules must be implemented as pure, deterministic functions where practical.
- Every move must be validated against the current authoritative state.
- Invalid moves must not mutate game state.
- Randomness (shuffle/deal) must be isolated so tests can use seeded decks.
- House-rule options must be explicit configuration, not hidden conditionals.
- The UI must explain why an attempted move is unavailable when useful.

## Open decisions

- Exact opening-attack rule and tie handling.
- Whether six is the universal hand limit for all supported player counts.
- Attack-card cap and transfer constraints for 5–6 player games.
- Whether and how a player may pass on a throw-in opportunity.
- Last-card and simultaneous-out edge cases.
