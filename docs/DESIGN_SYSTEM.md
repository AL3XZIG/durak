# Durak Design System

**Version:** 1.0  
**Status:** approved visual direction; prototype implementation in progress

## 1. Art direction

The selected direction is **Modern Classic**:
- Modern, restrained layout and typography.
- Traditional playing-card language and suit colors.
- Warm ivory card faces against a deep emerald felt table.
- No cartoon styling, gradients that reduce legibility, or unnecessary decoration.
- The visual system must remain readable on small mobile screens.

## 2. Card specification

### Deck
- Standard initial deck: 36 cards.
- Ranks: 6, 7, 8, 9, 10, J, Q, K, A.
- Suits: spades (♠), clubs (♣), hearts (♥), diamonds (♦).
- Suit colors: black for spades/clubs; muted crimson for hearts/diamonds.
- Face cards retain traditional J/Q/K identity and use a mirrored, two-way composition.

### Face
- Ivory surface: approximately #F8F7F0.
- Ink: approximately #222B25.
- Red suit: approximately #B83F43.
- Rounded corners and a restrained double-edge treatment.
- Rank and suit indices in opposing corners; bottom index rotated 180 degrees.
- Large central pip for number cards.
- Face cards use a bordered central medallion with rank and suit, mirrored vertically.
- Avoid relying on color alone: suit glyphs and rank remain visible.

### Back
- Deep emerald base, approximately #173F30.
- Symmetrical diagonal geometric pattern.
- Thin ivory outer border and inset keyline.
- Central Durak monogram.
- Back must not reveal rank, suit, or card identity.

### Interaction states
- Default: neutral ivory face and soft shadow.
- Hover / focus: small lift, visible focus outline.
- Selected: lifted card with a clear high-contrast outline.
- Played: short translation to the table; do not obstruct other cards.
- Face-down: card-back design only.
- Trump: indicate with a small independent badge or marker, never by recoloring the card face.

## 3. Layout and motion

- Desktop hand: slight overlap; selected card rises above the fan.
- Mobile hand: larger touch targets and controlled overlap; do not require pixel-perfect taps.
- Card movement should be short and physical, with restrained easing.
- Respect prefers-reduced-motion.
- Avoid excessive bounce, rotation, or parallax.
- SVG is the target production format for card faces and backs so assets scale cleanly across Web and Android. The current demo uses HTML/CSS primitives as an implementation bridge.

## 4. Sound direction

Selected direction: **realistic card Foley**. Use short, dry paper/card recordings rather than synthesized beeps or arcade tones.

| Event | Sound role | Prototype mapping |
|---|---|---|
| Select / reveal card | Single card flip | card-flip-11 |
| Play / deal card | Card placed on table | card-deal-slide-10 |
| Take cards / reset | Deck shuffle | card-shuffle-13 |
| Beat / clear table | Soft card stack / deal | card-deal-slide-10 |

### Sound behavior
- Sound effects enabled by default after browser interaction is permitted.
- Global effects volume defaults to 65%.
- Master mute toggle.
- No background music in the initial release.
- Never play overlapping copies of the same one-shot; restart or throttle repeated events.
- Missing audio or blocked autoplay must never block gameplay.
- Android implementation should use SoundPool with the same event names and locally bundled assets.

### Asset licensing and delivery
The prototype references CC0 1.0 sounds hosted by SFXMint:
- Shuffle: https://sfxmint.com/dl/paper-fabric-card-shuffle-13.mp3
- Flip: https://sfxmint.com/dl/paper-fabric-card-flip-11.mp3
- Deal: https://sfxmint.com/dl/card-deal-slide-10.mp3

Source pages:
- https://sfxmint.com/sounds/paper-fabric-card-shuffle-13
- https://sfxmint.com/sounds/paper-fabric-card-flip
- https://sfxmint.com/sounds/card-deal-slide-10

The source pages identify these effects as CC0 1.0 and permit commercial use and redistribution. Before production, download the selected files, verify the license and file integrity, store them in the repository (for example, `assets/audio/`), and avoid relying on a third-party hotlink at runtime. Keep a small asset manifest with source URL, license, author/provider, and intended event.

## 5. Accessibility and performance
- Keep rank and suit contrast high.
- Minimum practical touch target is 44 × 44 CSS px.
- Provide a visible keyboard focus state.
- Respect reduced-motion preferences.
- Audio is optional; all game state must remain understandable without sound.
- Preload only frequently used short effects; lazy-load less common sounds.
- Use compressed audio appropriate to Web and Android; avoid large uncompressed files in the browser build.

## 6. Current prototype scope

Implemented in root `index.html`:
- Modern Classic face styling and geometric green card back.
- Classic J/Q/K treatment in a mirrored central panel.
- Card showcase section.
- Sound enable toggle and volume control.
- Flip, shuffle, and deal sound events wired to demo interactions.

Not yet implemented:
- Complete 36-card SVG asset set.
- Authentic illustrated court-card artwork.
- Locally bundled audio files and Android audio adapter.
- Full card animation system and trump marker.
- Audio settings persistence and per-event mixing.

## 7. Acceptance criteria

- Card rank and suit remain legible at phone width.
- Red and black suits are distinguishable without relying on hue alone.
- Card backs are visually identical and reveal no information.
- Selecting, playing, taking, and resetting cards produce the intended sound when enabled.
- Muting prevents all sound playback.
- Audio failure does not interrupt the demo.
- Reduced-motion mode suppresses nonessential card movement.
