# Loaf: Design Document (living)

## Pillars
1. **Cozy, no pressure.** No fail states, timers, energy bars or punishment.
2. **Harvesting must feel addicting.** The scythe is the heart of the game.
3. **Simple to pick up, with room to master.** The basic action is easy. Rhythm adds depth for players who want it.

## Setting
Medieval, first-person, low-poly. Mild fantasy elements explain gameplay conveniences, such as magical regrowth.

## Core loop
Harvest wheat with a scythe → process it → bake bread. (The processing steps are still being designed.)

## Decisions so far

### Swing control: rhythm swing
- **Click** swings the scythe. Swings alternate automatically between left→right and right→left, so the player never has to aim.
- **Hold** keeps swinging at a relaxed base rhythm (accessible, no skill needed).
- **Flow chain:** a click inside a generous timing window near the end of the previous swing chains into the next. Each chained swing:
  - widens the arc slightly (caps at a maximum),
  - raises the pitch of a soft chime by a step on a pentatonic scale (it never sounds wrong),
  - increases the chaff particles.
- A missed window only resets the flow quietly. Nothing is punished.
- Feedback for each swing: wind-up, a quick sweep, a small hit pause on contact, a slight camera nudge, many stalks falling at once, a varied *shhk* sound, and a burst of chaff.

### Collection: straight to inventory
Cut wheat goes into the inventory automatically, with no gathering step. The collection itself still has feedback: golden motes fly toward the player and a counter ticks up with a soft sound.

### Field size
Start with small plots. Grow toward huge rolling fields later. Wheat must be GPU-instanced (MultiMesh + shader) from day one so it can scale.

### Regrowth: proposed, not yet confirmed
The field regrows while the player is processing and baking, so the next harvest is ready when they return. Fantasy explanation: a field shrine or spirit blesses the soil. Regrowth is visible: green shoots rise and ripen to gold.

## Open questions
- Processing chain: which steps, and how hands-on each one is.
- Progression and unlocks.
- What bread is used for: selling, villagers, a bakery, collection?
