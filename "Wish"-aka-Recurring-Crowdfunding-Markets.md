> _**Status:**_ Draft. Not implemented. Feedback appreciated.

## Summary

If you wish for something to happen, you can use a Recurring Crowdfunding Market.

This lets you, and everyone else, contribute funds together to **_incentivize any event_**.

## Background

With a standard binary prediction market, you can ask "Will X happen by Y date?" and subsidize it by adding liquidity.

This creates an incentive for people to first purchase YES and then personally make X happen.

This works ok, but has a number of shortcomings:

1\) Anyone can also buy NO, which gives them an incentive to _prevent_ X from happening.

2\) **If X doesn't happen by Y date, what's the subsidizer to do?**

They still want it to happen...

They _could_ create a new market, with a new Y chosen even further out.

For example, if the original market set Y to 7 days out, market2 could set y2 another 7 days out (14 from the original).

Market3's y3 could be 21 days, and so on.

That could work, albeit a bit annoying to do manually.

**But what about the subsidy...?** Does it need to be re-contributed every time?

## Solution

Ideally, all the liquidity from market 1 would roll over into market 2, then 3, and so on.

In other words, when the creator made the initial market, let's say they were happy to provide a $100 subsidy.

Ideally, that same $100 is still available for market 2 & 3 and so on, without them needing to pay an additional $100 each week.

This becomes a growing pot of money, which anyone can add into ("I also wish X would happen").

And then anyone else can say "I bet YES will happen in the next Y period", where Y is set by the liquidity providers.

Significantly, **there's not a `Buy NO` function available**. People only make money if/when the event happens, not when it doesn't happen.

And if someone bets `YES`, but the event doesn't happen within the interval, their USD used to buy YES can automatically convert into additional liquidity, to further grow the pot for future predictors to win.

This mechanism lets anyone put in funds if they want something to happen, and anyone earn profit by correctly predicting that it's soon to be fulfilled. All pseudonymously.

## Reporting Abuse

Don't use this to wish harm on anyone. It will be removed and funds lost.

## Inputs

1. Event `description`: multiline string, 4 rows
2. Initial `contribution`: usd [1¢,)
3. Fulfillment `resolution`: days (1h, 90d)

You just created a Recurring Prediction Market.

## Functions

1. **"I _wish_ someone would make X happen"**: add `Liquidity` usd.
2. **"I bet X _will_ happen"**: buy `YES` tokens with usd.

Both are pseudonymous.

## Fulfillment

At any time, the creator can mark the market `Fulfilled`, locking it.

**All YES tokens bought within the current _fulfillment period_ pay out $1 each.**

- The fulfillment period is a continuously moving target:  
  `now() - resolution`

**Expired YES purchases _automatically_ convert into additional liquidity.**

This way, the pot is always growing. Anyone can _attempt to claim_ it by betting that it will be fulfilled within the current fulfillment period. If it's not, their prediction adds more to the pot.

## Math Details

### 1. Adding `Liquidity` ("I wish")

- var `lmsr_y` = 0 -- maximum possible profit
- func `add_liquidity`( `usd` ) =>

  - `lmsr_y` += `usd`

Liquidity can be _withdrawn_ (up to `lmsr_y` remaining). Not if converted from YES, which is locked in.

### 2. Buying `YES` ("I bet it will")

Spend USD to create Y$ & N\$, adding the N$ to the pool, and taking as many Y$ as possible to keep the summed odds to 100%.

The price of `YES` tokens goes up via LMSR math.

**_Example:_**

- H1 creates market w/ $3 -> (liq: 3, lmsr_y: 3, lmsr_n: 3)
- H2 adds another $1 -> (liq: 4, lmsr_y: 4, lmsr_n: 4)
- H3 buys `YES` w/ $1 -> (liq: 4, lmsr_y: \_\_, lmsr_n: 5)
  1. calculate `new_no_prob`:
     1. (1/2) ^ (`lmsr_n` / `liq`)
     2. (1/2) ^ (5 / 4)
     3. ~= 0.42
  2. calculate `new_yes_prob`: 1 - `new_no_prob` = 1 - 0.42 ~= 0.58
  3. calculate new `lmsr_y`:
     1. `new_yes_prob` = (1/2) ^ (`lmsr_y` / `liq`)
     2. 0.58 = (1/2) ^ (x / 4)
     3. x / 4 = log(0.58) / log(1/2)
     4. x = ( log(0.58) / log(1/2) ) \* 4
     5. ~= 3.14
  4. calculate `acquired`:
     1. `prev_lmsr_y` - `new_lmsr_y` + `usd`
     2. 4 - 3.14 + 1
     3. ~= 1.86
  5. calculate `profit` if right:
     1. `acquired` - `usd`
     2. 1.86 - 1
     3. ~= 0.86
  6. New state: (liq: 4, lmsr_y: 3.14, lmsr_n: 5)

### **_Derived BUY formula:_**

How much $Y someone acquires is a function of:

1. Current `liquidity`
2. Previous lmsr `y` & `n` states
3. `USD` spent

`acquired` = `prev_lmsr_y` - `new_lmsr_y` + `usd`

1. `new_lmsr_y` = ( `new_yes_prob` / log(1/2) ) \* `liq`
2. `new_yes_prob` = 1 - `new_no_prob`
3. `new_no_prob` = (1/2) ^ (`new_lmsr_n` / `liq`)
4. `new_lmsr_n` = `prev_lmsr_n` + `usd`

**_Reduced:_**

```js
function acquired(liq, prev_lmsr_y, prev_lmsr_n, usd) =>
  prev_lmsr_y - ((1 - ((1 / 2) ^ ((prev_lmsr_n + usd) / liq))) / log(1 / 2)) * liq + usd

// equivalently:

function acquired(liq, prev_lmsr_y, prev_lmsr_n, usd) =>
  prev_lmsr_y -
    (
      (
        1 - (
          (1 / 2) ^ (
            (
              prev_lmsr_n + usd
            ) / liq
          )
        )
      ) / log(1 / 2)
    ) * liq
  + usd
```

## Current State

When looking at a market, I want to know:

1. How much `Y$` (profit) is currently available to buy?
2. What % of the liquidity is currently bought up by `YES` bets?
3. How long has the market been going?
4. What is the history of `Liquidity` additions & `YES` purchases?
