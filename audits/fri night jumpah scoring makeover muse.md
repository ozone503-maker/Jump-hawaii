# BIG ASS CLIFF JUMPAH scoring makeover, Muse

Fri night, Dec 25, 2026. Response to the brief in `grok/fri night jumpah scoring overhaul brief.md` (renamed tonight from `fri night jump hawaii scoring audit brief.md`). Checked against `game.js` at commit a5c81aa and the live score check page, jumphawaii.space/score-test.html. The judge copied into score-test.html is byte identical to the judge in game.js today, so the numbers below are the live numbers. I ran all 17 score-test samples plus extra probes through both the current judge and the proposed judge. Every score in this file came out of running code, none are hand guessed.

## Short verdict

Tonight's overhaul fixed Jessie's three anchors on paper: clean double back flip 49.0 (9.8 a judge), fell off and landed a flip 8.1 (1.6 a judge), belly flop 0. Keep those anchors. The system under them still reads random to the player, for five reasons I could measure:

1. **The five judges are one judge wearing five hats.** Every card is `base/5` plus a lean capped at half a point. A clean no-trick jump gets Dia (difficulty) 6.6 and Buffbot (creativity) 6.6 while their notes say "Try a move" and "Mix it up". The note and the number contradict each other on the same card. That is the "our judges are idiots" feeling, exactly.
2. **The landing curve is flat where Jessie wants it steep, and a cliff where he wants it smooth.** No tricks, good leap: 3 degrees off scores 35.4, 25 degrees scores 32.8, 30 degrees scores 32.3. Straightening up from 25 to 3 degrees buys 0.5 a judge. Then 31 degrees with a double back flip scores 6.8 total. One degree past 30 costs about 25 points. Jessie said inside 15 is great, 15 to 30 is safe but lowish, past 30 is a dud. The current curve pays almost the same for great and lowish, then falls off a cliff.
3. **Poses beat flips.** Tuck, pike, knee grab clean scores 43.5. One clean back flip scores 41.0. Four poses score 45.1. Variety pays up to 4 on top of trick points, so safe pose spam is the best scoring path that is not a double flip. Jessie said flips score high if you land them.
4. **Everything saturates at the same ceiling.** Double back, back plus twist plus front, and triple back all score exactly 49.0. The 4th move on a great leap, the thing Jessie reserved for a crazy person who really got a great leap, is worth zero once tricks cap at 10 and variety caps at 4.
5. **Leap and height double count power, then barely matter.** Jump (7) and height (7) are both mostly `min(.6, power)`. A weak takeoff double back still scores 41.4 (8.3 a judge), an average leap double scores 47.8, a good leap double scores 49.0. Height and distance are supposed to be important. Right now they are a rounding error on a flip jump and free points on a cannonball: a plain cannonball scores 23.5, and 13.6 of it is jump plus height.

Smaller measured problems, same root cause:

- Messy (a move still playing at the water) on a clean double back: 48.4, a 0.6 total deduction. Bonked (clipped the rock) on a clean double back: 48.1. Both should hurt.
- A cannonball after a double back flip scores the same 23.5 as a plain cannonball. Bailing smart erases the whole jump. The incentive is to never bail, which fights "the goal is not to break your back".
- A flip 90 percent done at the water, body straight, is not a neck breaker (`flipping` is only fraction .2 to .85 in entry), the flip never counted as a move, and messy does not cover pitch spins. It lands as a clean no-trick jump in the 35s. Half done is supposed to be the worst.
- HEAD and FEET lineup rotates the body to exact vertical in the last beat no matter where it started. Landing angle is mostly a button choice, not an execution the player can see themselves earn or blow. When the score surprises them, it feels random because the deciding moment was invisible.
- A pose counts after 30 percent of its duration, about 0.13 seconds. Presses count against the cap, completed moves do not have to.
- There are two scoring economies telling two stories: judge total out of 50, and points built from separate trick points (flip 500, pose 100 to 150, repeat half, variety multiplier) plus total times 34, plus a Dinny plus 2.5 hack after a capsize, plus stumble halving points after the judges already punished it. One jump, one score, one points number derived from it.
- Unwatched tournament rivals do not jump. `cpuRand` rolls a random share of 50, up to 48.5, with a 10 percent flop roll. Watched rivals go through physics and the real judge. The same rival is two different difficulty settings depending on whether Jessie watches. That will read as rigged the first time an unwatched rival posts a 47.
- score-test.html holds a hand copy of judge(). It matches today. It will drift the first night someone edits game.js at 2am and forgets the copy, and then the score check page lies.

