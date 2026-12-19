# Numberblock Pit Jump

## v2 - Faster every jump!
- Every successful jump raises the global speed by +0.10x (early), then +0.08x, then +0.06x, with no upper cap. The starting pace is livelier than v1.
- A live Speed Badge (⚡ 1.0x, 1.5x, ...) sits under the hearts and glows hotter (yellow, orange, red) as speed climbs. Spawn gaps shrink as speed rises.
- Speed milestone callouts: FASTER! (1.5x), TURBO! (2x), SUPER SPEED! (2.5x), LIGHTNING MODE! (3x), MEGA ZOOM!, ROCKET MODE!, HYPER SPEED!
- Spiky Rogues arrive from about jump 2-3 and get more frequent as speed grows.
- Waves of 2-3 characters spaced apart, including Numberblock + Spiky Rogue combos.
- Turbo Dashers with yellow streaks, Surprise Sprinters (speed up near the pit) from jump 4, and small hopping Zippy Numberblocks (1, 2, 3).
- Numberblock tap padding tightened to about 15% for real aiming; the Spiky Rogue hitbox stays fair.
- Game Over screen shows your top speed.

A cheerful browser game for kids (made for a 6-year-old). Numberblocks 1–10 walk in from the left toward a deep pit. Tap a Numberblock before it reaches the edge and it leaps onto the wooden bridge on the other side!

**Play:** https://common110804-pixel.github.io/numberblock-pit-jump/

## How to play
- **Tap / click a Numberblock** before it reaches the pit → it jumps with a "boing!", lands on the bridge, cheers **+1!** and trots off to the right.
- **Miss it** → it tumbles into the pit with a whistle and a splash, and you lose 1 of your **3 hearts**. Losing all 3 hearts ends the round.
- **Spiky Rogues** (dark spiky blocks with angry eyes and a pulsing red halo) start showing up after a few rescues. **Don't tap them** — tapping one ends the game instantly. Let them fall into the pit and you get **Nice dodge! +1**.
- **Golden Star**: sometimes floats above the pit. Jump a Numberblock through it for **+2 BONUS!**
- Every 5 rescues in a row: confetti, a fanfare and a banner like **AWESOME!** or **NUMBER HERO!**

## Challenge for a 6-year-old
- Numberblocks arrive at different speeds: slow strolls, medium jogs, and fast zooms with speed lines.
- As the score grows: **speed-changers** (a slow one that suddenly sprints near the pit, or a fast one that slows down), occasional **pairs**, and more Spiky Rogues. The first few are always gentle.
- Numberblocks have big, forgiving tap areas; the Spiky Rogue's tap area is tighter so a near-miss graze doesn't end the game.

## Tech
Single self-contained `index.html` (HTML5 Canvas + Web Audio), no build step. Works on phones (portrait or landscape) and desktop. Best score and mute setting are saved in the browser.

Run locally: `python3 -m http.server` in this folder, then open http://localhost:8000.
