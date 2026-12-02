# How I Play Market of Cards

*Read opponents, trade between valuations, manage inventory, and preserve private information.*

This guide is for people who already understand the [rules of Market of Cards](https://www.tradinginterview.com/courses/market-making/quizzes/market-of-cards-group-market-making-game/). It explains my approach through two games against bots: one with persistent opportunities to trade between players, and another where I make a quoting mistake, carry inventory, and use my private information to exploit the bots' pricing in the final round.

The objective is to **maximise P&L**. Most of the time, I focus on opponents' trading preferences and my inventory. I look for opportunities to buy from players quoting low and sell to players quoting high. When posting my own quotes, I use opponents' apparent valuations as reference points, aiming to attract trades on both sides without revealing my private information.

This approach draws on skills I developed through poker: **observe repeated behaviour**, **identify the incentives** behind it, and **adapt**.

## Contents

- [1. Settings and the constraint that creates opportunities](#1-settings-and-the-constraint-that-creates-opportunities)
- [2. Establish a starting value](#2-establish-a-starting-value)
- [3. Read opponents and manage information](#3-read-opponents-and-manage-information)
- [4. Place a quote that can attract both sides](#4-place-a-quote-that-can-attract-both-sides)
- [5. Game 1: persistent differences in valuations](#5-game-1-persistent-differences-in-valuations)
- [6. Game 2: a mistake, an adjustment, and a final short](#6-game-2-a-mistake-an-adjustment-and-a-final-short)
- [7. Final take away](#7-what-i-take-from-these-games)

## 1. Settings and the constraint that creates opportunities

The settings used here are:

| Setting | Value |
| --- | --- |
| Players | Four: me and three bots |
| Private cards | Two per player |
| Centre cards | Three, revealed progressively |
| Ace values | Red aces +140; black aces −140 |
| Quoting requirement | Mandatory two-sided quotes, with an exact spread of 20 |
| Trade sizes in these examples | One unit per execution (for simplification)|

Failing to quote incurs a penalty. Every player must therefore repeatedly expose a bid and an ask, linked by:

$$
\text{Ask}=\text{Bid}+20.
$$

Raise the ask to avoid selling cheaply, and the bid must rise too. Lower the bid to avoid buying more, and the ask must fall too. Players cannot simply withdraw one side or widen their spread when their inventory becomes uncomfortable.

This creates opportunities when players maintain different valuations. A low-valuation player may keep offering prices at which I can buy, while a high-valuation player may keep showing bids at which I can sell.

**Mandatory quoting guarantees another quote, not a profitable exit.** Previous trades, current inventory, new card reveals, and the number of turns remaining help me judge whether an exit is likely.

The same restriction creates risk. If I am short and want to buy back, someone may instead buy from my required ask, making me even shorter. I need to consider both possible fills whenever I quote.

## 2. Establish a starting value

Under these settings, the positive and negative values of J, Q, K, and A cancel across a full deck. The remaining value is:

$$
4\times10\times(2+3+\cdots+10)=2160.
$$

The unconditional expected value per card is:

$$
\mu=\frac{2160}{52}\approx41.54.
$$

Four players with two cards each, plus three centre cards, means eleven cards in play. Before seeing any cards:

$$
E[V]=11\times\frac{2160}{52}\approx456.92.
$$

That gives me a neutral opening reference around 457.

For a quick hand-adjusted estimate, I can use:

$$
\widehat V=H+C+U\mu,
$$

where **H** is my hand value, **C** is the sum of revealed centre cards, and **U** is the number of unseen cards in play. This approximation ignores the removal of known cards from the deck and any information conveyed by opponents' actions.

Just for reference, the exact card-only estimate with sampling without replacement is:

$$
E[V\mid\text{known cards}]=S+U\frac{2160-S}{52-k},
$$

where **S** is the sum of the **k** cards I can see. Neither formula incorporates opponents' quotes and trades.

During play, I usually keep the arithmetic simple. A newly revealed centre card changes the approximate estimate by its value minus 41.54. For example:

| Reveal | Approximate adjustment |
| --- | ---: |
| Red queen (+120) | +78.46 |
| Eight (+80) | +38.46 |
| Ten (+100) | +58.46 |
| Five (+50) | +8.46 |

*These are reference adjustments, not automatic instructions for where to quote.*

## 3. Read opponents and manage information

### Historical trades reveal willingness

Suppose A repeatedly sells at 200, 250 and 300 without buying, even when lower prices offer opportunities to buy back. This suggests A is deliberately taking a short position rather than trying to earn the spread. If the information remains unchanged, selling at 200 suggests A's valuation may be below 200.

**This is a hypothesis, not proof.** I look for repeated behaviour to judge whether A is likely to continue selling above that valuation. Similarly, repeated purchases at high prices help me identify potential buyers for inventory I purchase cheaply.

### Inventory helps interpret those trades

A short position alone does not establish that A is a directional trader; it could have accumulated through unwanted fills. But if A keeps choosing to sell and passes up opportunities to buy back, that strengthens my read.

As A's short position grows, reducing risk may become more important than building the position. If A starts buying back and playing safe, I need to **update my expectations**. I use inventory and trading history together, while watching for **new information or a change in behaviour**.

### Why quotes can reveal valuations

Suppose A values the total at 150 but quotes 290/310. If someone sells to A at 290, A buys something they believe is worth 150—an expected loss of 140 per unit under their own estimate.

Because A must quote both sides with an exact spread of 20, raising the ask also raises the bid. This gives A a reason to quote relatively low rather than risk buying at an expensive price. Combined with A's repeated selling, those quotes help me **anticipate future opportunities**, although inventory management may cause A to adjust.

### Why I do not always quote from my hand

My early quotes mainly reflect opponents' trading preferences and my inventory, rather than automatically following my hand-adjusted valuation.

Buying from A with the intention of reselling **does not directly reveal** whether my cards are strong or weak. This helps preserve my private information while I trade between opponents' valuations.

My hand still matters if I cannot trade out. In the final round, with fewer opportunities to close a position, I use it more directly to decide whether to finish long, short or flat.

## 4. Place a quote that can attract both sides

Suppose A appears willing to sell below 200, while B appears willing to buy above 250. A quote of 220/240 may attract a sale from A and a purchase from B.

If each trades one unit, I earn 20 and finish flat. I can also buy at one player's low ask and sell at another player's higher bid. Both market making and market taking contribute to the approach.

The question is not simply, "What is the average of their quotes?" It is:

> Who is likely to sell to my bid, who is likely to buy my ask, and what inventory will I have if only one side executes?

If I am already long, lowering both prices makes my ask more attractive to buyers and my bid less attractive to sellers. If I am short, raising both prices can encourage sellers and discourage buyers.

Those adjustments compete with opponents' valuations. A lower bid may still attract a low-valuation seller. That can be useful if my ask also attracts a high-valuation buyer.

**A completed buy and sale for equal quantities locks in their price difference. Until both execute, I carry inventory risk.**

## 5. Game 1: persistent differences in valuations

My starting hand is **3♣ and 4♦**, worth 70. The quick hand-adjusted estimate is about 444; the exact card-only estimate is 446.20. Both put the initial total in the mid-440s.

The screenshots display the newest activity at the top. **Read each round from bottom to top.** The walkthrough below follows chronological order. Within my own quote, the listed fills are shown in their displayed order; the round totals do not depend on which side filled first.

### Rounds one and two

![Game one trading history: rounds one and two](images/game-one-rounds-1-2.webp)

#### Round 1

1. **Bot 3 quotes 94/114. I buy at 114.** This is far below my starting reference. I expect other players may offer a higher bid, although I have not secured an exit yet.
2. **I quote 410/430.** I usually start a quote around neutral reference, however, Bot 3's low quote suggests negative private information, and I also want to limit inventory since I'm already long. I adjust my quote lower to manage risk, and both sides filled.
3. **Bot 1 quotes 526/546. I sell at 526.** I return to flat. Including my two-sided quote, the round earns 432.
4. **Bot 2 quotes 420/440. I pass** because the quote is close to my valuation. Bot 1 buys and Bot 3 sells. This further separates the apparent high buyer from the low seller.

The ending positions are Bot 1 **+3**, Bot 2 **0**, Bot 3 **−3**, and me **0**.

#### Round 2

The red queen is revealed, increasing the approximate estimate by 78.46.

1. **Bot 2 quotes 512/532. I pass and observe.** Bot 1 buys at 532 and Bot 3 sells at 512. The pattern continues.
2. **Bot 3 quotes 223/243. I buy at 243.** Bot 1's earlier high quote and purchases suggest a potential exit. Bot 2 has also just shown a much higher bid.
3. **I quote 490/510.** Since I am long, I quote below Bot 2's earlier market. Bot 1 buys at 510 and Bot 3 sells at 490. These fills earn 20 and leave me long one overall.
4. **Bot 1 quotes 616/636. I sell at 616.** I return to flat with another 393 in profit.

After two rounds, I have earned **825** with no remaining inventory.

### Rounds three and four

![Game one trading history: rounds three and four](images/game-one-rounds-3-4.webp)

#### Round 3

A six is revealed. The chronological sequence is:

1. **I quote 540/560.** Bot 1 buys at 560 and Bot 3 sells at 540. The two fills earn 20 and leave me flat.
2. **Bot 3 quotes 243/263. I buy at 263.** My position becomes +1.
3. **Bot 2 quotes 510/530. I sell at 510.** This completes a profitable round trip and returns me to flat.
4. **Bot 1 quotes 635/655. I sell at 635.** Bot 3 has consistently quoted much lower, so I expect an opportunity to buy back next round. Even if a red ace appears, applying the simple card-value adjustment to Bot 3's current ask puts it around 361—still well below my selling price. This leaves a substantial margin, provided Bot 3 continues quoting in a similar way.

That last trade matters: this round does **not** finish flat. It leaves settlement exposure and a need to consider buying back in the next round.

#### Round 4

A ten is revealed. I begin short one.

1. **Bot 1 quotes 729/749. I pass.** Bot 2 sells at 729.
2. **I quote 600/620.** Bot 1 buys at 620 and Bot 3 sells at 600. I earn another 20 across the fills and remain short one overall.
3. **Bot 3 quotes 312/332. I buy at 332.** I cover the short and return to flat.
4. **Bot 2 quotes 583/603. I pass.** Bot 1 buys and Bot 3 sells.

The complete record is:

| Round | My purchases | My sales | Net cash flow | Ending inventory |
| --- | --- | --- | ---: | ---: |
| 1 | 114, 410 | 430, 526 | +432 | 0 |
| 2 | 243, 490 | 510, 616 | +393 | 0 |
| 3 | 540, 263 | 560, 510, 635 | +902 | −1 |
| 4 | 600, 332 | 620 | −312 | 0 |
| **Total** | | | **+1,415** | **0** |

Cash flow is receipts from sales minus payments for purchases. It is not standalone profit while inventory remains open. Because I finish the game flat, the **1,415** total is independent of settlement.

The useful pattern is **persistent disagreement**: Bot 3 repeatedly offers low prices, while Bot 1 repeatedly buys high. My own quotes also attract both sides. Nevertheless, the short carried from round three to round four shows why I still need to track inventory rather than describe the entire game as risk-free.

## 6. Game 2: a mistake, an adjustment, and a final short

This game is less straightforward. My hand is **8♠ and J♣**, worth **−30**. I deliberately avoid moving my opening quote down to reflect that hand.

### Rounds one and two

![Game two trading history: rounds one and two](images/game-two-rounds-1-2.webp)

Again, read each round from bottom to top.

#### Round 1: open without signalling my hand

1. **I quote 450/470**, near the unconditional expected total. Bot 1 buys at 470 and Bot 2 sells at 450. I earn 20 and finish these fills flat.
2. **Bot 3 quotes 547/567. I sell at 547.** My position becomes −1.
3. **Bot 2 quotes 393/413. I buy at 413.** I cover the short, earning another 134.
4. **Bot 1 quotes 540/560. I pass.** Bot 3 buys at 560 and Bot 2 sells at 540.

I finish the round flat with **154** profit. Bots 1 and 3 appear willing to trade around higher prices, while Bot 2 quotes lower and repeatedly sells.

#### Round 2: copying a high quote is not enough

A red queen is revealed.

1. **Bot 1 quotes 632/652. I pass.** Bot 2 sells at 632.
2. **Bot 2 quotes 479/499. I buy at 499.** Bots 1 and 3 have already shown higher valuations, so I expect a chance to resell.
3. **Bot 3 quotes 629/649. I sell at 629.** I return to flat and complete a 130-point round trip.
4. **I quote 630/650. Bot 2 sells at 630.** No buyer offsets this purchase, so I finish long one.

Under time pressure, I copied the high quotes from Bots 1 and 3, hoping to attract both sides. But neither of their quotes had attracted offsetting purchases and sales in this round. That was a warning that copying them might also leave me with a one-sided fill.

If I could choose again, I would consider **550/570**. Bot 2's lower valuation could still make selling at 550 attractive, while the cheaper ask could encourage Bots 1 and 3 to buy. It would also reduce what I pay if only the bid fills.

The aim would be to attract **opposite sides from different players**, not to give everyone a price they dislike. A lower quote would not guarantee balanced execution, but it would account for the low seller as well as the high buyers.

### Rounds three and four

![Game two trading history: rounds three and four](images/game-two-rounds-3-4.webp)

#### Round 3: work down the inventory

An eight is revealed. This raises the approximate value by 38.46 and helps the long position I carried into the round. However, I am still uncertain where to quote because I did not find a two-sided execution in round two.

1. **Bot 2 quotes 491/511. I buy at 511.** I am now long two. This adds exposure, even though the price is below the higher quotes observed earlier.
2. **Bot 3 quotes 652/672. I sell at 652.** My position falls to +1.
3. **I quote 610/630.** Since I am long, I lower my quote from the previous round. Bot 1 buys at 630 and Bot 2 sells at 610. I earn 20 across these fills and remain long one overall.
4. **Bot 1 quotes 658/678. I sell at 658.** I return to flat.

This time, my quote attracts both sides. The round also demonstrates temporary accumulation: my inventory reaches +2 before I sell it down. The completed trades were profitable, but the exits were not secured when I bought.

#### Round 4: use my concealed information

A five is revealed. I begin flat.

1. **Bot 2 quotes 499/519. I buy at 519.** My position becomes +1.
2. **Bot 1 quotes 652/672. I sell at 652.** I return to flat, earning 133 on the round trip.
3. **I quote 620/640.** Bot 1 buys at 640 and Bot 2 sells at 620. These fills earn another 20 and leave me flat overall.
4. **Bot 3 quotes 674/694. I sell at 674.** I deliberately finish short one.

The final sale has a different purpose from a temporary resale trade. There are no later quotes to rely on: I am accepting settlement exposure because of my private information.

My hand is worth −30, compared with about +83.08 for two cards under the unconditional average. That is approximately **113 points below the baseline**.

Earlier, I mostly quoted around opponents' prices and traded between them. Those decisions did not directly express my weak hand. I believed the high quotes still overestimated the total, so I was willing to sell one unit into settlement. The 113-point comparison is a reference for my reasoning, not a claim that I knew opponents' exact estimates.

The final table value is **620**. The last sale at 674 therefore earns **54** on that unit.

### Complete result

| Round | My purchases | My sales | Net cash flow | Ending inventory |
| --- | --- | --- | ---: | ---: |
| 1 | 450, 413 | 470, 547 | +154 | 0 |
| 2 | 499, 630 | 629 | −500 | +1 |
| 3 | 511, 610 | 652, 630, 658 | +819 | 0 |
| 4 | 519, 620 | 652, 640, 674 | +827 | −1 |
| **Total** | | | **+1,300** | **−1** |

For any final inventory, the accounting is:


**Final P&L = Net cash flow + Final inventory × Settlement value**


Here:

$$
1300+(-1)\times620=680.
$$

![Game two final cards and inventories](images/game-two-final-table.webp)

![Game two final ranking: first place with P&L of 680](images/game-two-results.webp)

I finish first with **680**, followed by Bot 1 at **168**, Bot 3 at **−72**, and Bot 2 at **−776**.

## 7. What I take from these games

**Identify who is likely to trade against each side.** A quote near another player's price is not automatically a good market. The important question is whether it attracts buyers, sellers, or only one group.

**Treat inventory as part of every decision.** A matched buy and sale can lock in profit, but future execution is uncertain. Both examples include positions carried between turns or rounds.

**Use making and taking together.** My own quotes earn spreads; taking opponents' quotes helps me enter, exit, and transfer inventory between players with different valuations.

**Keep private information separate from automatic quoting.** Early in the game, my hand has relatively little influence on my quotes. Near settlement, it becomes more important when deciding whether to retain a position.

**Review decisions rather than just results.** Winning game two does not make the 630/650 quote a good choice. The one-sided fill is worth analysing because a better quote might have attracted both sides at a lower purchase price.

These examples show how I exploit observed bot behaviour. Against people, I would look for the same patterns while watching for changes in their valuations, inventory preferences, and responses to my strategy.