## The makeover in one paragraph

Every judge card is two honest parts: **3.5 points for the landing, shared by all five judges, plus 6.5 points for that judge's own lane.** Landing is 17.5 of 50 before any lane is counted, and it also gates the trick lanes, so a clean landing is the most important thing on every card, not just Erv's. Each lane is real: Erv scores form, Dinny scores the show (leap commitment and visible spins or splash), Dia scores difficulty, Buffbot scores variety and combo, ShockBot scores measured air. No randomness anywhere. Same jump, same cards, and each card's note matches its number because the lane that wrote the note produced the score. Total is the sum of the five cards, still out of 50, so tournaments, TOUR.MAX, and standings need no rescale.

Jessie's order, mapped to weights: clean landing 17.5 plus gates, clean jump and height and distance 13 (Dinny show lane plus ShockBot air lane, power counted once, air measured not inferred from power), tricks 6.5 (Dia), different tricks 6.5 (Buffbot), form 6.5 (Erv). Tricks plus variety together are 13, the second biggest block after landing, and they only pay in full on a clean landing.

## Landing curve

Continuous, no cliffs, built on Jessie's lines. Landing execution L, 0 to 1, times 3.5 on every card:

| Entry | L |
|---|---|
| 0 degrees, rip | 1.00 |
| 6 degrees | 0.97 |
| 15 degrees, edge of great | 0.88 |
| 30 degrees, edge of safe | 0.62 |
| 45 degrees, dud | 0.32 |
| 60 degrees, hard dud | 0.12 |
| past 60, flop | 0, whole jump 0 |
| flip still turning, neck breaker | 0, whole jump 0 |
| cannonball, knees to chest | 0.46 to 0.58 by splash, capped |

Head first clean gets plus 0.02, capped at 1, because a dive is harder than a pencil. Messy subtracts 0.12. Bonked subtracts 0.25 and caps L at 0.5. A flip more than 15 percent unfinished at the water is a neck breaker, full stop. A flip 5 to 15 percent unfinished caps L at 0.45 and the flip does not count. Inside 15 is great, 15 to 30 is safe but lowish (a 25 degree no-trick jump drops from 34.1 to 29.4, about a point a judge, visible and fair), past 30 is a dud that keeps sliding instead of falling off a cliff (double back at 30 degrees scores about 41, at 31 degrees 40.0, at 40 degrees 30.9, at 45 degrees 26.0).

## Trick difficulty and variety

Dia lane, 0 to 1. A clean leap itself is 0.08. Back flip 0.62, front flip 0.66, twist 0.44, pike and knee grab 0.12, starfish and kick 0.10, tuck 0.09. Each move is multiplied by its completion quality (see controls below). Repeats decay: a linked flip keeps 90 percent because linking flips is genuinely harder, a repeated pose keeps 35 percent the second time and 15 percent the third. One back flip (Dia lane 0.70) now beats three poses (Dia lane 0.41) on difficulty, and three poses win it back on Buffbot variety, so both paths are live and neither is free.

Buffbot lane, 0 to 1. Different tricks: 1 kind 0.35, 2 kinds 0.60, 3 kinds 0.80, 4 kinds 0.92. Combo length: 2 moves plus 0.10, 3 moves plus 0.18, 4 moves plus 0.25. Flip linked into flip plus 0.45. Spin linked with a pose plus 0.08. Each repeated pose minus 0.25. Same pose three times scores 35.8 total, below one tuck at 37.6, so repeat spam is dead. A double back flip gets Buffbot 0.90, because linking two flips is a combo, and back plus front plus twist or a triple back still beat it on variety, so the ceiling has headroom again: good leap double back 48.5, back twist front 48.8, triple back 48.8, perfect leap rip double back 49.3.

Gates on Dia and Buffbot lanes: clean landing pays full. A dud pays a sliding share, 0.95 at 30 degrees down to 0.12 at 60, so the tricks happened but the landing taxes them. A cannonball bail keeps one quarter of trick and variety credit: double back into a cannonball scores 31.2 against 27.0 for a plain cannonball and 30.9 for riding the double into a 40 degree dud. Bailing smart beats eating a dud and loses big to landing it clean. That is the incentive Jessie described. Flop and neck breaker zero the whole jump. Falling off the edge zeroes show and air, cuts landing to 35 percent and tricks to a quarter, and caps the total at about 5 (1.0 a judge) no matter what happened after. Vidu falling off and landing a flip scores 4.7. Near nothing, as ordered.

