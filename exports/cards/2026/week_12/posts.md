# 2026 Week 12: draft posts

Drafts for the cards in this folder. Every number comes from `exports/weekly/2026/week_12.json`; calculator links reproduce each call exactly. Character counts use X's rules (links count as 23).

## worst-call.png

The costliest 4th-down call of Week 12: Shane Steichen punted on 4th & 1 at IND 35, down 4 to NYG with 4:58 left.

Going for it: 23.3% win probability. What IND did: 17.7%. That's 5.6 points given away.

https://gradient-descent-eta.vercel.app/calculator?yl=65&togo=1&diff=-4&q=4&t=298&to=3&dto=3&spr=-4.5&v=h&oe=-0.175616&de=-0.085574&in=1

<sub>227/280</sub>

## top-3.png

Week 12's 3 costliest 4th-down calls (win-probability points lost):

1. Steichen (IND) punt, 4th & 1 at IND 35: -5.6
2. LaFleur (GB) punt, 4th & 1 at GB 20: -4.6
3. Shanahan (SF) FG, 4th & 4 at SEA 40: -4.5

All three times, the model said go for it.

https://gradient-descent-eta.vercel.app/week/2026/12

<sub>275/280</sub>

## leaderboard.png

Wins given away on 4th down through Week 12: win probability lost vs the model's best call, summed over every graded call (1.00 = one win).

Fewest: Brady (BUF) 0.15, Bowles (TB) 0.19
Most: Minter (BAL) 0.60, Payton (DEN) 0.55

Min 30 calls. https://gradient-descent-eta.vercel.app/week/2026/12

<sub>265/280</sub>

## gutsiest.png

Gutsiest correct call of Week 12: Jesse Minter went for it on 4th & 1 at BAL 24, up 7 on HOU with 7:15 left.

Only 9% of coaches go there. The model agreed, by 8.3 points of win probability over punting. BAL converted.

https://gradient-descent-eta.vercel.app/calculator?yl=76&togo=1&diff=7&q=4&t=435&to=2&dto=3&spr=-6.5&v=a&oe=-0.078432&de=-0.020325&in=1

<sub>243/280</sub>

## Thread: the worst call (attach worst-call.png to post 1)

**1/5**

Week 12's costliest 4th-down call: down 4 to NYG with 4:58 left, Shane Steichen punted on 4th & 1 at IND 35.

It cost IND 5.6 points of win probability. Here's the math.

<sub>169/280</sub>

**2/5**

What IND did. Punting: NYG starts at their own 21 on average, and IND's win probability is 17.7%.

<sub>97/280</sub>

**3/5**

What the model wanted. Going for it: the model gives IND a 71% chance to convert. Convert and IND's win probability is 29%. Get stopped and it's 10%. Weighted together: 23.3%.

<sub>175/280</sub>

**4/5**

So going for it beats punting if IND converts at least 40% of the time. The model puts it at 71%, so punting cost 5.6 points, the most of the 230 graded 4th downs in Week 12.

<sub>174/280</sub>

**5/5**

The model is trained on NFL play-by-play from 2006 to 2022 and runs in your browser. This link opens it on this exact situation, so you can move the ball and see where the call flips:

https://gradient-descent-eta.vercel.app/calculator?yl=65&togo=1&diff=-4&q=4&t=298&to=3&dto=3&spr=-4.5&v=h&oe=-0.175616&de=-0.085574&in=1

<sub>208/280</sub>
