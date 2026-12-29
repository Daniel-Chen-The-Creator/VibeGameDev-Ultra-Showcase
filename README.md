# VibeGameDev-Ultra

**2D action roguelike** · Pixel art · Godot 4.8 · Three-person team · Early development

## Shentian · 沉天

**Two Lanterns** and **Please Leave My Name** now play from the title screen through the end of the second chapter. The private Godot build contains 22 locations. Your preparations affect which of three paths you can take. Each path has a different cost and an optional investigation.

- Walk with WASD, strike with the arrow keys and trace a talisman with Shift. You can use a press-and-release gesture or toggle the brush.
- Choose between two swords, twelve upgrades and three spirit companions. The story also works with no upgrades or companions.
- Reconsider a decision at the well, or start another run with the techniques you learned. The folio supports English and Simplified Chinese.

Nine automated playthroughs covered all 31 story events. The macOS integration run passed 9,673 checks in 48 groups. A follow-up audio cleanup patch preserved the results of all nine journeys. These are scripted tests. First-time player feedback and real-time frame pacing are still being evaluated.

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