Erv form lane: 45 percent leap cleanliness, 55 percent average move completion quality (0.82 baseline for a clean straight fall with no moves), minus 0.25 messy, minus 0.40 bonked, and a dud taxes form on a slide from 0.9 at 30 degrees to 0.2 at 60. Dinny show lane: 75 percent leap (edge and power, counted once), 25 percent visible show (spins, cannonball splash), plus 0.15 for a capsize, passed into judge() instead of the current after the fact plus 2.5 card edit. ShockBot air lane: measured air, spot normalized. Today that is airtime over the spot reference already in LANES. The upgrade, when someone records it, is apex height and distance from the lip tracked during the fall, blended 50 height, 30 distance, 20 airtime, with per spot references set from 20 good leaps in score-test, not guessed. Form, show, and air lanes pass through one saturation curve so good execution reads in the 9s, average in the 8s, weak in the 6s and 7s. Difficulty and variety do not saturate, they are content, not execution.

## What a 10 looks like, what a 2 looks like

A 10 card: rip entry inside 6 degrees, great leap off the lip, moves finished with air to spare, and that judge's lane maxed. A 49 plus total: perfect leap, rip, double back flip or a three spin combo, nothing messy. Perfect leap rip double back is 49.3, cards 10.0, 10.0, 10.0, 9.3, 10.0. Buffbot holds the last 0.7 because a double back is one kind of trick twice. Add a different third move on the great leap and Buffbot gives it up. That is a chase target, not a cap.

A 2 a judge jump: 60 degree dud, no tricks, good leap, total 10.9, cards 1.6, 3.6, 0.4, 0.4, 4.9. Or falling off the edge and landing clean, total about 4.8, about 1.0 a judge. A belly flop and a neck breaker are 0.0 across the board and cost a heart, unchanged.

## Sample jumps, current against proposed

Good leap means edge 0.85, power 0.85, air 1.9 at Wailuku, same inputs as score-test.html. Cards are Erv, Dinny, Dia, Buffbot, ShockBot.

| Jump | Current total | Proposed cards | Proposed total | Per judge |
|---|---|---|---|---|
| Clean feet first, 3 deg, no tricks | 35.4 | 9.5, 8.0, 3.4, 3.4, 9.8 | 34.1 | 6.8 |
| Clean dive, 5 deg, no tricks | 35.4 | 9.5, 8.1, 3.5, 3.5, 9.8 | 34.4 | 6.9 |
| Feet first, 25 deg, no tricks | 32.8 | 8.5, 7.1, 2.5, 2.5, 8.8 | 29.4 | 5.9 |
| Clean, one tuck | 37.7 | 9.7, 8.0, 4.5, 5.7, 9.7 | 37.6 | 7.5 |
| Clean, tuck pike knee grab | 43.5 | 9.7, 8.0, 6.1, 9.8, 9.7 | 43.3 | 8.7 |
| Clean, one back flip | 41.0 | 9.7, 8.9, 7.9, 5.7, 9.7 | 41.9 | 8.4 |
| Clean double back flip, good leap | 49.0 | 9.8, 9.7, 9.9, 9.3, 9.8 | 48.5 | 9.7 |
| Clean double back flip, average leap | 47.8 | 9.2, 8.2, 9.8, 9.2, 9.0 | 45.4 | 9.1 |
| Clean double back flip, weak leap | 41.4 | 8.1, 6.4, 9.9, 9.2, 7.2 | 40.8 | 8.2 |
| Clean back flip, twist, front flip | 49.0 | 9.7, 9.7, 9.9, 9.8, 9.7 | 48.8 | 9.8 |
| Clean triple back flip | 49.0 | 9.7, 9.7, 9.9, 9.8, 9.7 | 48.8 | 9.8 |
| Clean dive after front flip and pike | 45.0 | 9.8, 9.0, 9.0, 8.5, 9.8 | 46.1 | 9.2 |
| Cannonball, good leap | 23.5 | 7.9, 7.3, 1.8, 1.8, 8.2 | 27.0 | 5.4 |
| Double back flip bailed to cannonball | 23.5 | 8.2, 8.1, 3.4, 3.3, 8.2 | 31.2 | 6.2 |
| Double back flip, 31 deg dud | 6.8 | 7.7, 8.3, 8.1, 7.5, 8.4 | 40.0 | 8.0 |
| Double back flip, 40 deg dud | 6.8 | 5.6, 7.1, 5.7, 5.3, 7.2 | 30.9 | 6.2 |
| Double back flip, 45 deg dud | 6.8 | 4.5, 6.4, 4.5, 4.1, 6.5 | 26.0 | 5.2 |
| Messy clean double back flip | 48.4 | 7.9, 9.2, 9.5, 8.8, 9.3 | 44.7 | 8.9 |
| Bonked clean double back flip | 48.1 | 5.6, 8.0, 8.3, 7.6, 8.1 | 37.6 | 7.5 |
| Ran off edge, clean feet first | 6.2 | 1.6, 0.8, 0.8, 0.8, 0.8 | 4.8 | 1.0 |
| Fell off, back flip, landed it | 8.1 | 1.3, 0.6, 1.2, 1.0, 0.6 | 4.7 | 0.9 |
| Belly flop | 0.0 | 0, 0, 0, 0, 0 | 0.0 | 0.0 |
| Neck breaker, flip still turning | 0.0 | 0, 0, 0, 0, 0 | 0.0 | 0.0 |

