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

### Collection: bundles that get vacuumed up
- Cut stalks fall and gather into small **bundles (sheaves)** that drop onto the ground with a soft thump and a little bounce.
- After a short settle (about 0.3–0.6 s), bundles in range **pull toward the player** along an arc, popping in one after another with rising pitch, and a counter ticks up.
- No manual pickup. Walking through a cleared row collects everything in a satisfying cascade.
- The pickup radius can grow as an upgrade later.

### Field size
Start with small plots. Grow toward huge rolling fields later. Wheat must be GPU-instanced (MultiMesh + shader) from day one so it can scale.

### Regrowth: in-game days, per field
- Each field has its own regrowth time in in-game days. The user's target is **7 days** for fields once the game has plenty to do.
- Players can **sleep to skip days**. Sleeping is always optional and never required.
- Regrowth is visible in stages (shoots → green → gold), so walking past a field shows its progress.
- **Proposed:** the starter plot regrows faster (about 1 day), because early on there is little else to do. Longer regrowth comes with bigger fields and more activities. Not yet confirmed.
- Fantasy flavor: a field shrine or spirit blesses the soil.

### Mini-game rules
Every mini-game (bread making and anything added later) follows these rules:
1. **Readable from the object.** A real medieval action with an obvious motion, never an abstract puzzle.
2. **Easy floor, optional mastery.** Anyone can finish it. Doing it well gives a small bonus such as quality, looks or a chime.
3. **No failure.** Results are "good" or "great", never ruined.
4. **Short and tactile.** A few seconds of hands-on fun with strong audio and visual feedback.
5. **Can be automated later.** Upgrades such as a watermill can take over a step once the player has mastered it.

### Proposed bread chain (not yet confirmed)
- **Threshing:** beat sheaves with a flail in rhythm, and grain spills out.
- **Milling:** turn a hand quern by circling the mouse, and flour pours out.
- **Kneading:** push and fold dough with the mouse, and it visibly deforms.
- **Shaping:** choose a loaf shape (round, braid, baguette, and more later).
- **Baking:** slide the loaf into the oven and pull it out as the crust turns golden. Bread can't burn; perfect timing gives a "golden" loaf.

## Open questions
- How long an in-game day lasts in real time.
- Which bread-chain steps to keep hands-on.
- Progression and unlocks.
- What bread is used for: selling, villagers, a bakery, collection?
