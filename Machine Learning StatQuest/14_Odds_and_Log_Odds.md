# Odds and Log(Odds), Clearly Explained!!!

## Source Information
- **Title:** Odds and Log(Odds), Clearly Explained!!!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Probability, Odds, Log(Odds)

---

## Overview

Odds and Log(Odds) are the fundamental building blocks of Logistic Regression. People often confuse them with "Probability", but they are mathematically different.

---

## 1. Probability vs. Odds

Let's say we play 10 games of a sport. We win 8 games and lose 2.

### Probability
- **Formula:** `Wins / Total Games`
- **Calculation:** 8 / 10 = **0.8 (or 80%)**
- **Meaning:** Out of ALL games, what fraction did we win?

### Odds
- **Formula:** `Wins / Losses`
- **Calculation:** 8 / 2 = **4 (or 4 to 1)**
- **Meaning:** For every 1 game we lost, we won 4.

> [!CAUTION]
> Do not mix these up! Probability denominator is the TOTAL. Odds denominator is the OPPOSING OUTCOME.

---

## 2. The Problem with Odds (Asymmetry)

Let's look at odds for Winning vs Losing:
- If you **Win more than you lose** (e.g., win 5, lose 1):
  - Odds = 5/1 = **5**
  - Range for winning more: `1 to Infinity` 📈

- If you **Lose more than you win** (e.g., win 1, lose 5):
  - Odds = 1/5 = **0.2**
  - Range for losing more: `0 to 1` 📉

### Why is this bad?
The scale is totally skewed! "Winning a lot" stretches out to infinity. "Losing a lot" gets squished into a tiny fraction between 0 and 1. This asymmetry makes it mathematically annoying to compare opposite scenarios.

---

## 3. The Solution: Log(Odds)

To fix the asymmetry, we take the natural log (ln) of the odds.

### Mathematical Magic:
- `Odds of 5/1 = 5` → `Log(5) = 1.61`
- `Odds of 1/5 = 0.2` → `Log(0.2) = -1.61`

They are now perfectly symmetrical around 0!

```mermaid
pie title "Log(Odds) Symmetry"
    "Winning (Positive values: 0 to Infinity)" : 50
    "Losing (Negative values: 0 to -Infinity)" : 50
```

- When the odds are exactly 1 to 1 (50/50 chance), `Log(1) = 0`.
- Winning more = **Positive Log(Odds)**
- Losing more = **Negative Log(Odds)**

---

## 4. Converting Back and Forth

Because Log(Odds) is symmetrical, it's what algorithms (like Logistic Regression) actually use under the hood. 

Once the computer finishes calculating the Log(Odds), we can easily convert it back into a Probability so humans can understand it.

**Formulas for Conversion:**
1. Probability from Odds = `Odds / (Odds + 1)`
2. Convert Log(Odds) to Odds = `e^(Log(Odds))` (Take the exponent!)

`Probability = e^(Log(Odds)) / (1 + e^(Log(Odds)))`

*(This formula is the famous **Sigmoid Function** used in logistic regression and neural networks!)*

---

## Summary
1. **Probability:** Wins / Total (Range: 0 to 1)
2. **Odds:** Wins / Losses (Range: 0 to Infinity, heavily skewed)
3. **Log(Odds):** ln(Odds) (Range: -Infinity to +Infinity, perfectly symmetrical)
4. We need Log(Odds) so the math treats wins and losses symmetrically!
