# BIG ASS CLIFF JUMPAH: scoring audit

Hey! Jessie's cliff jumping game is live at www.jumphawaii.space, and the judging is the part we want sharp eyes on. You're getting the keys: play it, poke at it, and tell us where the scores feel wrong and how you'd fix them.

## How Jessie wants it to score (his words)

- "a clean landing is most important. a clean jump is important. height and distance are important. tricks are important. doing different tricks is important."
- "the body is supposed to be executing a certain amount of potential turns and so the skills in landing safely head or feet within 30°"
- "flips score high if you land them but you have to time them correctly"
- "I just landed a double backflip and got 5.8 it should have been 9.9"
- "half done flip is the worst. that's neck breaker. Not a cannonball. only a tucked knees to the chest is a cannonball."
- "we need headfirst dives and cannonballs"

## How it scores right now

Five judges each give a card out of 10, so a jump totals out of 50. All five judge the same jump; each leans up to half a point toward their own lane: Erv technique (landing), Dinny the show (the takeoff), Dia difficulty (tricks), Buffbot Bro creativity (variety), ShockBot hype (height).

The 50 points split like this:

- **Landing, 22:** any entry within 30° of straight up and down, head first or feet first, is clean. 22 minus 0.1 per degree off, plus 1 for a rip or a head-first dive (capped at 22). Cannonball 10. Past 30° is a dud (1). Past 60° is a belly flop or back slap (0, and it stings). A flip still really half way round at the water is a neck breaker (0).
- **Clean jump, 7:** 60% for any real leap, the rest from how close to the edge you let go and whether the takeoff was tidy (clipping the rock or a move still playing costs).
- **Height and distance, 7:** 60% for any real leap, the rest from run-up power and time in the air.
- **Tricks, 10:** a back or front flip is 5, a twist 3, a tuck, pike, starfish, knee grab or kick 1.5. A repeated pose counts half; flips never lose value. A double flip fills the tricks.
- **Variety, 4:** by how many different moves (1.5, 3, 4). Two or more flips count as a combo.
- A dud keeps a fifth of the jump, height, tricks and variety. A cannonball scores no tricks. Running off the edge zeroes the jump and halves the rest.

Flip buttons grey out when there isn't time left to finish one. The Dive button tips you over to go in head first; Cannonball tucks you in for the splash.

## Where it lives

- `game.js`, the function `judge(r)` (search for "function judge"). The landing call is in `entry()` just above it.
- `score-test.html`: open www.jumphawaii.space/score-test.html on any phone or computer. It runs the game's own `judge()` on 15 sample jumps (clean feet first, head-first dive, 25° off, tuck, three poses, one flip, double back flip, flip plus twist, cannonball, a dud, a belly flop, a neck breaker, running off the edge) and prints the five cards, the parts and the total. Pick a spot at the top to see how the bigger cliffs change it.

Numbers from 450 bot jumps tonight, average per judge: clean with no tricks 6.3, one flip 7.6, three moves with one flip 9.2, clean double flip 9.5 (best 9.7), cannonball 4.2, dud 0.5.

## What to send back

One file, named with the day and time first, like "sat morning jump hawaii scoring audit.md", in `docs/audits/`:

1. Jumps where the score felt wrong: what you did, what the cards said, what you think it should have been.
2. Anything in the rules above that fights Jessie's words.
3. Your formula, written out so we can drop it into `judge()`, with what the 15 sample jumps would score under it.

Have fun with it. Flip big.
