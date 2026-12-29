# VibeGameDev-Ultra

**2D action roguelike** · Pixel art · Godot 4.8 · Three-person team · Early development

## Shentian · 沉天

**Two Lanterns** and the opening of **Please Leave My Name** now connect across 13 locations in the private Godot build. Follow a procession through a flooded valley. Decisions you make before leaving town change which routes are available at the old well.

- Walk with WASD and strike independently with the arrow keys. Use Shift to trace a talisman and Space to turn a dodge into a corner in the stroke.
- Try two swords and twelve upgrades. Learn a technique from a spirit, invite it to travel with you, or go on alone.
- Tab opens a bilingual folio. Pin one technique beneath the lantern or reassign a companion when the area is safe. Projectile visibility has three settings.

The macOS integration run passed 2,824 automated checks in 27 groups. Eight preparation combinations were played through to the junction. Across a 244-frame test, all three projectile styles produced identical trajectories and health changes. The current build stops at the route choice. The three paths and their shared ending are in development. Player testing is still ahead.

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
