# VibeGameDev-Ultra

**2D action roguelike** · Pixel art · Godot 4.8 · Three-person team · Early development

## Shentian · 沉天

**Two Lanterns** and **Please Leave My Name** are playable in the Mac demo. The two chapters span 22 locations. Your preparations decide which of three routes you can take, and each carries a different cost.

- Move with WASD, strike with the arrow keys and trace a talisman with Shift. Keep walking across doorways. Switch between a following camera and a fixed wide view.
- Try two swords, three spirit companions and twelve illustrated techniques. You can also finish the story without upgrades or companions.
- After clearing a room and choosing whether to take its reward, look for one of three optional lantern vigils. Hold out for two more waves to earn ink and a paper ward.
- Revisit a decision at the well or begin a fresh run with the techniques you learned. The interface supports Simplified Chinese and English.

The camera keeps the observer, the person bowing and the guest in view at all 47 tables. Press E in the central aisle to watch. If you get too close, your silhouette fades and the water spirit settles beside your coat. Walk or dodge to leave the close view. A single candle follows the procession.

At the nest, watch the golden eye and step out of the ring. The bird banks into view before a left-side dive. The lantern display folds into a single row as you approach it. You can still see your health, ink, dodge timer and paper ward while moving along the wall.

Two cool highlights at the top of the swordsman’s hair help trace his movement past the seated guests. They fade as he slows. The hem stays dark, leaving the orange shoulder as his main color cue.

On the test Mac, the idle title drew about 20 frames per second with the previous frame cap. With the new 30 fps cap, the first four-second sample averaged 21.1 fps and skipped 21 animation steps. A second run stopped before measuring. A repeat after a simulated focus event averaged 22.3 fps and skipped 18 steps. Navigation and play have a 60 fps cap. Switching away pauses play and lowers the cap to 15 fps.

**Local Mac build 0.5.6** completed 24,519 passing checks across 62 of 71 planned groups. We redirected the remaining testing to the next build’s combat controls and audio timing. The exported game data passed 5,503 checks. Nine scripted journeys covered 31 story events. All 72 required outcomes and four additional event records matched between the project and the exported game.

In five real-time runs on an Apple M2 at 2560 × 1440, the 95th percentile frame interval was 17.89 ms. Of 32,913 intervals, 94 exceeded 25 ms. Across 1,610 input groups, the 95th percentile time from an injected command to the next frame was 16.91 ms, excluding keyboard and display latency. Three runs had gaps of roughly eight seconds between draw callbacks. A window trace during one gap reported that it could not draw for 480 updates. In a separate visible-window replay of the same scene the longest interval was 68.4 ms.

A separate 104-seed test checked paths through 2,288 generated locations and 2,600 reward offers. These results come from scripted runs. The game source and production artwork remain private.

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
