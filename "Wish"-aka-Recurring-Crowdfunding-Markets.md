# Wish Market

## aka "Recurring Crowdfunding Market"

> _**Status:**_ Draft. Not implemented. Feedback appreciated.

If you wish for something to happen, you can use a Recurring Crowdfunding Market.

This lets you, and everyone else, contribute funds together to **_incentivize any event_**.

## Inputs

1. Event `description`: multiline string, 4 rows
2. Initial `contribution`: usd [1¢,)
3. Prediction `resolution`: days (1h, 90d)

You just created a Recurring Prediction Market.

## What is this good for?

1. **"I _wish_ someone would make X happen"**: add `Liquidity` usd.
2. **"I bet X _will_ happen"**: buy `YES` tokens with usd.

Both are pseudonymous.

## Resolving

At any time, the creator can `Resolve` the market, locking it.

**All YES tokens bought within the _resolution period_ pay out $1 each.**

- The resolution period is a continuously moving target.

**Expired YES purchases _automatically_ convert into additional liquidity.**

This way, the pot is always growing. Anyone can _attempt to claim_ it by betting that it will happen within the `resolution period`. But if the event doesn't happen, their prediction adds more to the pot.

## Reporting Abuse

Don't use this to wish harm on anyone. It will be removed and funds lost.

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
