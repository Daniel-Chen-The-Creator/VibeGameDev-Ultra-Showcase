# VibeGameDev-Ultra

**2D action roguelike** · Pixel art · Godot 4.8 · Three-person team · Early development

## Shentian · 沉天

**Two Lanterns** and **Please Leave My Name** are playable in the Mac demo. The two chapters span 22 locations. Your preparations decide which of three routes you can take, and each carries a different cost.

- Move with WASD, strike with the arrow keys and trace a talisman with Shift. Keep walking across doorways. Switch between a following camera and a fixed wide view.
- Try two swords, three spirit companions and twelve illustrated techniques. You can also finish the story without upgrades or companions.
- After clearing a room and choosing whether to take its reward, look for one of three optional lantern vigils. Hold out for two more waves to earn ink and a paper ward.
- Revisit a decision at the well or begin a fresh run with the techniques you learned. The interface supports Simplified Chinese and English.

The camera keeps the observer, the person bowing and the guest in view at all 47 tables. Press E in the central aisle to watch. If you get too close, your silhouette fades and the water spirit settles beside your coat. Walk or dodge to leave the close view. A single candle follows the procession.

At the nest, watch the golden eye and step out of the ring. The bird now banks into view before a left-side dive. The lantern display folds into a single row as you approach it. You can still see your health, ink, dodge timer and paper ward while moving along the wall.

Across 16 scripted left-side approaches, the golden eye appeared in all 144 sampled warning frames, up from zero. It remained visible in all nine samples from the right-side control. This checks the pixels at the expected eye position. How quickly a player notices them still needs playtesting.

**Local Mac build 0.5.5** passed 26,233 checks in 71 groups. The exported game data passed 5,479 checks. Nine scripted journeys covered 31 story events. All 72 required outcomes and four additional event records matched between the project and the exported game.

Five real-time runs on an Apple M2 at 2560 × 1440 gave a 95th percentile frame interval of 17.18 ms. Of 34,438 intervals, 4 exceeded 25 ms. The 95th percentile for the 83 room transitions was 17.45 ms. Camera positions stayed on the logical pixel grid within recording precision across 14,437 pairs of panning frames at constant zoom.

A separate 104-seed test checked paths through 2,288 generated locations and 2,600 reward offers. All runs used scripted inputs. The game source and production artwork remain private.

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