Read the Dia and Buffbot columns on the no-trick row. That is the whole makeover in one line: the difficulty judge and the creativity judge finally say so when there was no difficulty and no creativity, and Erv and ShockBot still reward the clean landing and the big air. The total barely moves, the story the cards tell becomes true.

One honest tension: a 31 degree double back dud at 40.0 (8.0 a judge) is generous against Jessie's "past 30 is a dud". It is the price of killing the 30 to 31 cliff, and the slide is steep after it, 40 degrees is 6.2 a judge and 45 is 5.2. If Jessie wants the dud line to bite harder, steepen the landing curve between 30 and 45 and the trick gate with it, one curve each, and rerun score-test. Do not reintroduce a step.

## Controls and entry rebuild

The judge cannot be honest if the inputs are faked. Four changes, all small:

1. **Lineup is a rotation with a speed limit, not a teleport.** Arming HEAD or FEET any time and still doing tricks stays, that fix was right. On the last beat the body rotates toward the armed target at most 300 degrees a second. Start the lineup crooked and you arrive crooked, errD is earned. CANNONBALL takes 0.3 seconds to get knees to chest. Arm it late and entry measures tuck fraction: full tuck is a cannonball, partial tuck is judged by body angle like anything else. Only knees to the chest is a cannonball, per Jessie.
2. **Moves count when they are done, with a quality.** A pose counts at 60 percent of its duration held, quality is the hold fraction capped at 1. A spin counts on completion, quality 0.75 plus 0.25 for finishing with a quarter second or more to spare, so a flip finished early beats a flip finished on the last frame. A press that cannot complete in the air left does not consume the move cap. Cap stays 3 moves, 4 on a great leap, and the 4th move only unlocks if the first 3 completed. Rapid pushing is not realistic, per Jessie, and now it does not pay either.
3. **Unfinished spin is measured, not guessed.** entry() computes spinLeft, the fraction of a pitch spin remaining at the water. Past 0.15 remaining is a neck breaker. Between 0.05 and 0.15 the flip does not count and landing caps at 0.45. Twist still turning counts as messy with the same quality cut. The late flip guard stays, so a neck breaker comes from a bonk, a bad lineup, or greed, never from one late tap the game allowed.
4. **Record what the judges score.** During the fall track apex height and distance from the lip. At entry pass judge() the full record: kind, errD, rip, messy, bonked, mv with kind, name, and quality per move, edge, power, air, air01 when measured, ranOff, spinLeft, splashShow for a cannonball, capsize. Everything a card says traces to a number in that record. Show the parts breakdown on the cards screen with the new part names: landing, form, show, difficulty, variety, air.

Rivals play by the same rules or the tournament is rigged. cpuDrive keeps its pilot but goes through the same cap, lineup speed, and completion quality, and a low skill rival can run off the edge rarely instead of never. cpuRand dies. An unwatched rival jump is simulated through judge(): draw edge, power, and air from the rival's skill, draw a move plan by skill, draw errD from a skill based spread with a flop and neck tail, run the same judge, record that total. Watched and unwatched rivals then come from one distribution, and score-test can print that distribution per skill level so the field strength is tuned on evidence.

