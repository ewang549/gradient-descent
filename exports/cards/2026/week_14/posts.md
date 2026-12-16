# 2026 Week 14: draft posts

Drafts for the cards in this folder. Every number comes from `exports/weekly/2026/week_14.json`; calculator links reproduce each call exactly. Character counts use X's rules (links count as 23).

## worst-call.png

The costliest 4th-down call of Week 14: DeMeco Ryans punted on 4th & 8 at WAS 43, tied 19-19 with WAS with 1:53 left.

Going for it: 52.7% win probability. What HOU did: 47.4%. That's 5.4 points given away.

https://gradient-descent-eta.vercel.app/calculator?yl=43&togo=8&diff=0&q=4&t=113&to=3&dto=3&spr=3&v=a&oe=0.096192&de=0.022321

<sub>231/280</sub>

## top-3.png

The 3 costliest 4th-down calls of Week 14, in win-probability points lost:

1. Ryans (HOU) punt, 4th & 8 at WAS 43: -5.4
2. Payton (DEN) FG, 4th & 3 at NYJ 18: -4.1
3. LaFleur (GB) FG, 4th & 4 at BUF 15: -4.0

All three times, the model said go for it.

https://gradient-descent-eta.vercel.app/week/2026/14

<sub>277/280</sub>

## leaderboard.png

Wins given away on 4th down through Week 14: win probability lost vs the model's best call, summed over every graded call (1.00 = one win).

Fewest: Bowles (TB) 0.20, Brady (BUF) 0.23
Most: Minter (BAL) 0.61, Payton (DEN) 0.61

Min 30 calls. https://gradient-descent-eta.vercel.app/week/2026/14

<sub>265/280</sub>

## gutsiest.png

Gutsiest correct call of Week 14: Klint Kubiak went for it on 4th & 3 at LAC 15.

Only 33% of coaches go there. The model agreed, by 6.6 points of win probability over kicking the field goal. LV was stopped. Still the right call.

https://gradient-descent-eta.vercel.app/calculator?yl=15&togo=3&diff=-15&q=2&t=132&to=2&dto=0&spr=3&v=h&rk=1&oe=-0.038157&de=0.068953&in=1

<sub>254/280</sub>

## Thread: the worst call (attach worst-call.png to post 1)

**1/5**

Week 14's costliest 4th-down call: tied 19-19 with WAS with 1:53 left, DeMeco Ryans punted on 4th & 8 at WAS 43.

It cost HOU 5.4 points of win probability. Here's the math.

<sub>173/280</sub>

**2/5**

What HOU did. Punting: WAS starts at their own 10 on average, and HOU's win probability is 47.4%.

<sub>97/280</sub>

**3/5**

What the model wanted. Going for it: the model gives HOU a 40% chance to convert. Convert and HOU's win probability is 79%. Get stopped and it's 35%. Weighted together: 52.7%.

<sub>175/280</sub>

**4/5**

So going for it beats punting if HOU converts at least 28% of the time. The model puts it at 40%, so punting cost 5.4 points, the most of the 189 graded 4th downs in Week 14.

<sub>174/280</sub>

**5/5**

The model is trained on NFL play-by-play from 2006 to 2022 and runs in your browser. This link opens it on this exact situation, so you can move the ball and see where the call flips:

https://gradient-descent-eta.vercel.app/calculator?yl=43&togo=8&diff=0&q=4&t=113&to=3&dto=3&spr=3&v=a&oe=0.096192&de=0.022321

<sub>208/280</sub>
