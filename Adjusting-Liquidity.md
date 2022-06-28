# Adjusting Liquidity

Market liquidity is "the extent to which an asset can be bought or sold at the current market price, without impacting its value".

All markets, including prediction markets, require liquidity to function.

StrongGuess Prediction Markets use an Automated Market Maker (AMM) — called a "Log Market Scoring Rule" (LMSR) — to provide liquidity.

When a market is first created, you need to seed the AMM with some initial liquidity. This can be as low as 1¢, or as much as you want.

The more liquidity in a market, the more it can absorb people's bets, and the more they can earn from predicting correctly.

### At any time, the creator or anyone else can add more liquidity to a question.

1. Go to a particular question page and at the top, find where it says `seeded with $x`.
2. If you are logged in, but have not contributed any liquidity to this question, you should see a button `Add`.
3. If you have already contributed liquidity to this question, you should see a button `Adjust`. 
    - Then next to `Contributed so far: $x`, there should be a new button `Withdraw` that lets you switch between Withdraw & Add modes.
4. If you are not logged in, no button is shown.

### Adding Liquidity

You can add as much liquidity as you want, as long as you have balance in your account.

Adding liquidity automatically shifts a question's odds back closer to 50%.

If you want to add liquidity but keep the question at the same odds, you can first add the liquidity then buy `YES` or `NO` positions to shift it back. Note that this will require more money. The exact amount it requires depends on the current odds, current liquidity, and how much you are adding. One technique is to break it up into smaller successive amounts: only add a bit of liquidity, buy a position to shift it back, then repeat.

### Withdrawing Liquidity

If you have previously added liquidity to a question's AMM, you can remove some of the amount that you added.

Removing liquidity has the opposite effect from adding it, moving a question's odds more extreme to either 0% or 100%, depending on which side of the 50% line it was on.

All markets are bounded between 100% <> 0%. These limits can only be approached asymptotically, but never actually reached, which would require infinite money. Likewise, you can only withdraw liquidity that is still in the liquidity pool, to avoid a "divide by zero" problem.

This means that if a question is exactly 50% odds, you will be able to remove all the liquidity you added. But whenever someone buys a `YES` or `NO` position, they are taking out `YES` or `NO` tokens from the liquidity pool (and leaving more of the opposite tokens), and it's not possible to remove more liquidity than is currently available in the pool.

This table shows how much liquidity is still removable from a pool, given particular market odds.

| **Market Odds** | **Liquidity Remaining** |
| --------------- | ----------------------- |
| 6.7%            | 10%                     |
| 15.9%           | 25%                     |
| 29.3%           | 50%                     |
| 50%             | 100%                    |
| 71.7%           | 50%                     |
| 84.1%           | 25%                     |
| 93.3%           | 10%                     |

This comes from the basic LMSR odds formula: `odds = 1/2 ^ liquidity_remaining`, equivalently `liquidity_remaining = log_2(odds)`. Since removing liquidity requires removing both `YES` and `NO` tokens, it can never exceed 100%. It is always limited by whichever side is lower.

Even if not all the liquidity you want to remove is currently available, you can withdraw some, and more can still become available later. This is a reasonable expectation if people are actively looking at the market, since removing liquidity shifts the odds more extreme, so people can make outsized profit from restoring the odds back to the market's previous price.

### Tracking liquidity changes

Whenever someone adds or withdraws liquidity from a question, it appears in the question's transaction History list.
