# VibeGameDev-Ultra

**2D action roguelike** · Pixel art · Godot 4.8 · Three-person team · Early development

## Shentian · 沉天

**Two Lanterns** and **Please Leave My Name** are playable in the Mac demo. The two chapters span 22 locations. Your preparations decide which of three routes you can take, and each carries a different cost.

- Move with WASD, strike with the arrow keys and trace a talisman with Shift. Keep walking across doorways. Switch between a following camera and a fixed wide view.
- Try two swords, three spirit companions and twelve illustrated techniques. You can also finish the story without upgrades or companions.
- After clearing a room and choosing whether to take its reward, look for one of three optional lantern vigils. Hold out for two more waves to earn ink and a paper ward.
- Revisit a decision at the well or begin a fresh run with the techniques you learned. The interface supports Simplified Chinese and English.

The camera now keeps the observer, the person bowing and the guest in view at all 47 tables. Press E in the central aisle to watch. If you get too close, your silhouette fades and the water spirit settles beside your coat. Walk or dodge to leave the close view. A single candle follows the procession.

In nine locations, music now starts from its cue point just after the first new frame is drawn. Hold a movement key as you cross a doorway, then tap an arrow key to strike in the next room. If you were holding Shift before you entered, releasing it on the other side costs no ink.

**Local Mac build 0.5.4** passed 26,173 checks in 71 groups. The exported game data passed 5,168 checks. Nine scripted journeys covered 31 story events. All 72 required outcomes and four additional event records matched between the project and the exported game.

Five real-time runs on an Apple M2 at 2560 × 1440 gave a 95th percentile frame interval of 17.18 ms. Of 34,448 intervals, 3 exceeded 25 ms. The 95th percentile for the 83 room transitions was 17.39 ms. Camera positions stayed on the logical pixel grid within recording precision across 14,440 pairs of panning frames at constant zoom.

A separate 104-seed test checked paths through 2,288 generated locations and 2,600 reward offers. In this build a left-side approach at the nest can briefly put the bird behind the health bar. The ground warning stays visible. The game source and production art remain private. These measurements use scripted input. First-time player feedback is still pending.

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
