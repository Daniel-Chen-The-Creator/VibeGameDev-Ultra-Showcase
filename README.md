# VibeGameDev-Ultra

**2D action roguelike** · Pixel art · Godot 4.8 · Three-person team · Early development

## Shentian · 沉天

**Act I · Two Lanterns** is playable from the temple gate to the county entrance in our private Godot build. Travel with a funeral procession, make a rescue in a flooded rice field, and decide when to stay behind. The first reward room offers three sword-and-talisman upgrades and a second weapon to try.

- Move with WASD and strike independently with the arrow keys. Hold or toggle Shift to draw a talisman.
- A missed lesson can be practiced later. Learning a technique and inviting a spirit to join you are separate choices.
- Simplified Chinese and English are available. The title artwork, music and effects have separate presentation layers.

Our macOS integration run passed 1,088 automated checks across source, imported and rendered builds. The tests covered optional encounters, recovery after a failed save, repeatable room layouts and the transition to Act II. This is a development milestone. Act II is in development, and player feedback is still to come.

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
