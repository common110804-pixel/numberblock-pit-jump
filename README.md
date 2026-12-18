# Numberblock Pit Jump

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
