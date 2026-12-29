# VibeGameDev-Ultra

**2D action roguelike** · Pixel art · Godot 4.8 · Three-person team · Early development

## Shentian · 沉天

**Two Lanterns** and **Please Leave My Name** are playable in the Mac demo. The two chapters span 22 locations. Your preparations decide which of three routes you can take, and each carries a different cost.

- Move with WASD, strike with the arrow keys and trace a talisman with Shift. Keep walking across doorways. Switch between a following camera and a fixed wide view.
- Try two swords, three spirit companions and twelve illustrated techniques. You can also finish the story without upgrades or companions.
- After clearing a room and choosing whether to take its reward, look for one of three optional lantern vigils. Hold out for two more waves to earn ink and a paper ward.
- Revisit a decision at the well or begin a fresh run with the techniques you learned. The interface supports Simplified Chinese and English.

**Local Mac build 0.5.9** fixes an occasional delay between the sword sweep and the sound of a hit. An immediate first hit plays the two sounds together. A later hit adds just the impact. A guard break takes priority over a ruler block, and a ruler block replaces the ordinary impact. Each keeps a single sword sweep.

In the exported game, both sound layers started on the same mixer sample in all 32 immediate hits tested, including 24 trials timed near audio buffer boundaries. Four misses produced only the sweep. In 160 simulated inputs on an Apple M2, the median time to the next draw callback was 16.4 ms. These measurements exclude device latency. The source passed 1,034 focused checks and the export passed 1,258.

**Build 0.5.8** adds a lantern with a continuous flame for health. A white edge marks the current value. A pale trace recedes after damage. At one health point a sliver of orange stays visible. The wick stops when the game pauses, and the short-trail setting keeps it still.

Companions follow the direction of travel in all eight directions, even when you strike the other way. They swing round on a turn, keep their last side at rest and float at different rhythms. In a replay of 8,789 simulation steps the three body silhouettes stayed separate. With all three present, the last companion crossed behind the player in 31–35 steps after a reversal. The compact gauge moves up in the fixed view to leave space at the north wall.

The source passed 933 focused checks and the exported game passed 1,087. In a separate timing trial, all eight hits appeared on the same simulation step as the swing. Seven pairs of swing and impact sounds started on the same mixer sample. One impact started 10.67 ms later.

**Build 0.5.7** focuses on reading attacks, moving independently of the sword and hearing each strike at the right time.

- A braced shoulder, a drawn bow or a folding wing now warns you of an attack. The default and short-trail modes remove the colored attack guides. High contrast keeps them available. All three use the same projectile and damage rules.
- Tap Space to dodge along your movement direction. Keep an arrow held to resume striking after a dodge, or release it to stop. Press Tab for a paused map of the places you have visited. Press Enter to stop a spoken line and its queued reply.
- Spirit companions make room for an enemy’s hands and weapon as an attack develops. Across 16 matched blade and spear frames with three spirits, the share of affected arm and weapon pixels fell from 22.83% to 2.10%. The closest spear view still showed 8.28% overlap.

The focused source suite passed 1,007 checks. The exported game passed 1,338, including three rendered groups. On an Apple M2 at 2560 × 1440, 160 simulated inputs took a median 11.45 ms and a 95th percentile 16.78 ms to reach the next drawing callback. The slowest took 28.07 ms. This excludes hardware latency. Eight landed sword attacks started the swing and contact sounds at the same mixer sample. Four misses played no contact sound.

Build 0.5.6 completed nine scripted journeys across 31 story events. A separate 104-seed test checked 2,288 locations and 2,600 reward offers. Builds 0.5.7 through 0.5.9 focused on controls, attack animations, companion movement, the health display and audio timing. The source and production artwork remain private.

## Earlier experiment · Bank shot

What if the fastest way to hit an enemy behind cover is to aim at the wall?

![A gold blade bounces off the upper wall, clears a stone pillar and reaches the red target.](art/bank-shot.svg)

*Bank shot · Animated concept diagram, drawn to illustrate the combat idea before playtesting.*

## One room, two choices

A pillar blocks the straight throw. You can move around it to fight up close, or hold your ground and bounce a blade off the far wall. Take one step to the left and the angle changes.

The moment I want to get right is the split second before the throw. Can you spot the opening while you’re moving? If you miss, can you tell why?

## My design work

I’m [Daniel Chen](https://github.com/Daniel-Chen-The-Creator). I’m exploring how melee attacks and ricochets can complement each other. Here’s how I’d test that idea in a first playable room.

| Change one thing | What to watch for |
| --- | --- |
| Move the pillar closer to the player. | Do players look for a new angle or switch to melee? |
| Show only the first bounce point while aiming. | Can players predict where the blade will go? |
| Move the enemy out from behind cover. | Does closing the distance feel worth the risk? |

This repository is a public project showcase. The team keeps the game source and production assets private.