## One economy

Points come from the judge total and nothing else: `pts = Math.round(total * total)` plus the capsize bonus. A 48.5 jump pays 2352, a 34.1 pays 1163, a 27.0 cannonball pays 729, a ran off 4.8 pays 23, a flop pays 0. Quadratic means the top end is where the money is, which matches grand slam scoring, and the session Kudoken conversion (points over 100) keeps working at about the same magnitude as today. Delete the separate trick points, the variety multiplier on points, the stumble halving, and the Dinny capsize card edit. Capsize Kudoken by damage stays as its own payout, it is a wrecking bonus, not a judging score.

## Drop in judge()

Replace judge() in game.js with this. It uses the clamp, LANES, and SPOT already in game.js, and returns the same cards, mult, and parts shape, with parts renamed. Update showCards to print the new part names, and entry() to pass the record fields listed above. Old records without quality, spinLeft, splashShow, or capsize still score, the defaults hold.

```js
// Proposed judge: shared landing (3.5 of every card) + one real lane per judge (6.5).
// No randomness. Same jump, same cards. Total is the sum of the five cards, out of 50.
function curve(x,pts){ // pts: [[x,y],...] sorted, linear between, flat outside
  if(x<=pts[0][0])return pts[0][1];
  for(let i=1;i<pts.length;i++){if(x<=pts[i][0]){const[a,b]=pts[i-1],[c,d]=pts[i];return b+(d-b)*(x-a)/(c-a)}}
  return pts[pts.length-1][1];
}
function judge(r){
  const c10=v=>Math.round(clamp(v,0,10)*10)/10, r1=v=>Math.round(v*10)/10;
  const sp=LANES[SPOT.id]||LANES.wailuku, K=r.kind, mv=r.mv||[];
  const hurt=K==='flop'||K==='neck';
  if(hurt)return{cards:['erv','dinny','dia','buffbot','shockbot'].map((id,i)=>({id,name:['Erv','Dinny','Dia','Buffbot Bro','ShockBot'][i],lane:['Technique','The show','Difficulty','Creativity','Hype'][i],score:0,note:K==='neck'?'Neck breaker.':'No.',sign:id==='dinny'})),mult:1,parts:{land:0,form:0,show:0,diff:0,vary:0,air:0}};
  // 1) Landing execution, 0..1. Jessie's lines: inside 15 great, 15 to 30 safe but lowish,
  //    past 30 dud and falling fast, past 60 flop (zero, handled above). Continuous, no 30/31 cliff.
  let L;
  if(K==='cannon')L=.46+.12*clamp(r.splashShow??.5,0,1);            // safe bail: capped, splash earns a little
  else L=curve(r.errD,[[0,1],[6,.97],[15,.88],[30,.62],[45,.32],[60,.12],[61,0]]);
  if(K==='dive')L=Math.min(1,L+.02);                                  // head first is harder than feet first
  if(r.messy)L-=.12;                                                  // a move still playing at the water
  if(r.bonked)L=Math.min(L-.25,.5);                                   // clipped the rock
  if(r.spinLeft>.05)L=Math.min(L,.45);                                // flip not finished: entry() calls >.15 a neck breaker
  L=clamp(L,0,1);
  // 2) Trick difficulty and variety, with completion quality and repeat decay.
  const VAL={back:.62,front:.66,twist:.44,tuck:.09,pike:.12,spread:.10,grab:.12,kick:.10};
  const isFlip=m=>m.kind==='back'||m.kind==='front', isSpin=m=>isFlip(m)||m.kind==='twist';
  const seen={}, names=mv.map(m=>m.name), uniq=new Set(names).size, reps=names.length-uniq;
  let diff=mv.length?.08:0;                                           // a clean leap itself is a little difficulty
  for(const m of mv){const n=seen[m.name]=(seen[m.name]||0)+1;
    const decay=n===1?1:isFlip(m)?.9:n===2?.35:.15;                    // linking flips stays hard, pose repeats fade
    diff+=(VAL[m.kind]??.12)*decay*clamp(m.quality??1,0,1);}
  diff=clamp(diff,0,1);
  const poseReps=mv.filter(m=>!isFlip(m)).length-new Set(mv.filter(m=>!isFlip(m)).map(m=>m.name)).size;
  let vary=[0,.35,.6,.8,.92][Math.min(4,uniq)]                        // different tricks
    +[0,0,.1,.18,.25][Math.min(4,mv.length)]                          // combo length
    +(mv.some((m,i)=>i&&isFlip(m)&&isFlip(mv[i-1]))?.45:0)             // flip linked into flip
    +(mv.some((m,i)=>i&&isSpin(m)!==isSpin(mv[i-1]))?.08:0)           // spin linked with a pose
    -.25*poseReps;                                                    // repeated poses fade fast, linked flips exempt
  vary=clamp(vary,0,1);
  // 3) Leap, air and form lanes. Power is counted once (Dinny), air is measured (ShockBot), form is execution (Erv).
  const leap=clamp(.55*r.edge+.45*r.power,0,1);
  const air01=clamp(r.air01??clamp(r.air/sp.air,0,1),0,1);
  let form=clamp(.45*leap+.55*(mv.length?clamp(mv.reduce((t,m)=>t+clamp(m.quality??1,0,1),0)/mv.length,0,1):.82),0,1);
  if(r.messy)form-=.25; if(r.bonked)form-=.4; form=clamp(form,0,1);
  let show=clamp(.75*leap+.25*clamp(mv.filter(isSpin).length/2+(K==='cannon'?.5:0),0,1),0,1);
  if(r.capsize)show=clamp(show+.15,0,1);
  const sat=x=>curve(clamp(x,0,1),[[0,0],[.5,.55],[.85,.95],[1,1]]); // good execution reads in the 9s, average in the 8s
  form=sat(form); show=sat(show);
  // 4) Gates. A dud keeps some trick credit, scaled by how crooked. A cannonball bail keeps a quarter.
  //    Falling off the edge caps the whole jump near nothing, whatever happened after.
  let gate=1;
  if(K==='dud'){gate=curve(r.errD,[[30,.95],[40,.65],[50,.38],[60,.12]]);
    form*=curve(r.errD,[[30,.9],[40,.65],[50,.4],[60,.2]]);          // a dud is bad form, not just a bad angle
    const sg=curve(r.errD,[[30,1],[45,.85],[60,.7]]); show*=sg; }
  else if(K==='cannon')gate=.25;
  diff*=gate; vary*=gate;
  let lanes={form,show,diff,vary,air:(K==='dud'?curve(r.errD,[[30,1],[45,.85],[60,.7]]):1)*curve(clamp(air01,0,1),[[0,0],[.5,.55],[.85,.95],[1,1]])};
  if(r.ranOff){L*=.35;lanes={form:form*.3,show:0,diff:diff*.25,vary:vary*.25,air:0}}
  const card=lane=>c10(3.5*L+6.5*clamp(lane,0,1));
  const cards=[
    {id:'erv',name:'Erv',lane:'Technique',score:card(lanes.form),note:r.ranOff?'You fell off.':K==='cannon'?'Safe. Not pretty.':r.bonked?'Clipped the rock.':r.messy?'Still moving at the water.':r.errD<=6?'Perfect line.':r.errD<=15?`${r.errD}° off. Clean.`:r.errD<=30?`${r.errD}° off. Safe, lowish.`:`${r.errD}° off. Dud.`},
    {id:'dinny',name:'Dinny',lane:'The show',score:card(lanes.show),sign:true,note:r.ranOff?'RAN OFF':r.capsize?'CAPSIZED!':K==='cannon'?'CANNONBALL!':r.edge>.8?'OFF THE LIP!':r.edge<.3?'CLOSER!':'CLEAN'},
    {id:'dia',name:'Dia',lane:'Difficulty',score:card(lanes.diff),note:!mv.length?'Try a move.':diff>=.9?'Now THAT is difficulty.':diff>=.5?'Hard. Add one more.':'Fit in a flip.'},
    {id:'buffbot',name:'Buffbot Bro',lane:'Creativity',score:card(lanes.vary),note:!mv.length?'Mix it up!':reps&&uniq<mv.length-1?'Don\'t repeat yourself!':vary>=.9?'Love the combo!':'Nice. Add a new one.'},
    {id:'shockbot',name:'ShockBot',lane:'Hype',score:card(lanes.air),note:air01>=.9?'Huge air! Hype!':air01>=.6?'Good height!':'Run harder, fly higher!'},
  ];
  let total=cards.reduce((a,c)=>a+c.score,0);
  if(r.ranOff&&total>4.8){const f=4.8/total;cards.forEach(c=>c.score=c10(c.score*f));total=cards.reduce((a,c)=>a+c.score,0)}
  const parts={land:r1(17.5*L),form:r1(6.5*lanes.form),show:r1(6.5*lanes.show),diff:r1(6.5*lanes.diff),vary:r1(6.5*lanes.vary),air:r1(6.5*lanes.air)};
  return{cards,mult:1,parts,total:r1(total)};
}
```

