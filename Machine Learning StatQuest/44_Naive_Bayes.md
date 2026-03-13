# Naive Bayes, Clearly Explained!!!

## Source Information
- **Title:** Naive Bayes, Clearly Explained!!!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Classification, Probabilities, Bayes Theorem

---

## Overview

**Naive Bayes** is a blazing fast probability-based classification metric. It uses the fundamental laws of probability to predict outcomes. It is famous for being incredibly effective at classifying text documents (like Spam vs Non-Spam emails).

---

## 1. The Core Idea

Imagine you run an inbox, and you have training data of 100 emails:
- 30 are designated **Spam**.
- 70 are designated **Normal**.

A new email arrives. The text contains the words: *"Dear Friend, please send money"*

### The Naive Bayes workflow:
1. What is the probability that this combination of words appears in a **Normal** email?
2. What is the probability that this combination of words appears in a **Spam** email?
3. Whichever probability score is higher wins the classification!

---

## 2. Calculating the Scores (The Math)

To calculate the probability that the new message is Spam, we calculate the individual probabilities of every single word occurring in the Spam folder!

**1. The Base Rate (Prior Probability):**
Before even looking at the words, we know 30% of all emails are Spam.
`Base_Score = 0.30`

**2. The Word Probabilities:**
We look at our training data Spam folder:
- Out of all words in the Spam folder, the word "Dear" appears 5% of the time. (0.05)
- "Friend" appears 10% of the time. (0.10)
- "send" appears 20% of the time. (0.20)
- "money" appears 50% of the time. (0.50)

**3. Multiply them all together!**
`Total Spam Score = 0.30 * 0.05 * 0.10 * 0.20 * 0.50`
`Spam Score = 0.00015`

We repeat the exact same math, but counting the words inside the **Normal** folder. Let's say:
`Total Normal Score = 0.0000002`

Because the Spam Score is larger than the Normal Score, we proudly classify the message as **Spam!**

---

## 3. Why is it called "Naive"?

To get the final score, we assumed we could just multiply the probabilities of the separate words together (`Prob(send) * Prob(money)`). 

In statistics, you are only allowed to multiply probabilities like that if the variables are **100% Mathematically Independent**. 
- A coin flip is independent of a dice roll.
- But the word "send" and the word "money" are heavily correlated in human language! 

Naive Bayes completely ignores the complex grammatical dependence between the words. It **navïely assumes every single word is totally independent**. 
Even though this assumption is flagrantly incorrect, the algorithm miraculously works incredibly well in the real world anyway!

```mermaid
graph TD
    A[New Email: 'send money'] --> B{Calculate Scores}
    B --> C[Spam Score: Prior * P(send|Spam) * P(money|Spam)]
    B --> D[Normal Score: Prior * P(send|Normal) * P(money|Normal)]
    C --> E{Compare}
    D --> E
    E --> F[Higher Score wins!]
```

---

## 4. The Zero-Frequency Problem (Laplace Smoothing)

What happens if the new email contains the word "StatQuest", but the word "StatQuest" has NEVER appeared in your Training Data Spam folder?
- `P(StatQuest | Spam) = 0`
- `Total Spam Score = 0.30 * 0.50 * 0.20 * 0 = 0!` 

A single unseen word completely nukes the entire math equation to 0, ruining the spam filter.

### The Fix: Alpha (Laplace Smoothing)
We simply add a tiny imaginary count of `alpha=1` to every single word in existence when calculating the fractions. This ensures that no probability is ever exactly 0, allowing the algorithm to smoothly ignore rare words!

---

## Summary
- **Naive Bayes** multiplies probabilities together to get a final Classification Score.
- It is "Naive" because it incorrectly assumes all variables (like words in a sentence) are independent.
- It uses **Laplace Smoothing (alpha)** to ensure a 0% probability word doesn't wipe out the multiplication equation.
