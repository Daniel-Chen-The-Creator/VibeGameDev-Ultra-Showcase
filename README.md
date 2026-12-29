# VibeGameDev-Ultra

**2D action roguelike** · Pixel art · Godot 4.8 · Three-person team · Early development

## Shentian · 沉天

**Two Lanterns** and **Please Leave My Name** are playable in the second local Mac build. The two chapters span 22 locations. Your preparations decide which of three routes you can take, and each carries a different cost.

- Move with WASD, strike with the arrow keys and trace a talisman with Shift. Keep walking across doorways. Switch between a following camera and a fixed wide view.
- Try two swords, three spirit companions and twelve illustrated techniques. You can also finish the story without upgrades or companions.
- After clearing a room and choosing whether to take its reward, look for one of three optional lantern vigils. Hold out for two more waves to earn ink and a paper ward.
- Revisit a decision at the well or begin a fresh run with the techniques you learned. The interface supports Simplified Chinese and English.

The latest build sharpens the ground, hems and sword silhouettes for Retina displays. At the nest, a diving threat casts a shadow. The prompt now tells you how to get clear, then recedes once you move to safety. A candle marks each bow at the banquet.

**Local Mac build 0.5.2** passed 25,801 checks in 68 groups. The exported game data passed another 4,796 checks. Nine scripted journeys covered 31 story events. All 72 recorded event outcomes matched between the project and the exported game.

Across five real-time runs at 2560 × 1440 on an Apple M2, the 95th percentile frame interval was 17.19 ms. Seven of 34,443 intervals exceeded 25 ms. A separate 104-seed test checked paths through 2,288 generated locations and 2,600 reward offers.

The game source and production art remain private. These measurements use scripted input. First-time player feedback is still pending.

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
