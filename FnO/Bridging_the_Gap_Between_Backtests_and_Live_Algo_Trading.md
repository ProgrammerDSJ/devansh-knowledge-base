# Bridging the Gap Between Backtests and Live Algo Trading

## Source
- **Title:** 7 Trading Strategies That DON'T WORK
- **Type:** YouTube Video (AlgoTest Educational Content)
- **Source ID:** db920ba8-464c-4500-993d-226dfaf7e5b4

---

## Executive Summary

This document analyzes the critical differences between backtested and live trading results in algorithmic options trading. The source material identifies seven common mistakes that cause live trades to underperform backtest reports, along with practical solutions for each issue.

**Key Insight:** Live and backtested results will never match 100%, but traders can minimize the gap by understanding these common pitfalls.

---

## The 7 Critical Mistakes

### 1. Deep ITM Strikes

**The Problem:**
- Deep In-The-Money (ITM) strikes have wide bid-ask spreads
- **Bid-Ask Spread:** The difference between the highest price a buyer is willing to pay (bid) and the lowest price a seller is willing to accept (ask)
- Low liquidity in deep ITM contracts means not enough market participants are trading them

**Why Backtests Look Better:**
- Backtests assume execution at the best available price
- In reality, wide spreads cause significant slippage in live markets
- The theoretical profitability shown in backtests becomes unrealistic

**Solution:**
- **Avoid trading deep ITM strikes**
- Focus on strikes with better liquidity and tighter spreads

---

### 2. Small Stop-Loss and Targets

**The Problem:**
- Tight stop-losses (1%, 2%, or 2-3 points) often fail in live markets
- AlgoTest uses 1-minute OHLC data for backtesting
- Within a single 1-minute candle, price can hit stop-loss and recover, but the backtest may not capture this

**Example Scenario:**
1. Entry occurs at 15 seconds into a 1-minute candle
2. Price hits stop-loss level within the same minute
3. Candle closes above stop-loss price
4. **Backtest result:** Entry recorded, no exit
5. **Live result:** Stop-loss triggered, position exited

**Solution:**
- Use wider stop-losses that aren't triggered within a single minute
- **Minimum recommendation:** 15% stop-loss

---

### 3. Small Momentum Thresholds

**The Problem:**
- Simple momentum feature captures trends but has limitations
- Tight entry conditions (1%, 2%, 3%) create multiple conflicting signals
- Market moves quickly, triggering multiple entry conditions simultaneously

**Impact:**
- Entry prices become unpredictable
- Too many entry signals generated
- Strategy behavior becomes erratic

**Solution:**
- Use **at least 10% simple momentum** when using option prices
- Higher thresholds filter out noise and provide cleaner signals

---

### 4. Aggressive Trailing Stop Losses

**The Problem:**
- Trailing Stop Loss (TSL) is useful for protecting profits
- Aggressive settings (e.g., 1:1 TSL with 10% stop-loss) get hit too quickly
- In live markets, normal volatility triggers premature exits

**Example:**
- 1:1 TSL ratio with 10% stop-loss
- Market moves 10%, TSL triggers immediately
- Missed potential larger moves

**Solution:**
- **Rule of thumb:** Avoid TSLs where the first value is greater than the second
- Use more conservative trailing parameters

---

### 5. Too Many Re-entries

**The Problem:**
- Multiple re-entries compound slippage
- Every live entry faces some slippage
- Backtests assume ideal entry prices
- **Reality:** Slippage accumulates with each re-entry

**Impact:**
- Backtest shows smooth P&L curve
- Live trading shows degraded performance
- Gap between expected and actual returns widens

**Solution:**
- **Cap re-entries to 3-4 maximum**
- Fewer entries = less accumulated slippage

---

### 6. Tight Data Points (Overall Targets/Stops)

**The Problem:**
- Small absolute targets/stops (e.g., Rs. 100) are impractical
- Options have large lot sizes
- **Example:** Nifty options (lot size: 25 contracts)
  - Rs. 100 target = 4 points (25 × 4 = 100)
  - Only a 4-point move hits target or stop
  - Normal market noise triggers exits

**Why It Fails:**
- Creates excessive variance between live and backtested P&L
- Strategies become overly sensitive to minor price movements

**Solution:**
- Use **higher overall targets and stop-losses**
- Account for lot size when setting absolute values

---

### 7. Candle Close Execution

**The Problem:**
- AlgoTest offers two execution methods
- Candle close execution mirrors backtest methodology
- Can create discrepancies in fast-moving markets

**Note:** See AlgoTest's dedicated video on Candle Close feature (linked in source description)

---

## Additional Best Practices

### Slippage Assumptions
- **Recommended:** 0.5% to 1% slippage in backtests
- Accounts for the difference between theoretical and actual execution prices

### Execution Settings
- Use correct execution settings for your strategy type
- Different strategies require different execution parameters

### Reality Check
- Backtests assume **ideal prices** - this never happens in live markets
- Always account for slippage in strategy design

### Avoid Curve Fitting
- **Problem:** Over-optimized strategies look great in backtests but fail live
- **Solution:** Use AlgoTest's validation features:
  - In-sample/Out-sample testing
  - Monte Carlo drawdown simulation

---

## Key Formulas & Calculations

### Bid-Ask Spread Impact
```
Slippage = Ask Price - Bid Price
Effective Entry = Mid-price + (Spread/2)
```

### Lot Size Impact on Points
```
Points per Rupee = 1 / Lot Size
Required Move = Target Amount / Lot Size

Example (Nifty, Lot Size 25):
Rs. 100 Target = 100 / 25 = 4 points
```

### Re-entry Slippage Accumulation
```
Total Slippage = Number of Re-entries × Average Slippage per Entry
Net P&L = Gross P&L - Total Slippage
```

---

## Quick Reference: Do's and Don'ts

| Mistake | Don't | Do |
|---------|-------|-----|
| Strike Selection | Deep ITM strikes | Liquid ATM/OTM strikes |
| Stop-Loss | < 15% | ≥ 15% |
| Momentum | < 10% | ≥ 10% |
| Trailing SL | Aggressive (1:1 with tight stops) | Conservative ratios |
| Re-entries | Unlimited | Max 3-4 |
| Data Points | Tight absolute values | Wide, lot-size-adjusted values |

---

## Conclusion

Successful algo trading requires understanding that backtests are idealized scenarios. The seven mistakes outlined above represent the most common gaps between theory and practice. By implementing the recommended solutions—wider stops, appropriate momentum thresholds, limited re-entries, and realistic slippage assumptions—traders can significantly improve the correlation between backtested and live trading performance.

**Remember:** No strategy will perform exactly as backtested, but proper design can minimize the gap and lead to more predictable live results.

---

*Document generated from NotebookLM source: "7 Trading Strategies That DON'T WORK"*
*Date: March 12, 2026*
