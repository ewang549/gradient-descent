# 2026 Week 15: draft posts

Drafts for the cards in this folder. Every number comes from `exports/weekly/2026/week_15.json`; calculator links reproduce each call exactly. Character counts use X's rules (links count as 23).

## worst-call.png

The costliest 4th-down call of Week 15: Sean Payton punted on 4th & 1 at DEN 22, down 6 to LV with 9:00 left.

Going for it: 27.5% win probability. What DEN did: 19.6%. That's 8.0 points given away.

https://gradient-descent-eta.vercel.app/calculator?yl=78&togo=1&diff=-6&q=4&t=540&to=2&dto=3&spr=6.5&v=a&oe=0.044396&de=0.159605&in=1

<sub>223/280</sub>

## top-3.png

The 3 costliest 4th-down calls of Week 15, in win-probability points lost:

1. Payton (DEN) punt, 4th & 1 at DEN 22: -8.0
2. Payton (DEN) FG, 4th & 1 at LV 36: -6.2
3. Taylor (CIN) FG, 4th & 7 at CAR 22: -4.9

All three times, the model said go for it.

https://gradient-descent-eta.vercel.app/week/2026/15

<sub>277/280</sub>

## leaderboard.png

Wins given away on 4th down through Week 15: win probability lost vs the model's best call, summed over every graded call (1.00 = one win).

Fewest: Bowles (TB) 0.22, Canales (CAR) 0.24
Most: Payton (DEN) 0.79, Steichen (IND) 0.65

Min 30 calls. https://gradient-descent-eta.vercel.app/week/2026/15

<sub>269/280</sub>

## gutsiest.png

Gutsiest correct call of Week 15: Zac Taylor went for it on 4th & 4 at CAR 25, scoreless vs CAR in the 1st quarter.

Only 7% of coaches go there. The model agreed, by 4.8 points of win probability over punting. CIN was stopped. Still the right call.

https://gradient-descent-eta.vercel.app/calculator?yl=25&togo=4&diff=0&q=1&t=735&to=3&dto=3&spr=3.5&v=a&oe=0.143731&de=0.095399

<sub>274/280</sub>

## Thread: the worst call (attach worst-call.png to post 1)

**1/5**

Week 15's costliest 4th-down call: down 6 to LV with 9:00 left, Sean Payton punted on 4th & 1 at DEN 22.

It cost DEN 8.0 points of win probability. Here's the math.

<sub>165/280</sub>

**2/5**

What DEN did. Punting: LV starts at their own 34 on average, and DEN's win probability is 19.6%.

<sub>96/280</sub>

**3/5**

What the model wanted. Going for it: the model gives DEN a 81% chance to convert. Convert and DEN's win probability is 30%. Get stopped and it's 15%. Weighted together: 27.5%.

<sub>175/280</sub>

**4/5**

So going for it beats punting if DEN converts at least 31% of the time. The model puts it at 81%, so punting cost 8.0 points, the most of the 220 graded 4th downs in Week 15.

<sub>174/280</sub>

**5/5**

The model is trained on NFL play-by-play from 2006 to 2022 and runs in your browser. This link opens it on this exact situation, so you can move the ball and see where the call flips:

https://gradient-descent-eta.vercel.app/calculator?yl=78&togo=1&diff=-6&q=4&t=540&to=2&dto=3&spr=6.5&v=a&oe=0.044396&de=0.159605&in=1

<sub>208/280</sub>