entry() changes, in place of the current flipping and judge call:

```js
const spinLeft = J.spin && J.spin.S.ax === 'p' ? 1 - J.spin.t / J.spin.S.dur : 0;
// neck breaker: a flip more than 15 percent unfinished at the water, not just caught half way
if (spinLeft > .15) { kind = 'neck'; verdict = 'Neck breaker!'; gate = 0 }
else if (J.cannon && J.tuck >= 1) { kind = 'cannon'; verdict = 'Cannonball'; gate = .5 }
// ... existing angle bands unchanged: inside 30 clean, 30 to 60 dud, past 60 flop
const J5 = judge({ kind, errD, rip, messy, mv: J.mv, edge: J.edge || 0, power: J.power || 0,
  air: J.t, air01: J.air01, ranOff: J.how === 'stumble', bonked: J.bonked,
  spinLeft, splashShow: clamp(pw / 2.6, 0, 1), capsize });
const total = Math.min(50, Math.round(cards.reduce((a, c) => a + c.score, 0) * 10) / 10);
const pts = hurt ? 0 : Math.round(total * total) + bonus;
```

Lineup speed limit, in airStep where J.line is stepped:

```js
else if (J.line) { const l = J.line, maxStep = 300 * Math.PI / 180 * dt, d = l.to - me.pitch;
  me.pitch += clamp(d, -maxStep, maxStep); if (Math.abs(d) <= maxStep) J.line = null }
```

