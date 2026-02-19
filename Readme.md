## BlockChain / DLT Bug Fixes
This repository documents research on critical bug fixes identified on various blockchains and DLT's, highlighting how these vulnerabilities were exploited, their impact on projects, and the subsequent fixes implemented. The goal is to provide insights into common pitfalls, remediation strategies, and lessons learned from real-world blockchain bugs

## 1. Injective Core - TWAP
The vulnerability was in the TWAP (Time-Weighted Average Price) calculation for expiry futures markets at settlement time. The calculation was incorrect for markets with oracle quote assets different than USD.

The Injective core calculates the price based on TWAP for orders , the vulnerability was in this logic the price is calcualted as the `cummulativeprice` gets the price from the oracle in the same block.
cumulativePrice here is the oracle’s cumulative price value (price integrated over time), so the code is trying to derive a TWAP over a fixed window by taking a difference of cumulatives and dividing by the time window.
```go
// Line 114 (old code)
cumulativePrice, err := k.GetDerivativeMarketCumulativePrice(ctx, 
    market.OracleBase, market.OracleQuote, market.OracleType)

// Line 122-124 (old code)
// if the market has just elapsed the TWAP start window, record the starting priceCumulative
if marketInfo.IsStartingMaturation(blockTime) {
    marketInfo.ExpirationTwapStartPriceCumulative = *cumulativePrice
    maturingMarketInfos = append(maturingMarketInfos, marketInfo)
}

// Line 144 (old code) - THE CRITICAL BUG
twapPrice := cumulativePrice.Sub(marketInfo.ExpirationTwapStartPriceCumulative).Quo(math.LegacyNewDec(twapWindow)) explain
```
The TWAP denominator uses the block.timestamp instead of the oracle timestamps , Originally oracle updates the price when the new prices are pushed into the block the oracle is a bit slower than the original chain time.
The Injective chain uses the chain's time stamp to calculate the difference between timestamps this is wrong since TWAPS are supposed to use same time latency during the whole price calculation.
The bug is that the denominator assumes the time difference is exactly twapWindow, but the numerator is computed using the actual timestamps of oracle updates and the current block, which may not align perfectly with that window.

In particular:

`ExpirationTwapStartPriceCumulative` is set once when `IsStartingMaturation(blockTime)` flips true. This is a boolean condition `(e.g., blockTime == expiration - twapWindow)`, but blocks rarely land at the exact second, and oracle cumulative timestamps are also discrete.

Later, when line 144 runs, `cumulativePrice` corresponds to some actual `blockTime_now` that is typically > `expiration - twapWindow + twapWindow (or even <)`, so the true elapsed time is 

`Tnow"− "Tstart_actual`, not exactly `twapWindow`.

Because the code divides by a fixed `twapWindow` instead of the actual elapsed time between the two cumulative samples, the computed TWAP is biased:

If the real elapsed `time > twapWindow`, the TWAP is too small (underestimates the average price).
If the real elapsed `time < twapWindow`, the TWAP is too large (overestimates the average price).

This turns what should be an accurate TWAP into a “scaled” price that depends on timing drift between:
when the start cumulative was captured (first time IsStartingMaturation became true), and
when the end cumulative is read.

## 2.Injective Core -  Order Expiration Block Validation (CEI)
This validation of the check was located AFTER the balance changes had already been made to the user's account. This meant tha

**TL;DR**

This validation of the check was located AFTER the balance changes had already been made to the user's account. This meant the system would deduct funds from the user's balance only afterwards would it check if the order had expired ,if the order was expired, it would return an error, but the balance had already been modified This compromised financial integrity as balance changes occurred before validation
```go
if order.ExpirationBlock != 0 && order.ExpirationBlock <= ctx.BlockHeight() {
    return orderHash, types.ErrInvalidExpirationBlock.Wrap("expiration block must be higher than current block")
}
```

​
