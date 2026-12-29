# 2026 Week 16: draft posts

Drafts for the cards in this folder. Every number comes from `exports/weekly/2026/week_16.json`; calculator links reproduce each call exactly. Character counts use X's rules (links count as 23).

## worst-call.png

The costliest 4th-down call of Week 16: Dan Quinn punted on 4th & 1 at WAS 24, up 7 on MIN with 3:42 left.

Going for it: 84.3% win probability. What WAS did: 75.6%. That's 8.7 points given away.

https://gradient-descent-eta.vercel.app/calculator?yl=76&togo=1&diff=7&q=4&t=222&to=2&dto=0&spr=-7&v=a&oe=-0.000622&de=-0.02909&in=1

<sub>220/280</sub>

## top-3.png

Week 16's 3 costliest 4th-down calls (win-probability points lost):

1. Quinn (WAS) punt, 4th & 1 at WAS 24: -8.7
2. O'Connell (MIN) punt, 4th & 6 at MIN 33: -6.2
3. Monken (CLE) FG, 4th & 2 at BAL 12: -5.2

All three times, the model said go for it.

https://gradient-descent-eta.vercel.app/week/2026/16

<sub>275/280</sub>

## leaderboard.png

Wins given away on 4th down through Week 16: win probability lost vs the model's best call, summed over every graded call (1.00 = one win).

Fewest: Brady (BUF) 0.24, Bowles (TB) 0.25
Most: Payton (DEN) 0.82, Quinn (WAS) 0.71

Min 30 calls. https://gradient-descent-eta.vercel.app/week/2026/16

<sub>264/280</sub>

## gutsiest.png

Gutsiest correct call of Week 16: Andy Reid went for it on 4th & 3 at midfield, down 3 to SF in the 1st quarter.

Only 18% of coaches go there. The model agreed, by 4.5 points of win probability over punting. KC was stopped. Still the right call.

https://gradient-descent-eta.vercel.app/calculator?yl=50&togo=3&diff=-3&q=1&t=130&to=3&dto=3&spr=-1.5&v=h&rk=1&oe=0.091617&de=-0.02544

<sub>271/280</sub>

## Thread: the worst call (attach worst-call.png to post 1)

**1/5**

Week 16's costliest 4th-down call: up 7 on MIN with 3:42 left, Dan Quinn punted on 4th & 1 at WAS 24.

It cost WAS 8.7 points of win probability. Here's the math.

<sub>162/280</sub>

**2/5**

What WAS did. Punting: MIN starts at their own 32 on average, and WAS's win probability is 75.6%.

<sub>97/280</sub>

**3/5**

What the model wanted. Going for it: the model gives WAS a 77% chance to convert. Convert and WAS's win probability is 92%. Get stopped and it's 60%. Weighted together: 84.3%.

<sub>175/280</sub>

**4/5**

So going for it beats punting if WAS converts at least 49% of the time. The model puts it at 77%, so punting cost 8.7 points, the most of the 241 graded 4th downs in Week 16.

<sub>174/280</sub>

**5/5**

The model is trained on NFL play-by-play from 2006 to 2022 and runs in your browser. This link opens it on this exact situation, so you can move the ball and see where the call flips:

https://gradient-descent-eta.vercel.app/calculator?yl=76&togo=1&diff=7&q=4&t=222&to=2&dto=0&spr=-7&v=a&oe=-0.000622&de=-0.02909&in=1

<sub>208/280</sub>
