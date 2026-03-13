# Bridging the Gap Between Backtests and Live Algo Trading

## Source Information
- **Source Title**: 7 Trading Strategies That DON'T WORK
- **Source Type**: YouTube Video (AlgoTest Official Channel)
- **Notebook**: Bridging the Gap Between Backtests and Live Algo Trading
- **Date Analyzed**: March 12, 2026

---

## Executive Summary

This document analyzes the critical differences between backtested results and live trading performance in algorithmic options trading. The source material identifies **seven common mistakes** that traders make when building and executing strategies, along with practical solutions for each.

> **Key Insight**: Live and backtested results will **never match 100%**, but profitability can be maximized by understanding and mitigating the sources of divergence.

---

## The 7 Critical Mistakes in Algo Trading

### 1. Trading Deep ITM (In-The-Money) Strikes

**The Problem:**
- Deep ITM strikes have wide bid-ask spreads
- Low liquidity means not enough market participants trading these contracts
- Backtests assume best execution prices, which is unrealistic for illiquid contracts
- Live trades experience heavy slippage

**Technical Explanation:**
The bid-ask spread represents the difference between:
- **Bid**: Highest price buyers are willing to pay
- **Ask**: Lowest price sellers are willing to accept

Deep ITM options typically have wider spreads due to:
- Lower trading volume
- Higher intrinsic value
- Less retail interest

**Solution:**
Avoid trading deep ITM strikes. Focus on ATM (At-The-Money) or slightly OTM (Out-of-The-Money) options where liquidity is higher.

---

### 2. Using Small Stop-Losses and Targets

**The Problem:**
- Tight stop-losses (1%, 2%, or 2-3 points) often fail in live markets
- AlgoTest uses 1-minute OHLC data for backtesting
- Intra-candle price movements can trigger stops that wouldn't show in backtests

**Example Scenario:**
1. Entry occurs at 15-second mark of a 1-minute candle
2. Price hits stop-loss within the same minute
3. Candle closes ABOVE stop-loss
4. **Backtest**: Shows entry taken, no stop hit
5. **Live Trade**: Stop-loss triggered, position closed at loss

**Solution:**
- Use wider stop-losses that aren't hit within a single minute
- **Recommended Minimum**: 15% stop-loss
- Account for intra-candle volatility

---

### 3. Small Simple Momentum Parameters

**The Problem:**
- Simple momentum feature captures trend movements
- Tight entry conditions (1%, 2%, 3%) cause:
  - Missed entries due to rapid price movement
  - Multiple entry signals in short timeframes
  - Poor entry prices

**Market Reality:**
By the time one entry is processed, the market may have already moved a similar amount, triggering another entry condition.

**Solution:**
- Use **minimum 10% simple momentum** when using option prices
- This allows sufficient price movement to generate quality entry signals

---

### 4. Aggressive Trailing Stop Losses (TSL)

**The Problem:**
- Trailing stop-losses protect profits but aggressive settings fail
- Example: 1:1 TSL with 10% stop-loss
- Market noise can trigger stops within minutes of entry

**Rule of Thumb:**
> Avoid using TSLs where the first value is **greater than** the second value

**Recommended Approach:**
- Use conservative trailing parameters
- Allow room for normal market fluctuations
- Consider 1:2 or 1:3 ratios instead of 1:1

---

### 5. Too Many Re-Entries

**The Problem:**
- Multiple re-entries compound slippage
- Every entry faces some slippage in live markets
- Backtests assume ideal execution prices

**The Math:**
```
Entry 1: ₹100 + ₹0.50 slippage = ₹100.50
Entry 2: ₹102 + ₹0.50 slippage = ₹102.50
Entry 3: ₹104 + ₹0.50 slippage = ₹104.50
Entry 4: ₹106 + ₹0.50 slippage = ₹106.50
Total Slippage: ₹2.00 (4 entries)
```

**Solution:**
- **Cap re-entries to 3-4 maximum**
- Consider the cumulative effect of slippage on P&L

---

### 6. Tight Data Points for Targets/Stop-Losses

**The Problem:**
- Small absolute targets (₹100) are impractical for index options
- Example: ₹100 target on NIFTY options = only 4 points
- NIFTY options have lot size of 25 contracts

**Calculation:**
```
Target = ₹100
NIFTY Lot Size = 25
Points Needed = ₹100 ÷ 25 = 4 points
```

**Implications:**
- 4-point moves are common and noisy
- Results in frequent stop-outs
- High variance between live and backtested P&L

**Solution:**
- Use higher targets and overall stop-losses
- Consider percentage-based stops instead of absolute values
- Account for lot size in calculations

---

### 7. Candle Close Execution Misunderstanding

**Concept:**
- AlgoTest offers "Candle Close" execution mode
- Similar to backtest methodology
- Execution happens at candle close prices

**Important Note:**
This feature requires deeper understanding. Refer to dedicated videos on:
- Candle close execution mechanics
- When to use it vs. immediate execution

---

## Additional Best Practices

### 1. Account for Slippage in Backtests
- **Recommended Range**: 0.5% to 1%
- This is a good starting point for realistic expectations

### 2. Use Correct Execution Settings
- Match execution parameters to strategy type
- Refer to platform-specific documentation

### 3. Understanding Backtest Assumptions
> "The backtest assumes you get the most ideal prices for your strategy every single time. We traders know that is sadly not the reality."

- Slippage always exists in live markets
- Must be accounted for in both backtesting and live trading

### 4. Avoid Curve Fitting and Over-Optimization

**Tools to Use:**
- **In-Sample/Out-of-Sample Testing**: Validate on unseen data
- **Monte Carlo Drawdown Simulator**: Stress test strategies
- **Walk-Forward Analysis**: Test across multiple time periods

**Warning Signs:**
- Perfect equity curves in backtests
- Too many optimization parameters
- Strategies that only work on specific date ranges

---

## Key Takeaways for Strategy Development

### Backtesting Phase:
1. Add realistic slippage assumptions (0.5-1%)
2. Test with conservative stop-loss settings
3. Validate with out-of-sample data
4. Run Monte Carlo simulations

### Live Trading Phase:
1. Start with paper trading
2. Monitor slippage vs. backtest assumptions
3. Adjust position sizing based on live performance
4. Keep re-entries to maximum 3-4

### Execution Settings:
1. Avoid deep ITM strikes
2. Use minimum 10% momentum parameters
3. Set stop-losses at 15% minimum
4. Use conservative trailing stops (avoid 1:1 ratios)

---

## Platform-Specific Considerations (AlgoTest)

| Feature | Backtest Behavior | Live Market Reality |
|---------|------------------|---------------------|
| Price Execution | Assumes best price | Slippage occurs |
| 1-Minute OHLC | Shows candle close | Intra-candle movements hidden |
| Stop-Loss Trigger | Candle close based | Real-time price based |
| Entry Timing | Ideal execution | Delayed by milliseconds |

---

## Conclusion

Successfully bridging the gap between backtests and live trading requires:
1. **Realistic expectations** - 100% match is impossible
2. **Proper risk management** - Wider stops, fewer re-entries
3. **Liquidity awareness** - Avoid illiquid strikes
4. **Slippage accounting** - Factor in 0.5-1% per trade
5. **Robust validation** - Use multiple testing methodologies

The goal is not perfection but **consistency** and **risk-adjusted profitability**.

---

## Related Resources

- AlgoTest Candle Close Execution Video
- Execution Settings Explained Video
- Monte Carlo Simulation Guide
- In-Sample/Out-of-Sample Testing Tutorial

---

*Notes compiled from: "7 Trading Strategies That DON'T WORK" - AlgoTest Official Channel*