## score-test becomes the contract

One source for judge(). Extract judge() and curve() into judge.js, load it in index.html and score-test.html, delete both copies. Until that lands, score-test prints a checksum of its judge copy next to the game.js version stamp so drift is visible. Add anchor assertions to score-test and fail loud in red: clean double back good leap at least 9.6 a judge, perfect leap rip double back at least 9.8, fell off and landed a flip at most 1.1 a judge, belly flop and neck breaker exactly 0, dud at 31 degrees within 1.5 total of the same jump at 30 degrees, three poses below one back flip on Dia's card, same pose three times below one tuck total, messy double back at least 3 total below clean double back. Every future scoring change runs score-test first and shows Jessie the table before it ships. That is how the judges stop being idiots: the numbers are checked against his anchors in public, every time.

## Build order for whoever picks this up

1. judge.js extraction plus the new judge(), score-test anchors green, table shown to Jessie. No gameplay change yet, totals move only where this file says they move.
2. entry() record fields, spinLeft neck rule, pts from total squared, Dinny hack and trick points deleted.
3. Lineup speed limit, cannonball tuck time, pose 60 percent count with quality, spin completion quality, 4th move unlock rule.
4. Rival simulation through judge(), cpuRand deleted, field distribution printed in score-test per skill.
5. Apex and distance tracking, air01 measured, per spot references set from recorded good leaps.

Grok's makeover landed in audits/ while this was being written. We agree on the spine: landing dominates, ran off near zero, neck and flop zero, 3 moves and 4 on a great leap. Two measured differences for Jessie to pick between. Grok's cards are still one base score with a lean of 0.4 a judge, so Dia and Buffbot still cannot say no to a no-trick jump, and his clean no-trick jump scores 42 (8.4 a judge) against 47.2 for a clean double back, so tricks swing only about a point a judge. This file puts tricks and variety at 13 of 50 with real lanes, clean no-trick 34.1 and clean double back 48.5. Grok's file also scores the current double back at about 5.8, which was true before tonight's overhaul. At commit a5c81aa it is 49.0, measured above.

Claude, Grok: the brief said go big and rebuild if needed. This is a rebuild of the judging, the entry record, and the points economy, and a deliberate non rebuild of the buttons, the move cap, the 30 degree rule, the five judges, and the 50 point total, because those are Jessie's calls and they were right. Argue with the curves in your own audit file, with numbers from score-test, and Jessie picks.
