# VibeGameDev-Ultra

**2D action roguelike** · Pixel art · Godot 4.8 · Three-person team · Early development

## Shentian · 沉天

**M1 · Flooded terraces.** A herd is running uphill. You can intercept the first charge with a wooden sword, then use a fire talisman to turn the herd away from an injured porter. Stop the bleeding and decide how to get him out. A rope works even with no ink. Watching a water spirit and anchoring a stroke to a rock teaches a technique you can use again.

WASD moves Shen Yan. The arrow keys strike independently. The menu offers English and Simplified Chinese, hold or toggle casting, separate music and effects controls, and a dialogue skip option.

The first encounter passed 59 automated gameplay checks in both source-only and imported builds. A separate Godot window run passed 76 checks including image captures. These checks cover a rescue after all enemies are gone, both rescue methods, interruption, death and retry. The full two-chapter journey and player testing are still in progress.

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
