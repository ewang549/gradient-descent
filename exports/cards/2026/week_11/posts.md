# 2026 Week 11: draft posts

Drafts for the cards in this folder. Every number comes from `exports/weekly/2026/week_11.json`; calculator links reproduce each call exactly. Character counts use X's rules (links count as 23).

## worst-call.png

The costliest 4th-down call of Week 11: Zac Taylor punted on 4th & 7 at CIN 43, up 1 on WAS with 8:38 left.

Going for it: 63.5% win probability. What CIN did: 59.0%. That's 4.5 points given away.

https://gradient-descent-eta.vercel.app/calculator?yl=57&togo=7&diff=1&q=4&t=518&to=3&dto=3&spr=6&v=a&oe=0.193159&de=0.035521

<sub>221/280</sub>

## top-3.png

The 3 costliest 4th-down calls of Week 11, in win-probability points lost:

1. Taylor (CIN) punt, 4th & 7 at CIN 43: -4.5
2. Quinn (WAS) FG, 4th & 1 at CIN 24: -3.6
3. Coen (JAX) FG, 4th & goal at NYG 8: -3.6

All three times, the model said go for it.

https://gradient-descent-eta.vercel.app/week/2026/11

<sub>277/280</sub>

## leaderboard.png

Wins given away on 4th down through Week 11: win probability lost vs the model's best call, summed over every graded call (1.00 = one win).

Fewest: LaFleur (GB) 0.13, Brady (BUF) 0.14
Most: Minter (BAL) 0.53, Payton (DEN) 0.47

Min 30 calls. https://gradient-descent-eta.vercel.app/week/2026/11

<sub>266/280</sub>

## gutsiest.png

Gutsiest correct call of Week 11: Brian Schottenheimer went for it on 4th & 2 at TEN 4, scoreless vs TEN in the 1st quarter.

Only 45% of coaches go there. The model agreed, by 4.3 points of win probability over kicking the field goal. DAL converted.

https://gradient-descent-eta.vercel.app/calculator?yl=4&togo=2&diff=0&q=1&t=571&to=3&dto=3&spr=7.5&v=h&oe=0.100753&de=0.075369&in=1

<sub>275/280</sub>

## Thread: the worst call (attach worst-call.png to post 1)

**1/5**

Week 11's costliest 4th-down call: up 1 on WAS with 8:38 left, Zac Taylor punted on 4th & 7 at CIN 43.

It cost CIN 4.5 points of win probability. Here's the math.

<sub>163/280</sub>

**2/5**

What CIN did. Punting: WAS starts at their own 16 on average, and CIN's win probability is 59.0%.

<sub>97/280</sub>

**3/5**

What the model wanted. Going for it: the model gives CIN a 49% chance to convert. Convert and CIN's win probability is 78%. Get stopped and it's 49%. Weighted together: 63.5%.

<sub>175/280</sub>

**4/5**

So going for it beats punting if CIN converts at least 34% of the time. The model puts it at 49%, so punting cost 4.5 points, the most of the 172 graded 4th downs in Week 11.

<sub>174/280</sub>

**5/5**

The model is trained on NFL play-by-play from 2006 to 2022 and runs in your browser. This link opens it on this exact situation, so you can move the ball and see where the call flips:

https://gradient-descent-eta.vercel.app/calculator?yl=57&togo=7&diff=1&q=4&t=518&to=3&dto=3&spr=6&v=a&oe=0.193159&de=0.035521

<sub>208/280</sub>
