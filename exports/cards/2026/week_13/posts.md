# 2026 Week 13: draft posts

Drafts for the cards in this folder. Every number comes from `exports/weekly/2026/week_13.json`; calculator links reproduce each call exactly. Character counts use X's rules (links count as 23).

## worst-call.png

The costliest 4th-down call of Week 13: Andy Reid kicked a 34-yard field goal on 4th & 2 at LA 16, down 4 to LA in the 2nd quarter.

Going for it: 41.5% win probability. What KC did: 35.8%. That's 5.7 points given away.

https://gradient-descent-eta.vercel.app/calculator?yl=16&togo=2&diff=-4&q=2&t=230&to=2&dto=2&spr=-1.5&v=a&oe=0.109964&de=-0.137914&in=1

<sub>244/280</sub>

## top-3.png

Week 13's 3 costliest 4th-down calls (win-probability points lost):

1. Reid (KC) FG, 4th & 2 at LA 16: -5.7
2. Sirianni (PHI) punt, 4th & 1 at PHI 40: -4.8
3. Schottenheimer (DAL) FG, 4th & 1 at SEA 11: -4.5

All three times, the model said go for it.

https://gradient-descent-eta.vercel.app/week/2026/13

<sub>277/280</sub>

## leaderboard.png

Wins given away on 4th down through Week 13: win probability lost vs the model's best call, summed over every graded call (1.00 = one win).

Fewest: Bowles (TB) 0.19, Brady (BUF) 0.20
Most: Minter (BAL) 0.60, Quinn (WAS) 0.56

Min 30 calls. https://gradient-descent-eta.vercel.app/week/2026/13

<sub>264/280</sub>

## gutsiest.png

Gutsiest correct call of Week 13: Joe Brady went for it on 4th & 2 at NE 22.

Only 44% of coaches go there. The model agreed, by 5.2 points of win probability over kicking the field goal. BUF was stopped. Still the right call.

https://gradient-descent-eta.vercel.app/calculator?yl=22&togo=2&diff=-7&q=2&t=545&to=3&dto=2&spr=8.5&v=a&oe=0.075506&de=0.060326

<sub>251/280</sub>

## Thread: the worst call (attach worst-call.png to post 1)

**1/5**

Week 13's costliest 4th-down call: down 4 to LA in the 2nd quarter, Andy Reid kicked a 34-yard field goal on 4th & 2 at LA 16.

It cost KC 5.7 points of win probability. Here's the math.

<sub>186/280</sub>

**2/5**

What KC did. Kicking: the model gives the 34-yard try a 94% chance, and KC's win probability is 35.8%.

<sub>102/280</sub>

**3/5**

What the model wanted. Going for it: the model gives KC a 57% chance to convert. Convert and KC's win probability is 50%. Get stopped and it's 31%. Weighted together: 41.5%.

<sub>173/280</sub>

**4/5**

So going for it beats kicking if KC converts at least 26% of the time. The model puts it at 57%, so kicking the field goal cost 5.7 points, the most of the 184 graded 4th downs in Week 13.

<sub>188/280</sub>

**5/5**

The model is trained on NFL play-by-play from 2006 to 2022 and runs in your browser. This link opens it on this exact situation, so you can move the ball and see where the call flips:

https://gradient-descent-eta.vercel.app/calculator?yl=16&togo=2&diff=-4&q=2&t=230&to=2&dto=2&spr=-1.5&v=a&oe=0.109964&de=-0.137914&in=1

<sub>208/280</sub>
