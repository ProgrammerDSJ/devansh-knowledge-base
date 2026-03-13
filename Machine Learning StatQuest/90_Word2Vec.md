# Word2Vec, Clearly Explained!

## Source Information
- **Title:** Word2Vec, Clearly Explained!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Skip-Gram, Deep Learning Embeddings, Context Windows

---

## Overview

The previous video stated that Embeddings are randomly generated 300-Dimensional coordinate planes that magically drag related words together geographically.

But HOW do they know which words are related? A Neural Network calculates the coordinates! The most famous algorithm for doing this is **Word2Vec**!

---

## 1. The Core Philosophy (Context Analysis)

"You shall know a word by the company it keeps." - John Rupert Firth.

If two entirely different words systematically appear surrounded by the exact same group of neighboring words, they must mathematically mean almost exactly the same thing!

- "The **cat** chased the ball."
- "The **dog** chased the ball."

Because both "cat" and "dog" are surrounded by "The" and "chased", Word2Vec physically knows they are roughly identical concepts! 

---

## 2. The Training Strategy (Skip-Gram)

To force a Neural Network to calculate the 300-Dimensional coordinates mapping the relationships, we must create a Fake Task!

### The Fake Task (Predicting Neighbors):
We build an astoundingly stupid 1-layer Neural Network.
**Input:** The target word. ("Cat").
**Output Prediction:** The exact 4 surrounding words in the sentence. ("The", "chased", "the", "ball").

1. We take the 10,000-word Wikipedia corpus.
2. We assign 300 completely random numbers (Coordinates) to the word "Cat".
3. We feed those 300 numbers into the Neural Network.
4. The Network calculates math, runs a SoftMax, and tries to predict which 4 words are sitting next to "Cat" out of the 10,000 word dictionary!
5. It guesses "Apple", "Table", "Car", "Sky". 
6. It is completely wrong! 
7. **Backpropagation Calculation!** The network calculates exactly how wrong it is (Cross-Entropy). It reaches backwards... and literally mutates and changes the 300 Random Starting Coordinates of the word "Cat" so it gets a slightly better answer next time!

---

## 3. The Embedding Matrix Emerges

We run this Fake Task billions of times on every sentence on Wikipedia!
- We feed it "Dog" (with 300 starting random numbers).
- It realizes the exact same 4 words ("The", "chased", "the", "ball") are supposed to be predicted.
- It Backpropagates the error!
- Because "Dog" is trying to predict the exact same 4 words as "Cat", the Gradient Descent algorithm mathematically forces the 300 Random Coordinates of "Dog" to physically geometrically slide across the universe until they are almost absolutely identically overlapping the 300 Coordinates of "Cat"! 

### The Genius Move:
Once the Network successfully finishes training... it can accurately guess the neighboring words of Wikipedia articles.
**We completely destroy the Network!** We delete the output nodes, we delete the hidden weights. We throw it all in the trash. The Fake Task is over.

We surgically extract ONLY the 300-Dimensional Starting Coordinates that the Network painstakingly optimized via Backpropagation! We export that single beautiful Matrix of Coordinates as an open-source text file.
**That is the Word2Vec Embedding Dictionary!**

```mermaid
graph TD
    A[Randomized 300D Starting Matrix] --> B[Input Row 'Cat' into Network]
    B --> C[Network attempts to predict exact neighboring Wikipedia words]
    C --> D[Network is wrong. Calculus traces error backwards]
    D --> E[Calculus physically edits the original 300D Random Coordinates!]
    E --> F[Words sharing neighbors are slowly dragged into overlapping geography!]
    F --> G[Delete the Network! Keep the heavily optimized Coordinate Matrix!]
```

---

## Summary
- **Word2Vec** generates dense vector embeddings natively by structurally enforcing the grammatical rule of "Context".
- It uses the **Skip-Gram** Fake Task! It feeds a word into a Neural network, and mathematically forces the Network to predict the surrounding vocabulary words.
- Through Backpropagation, Words with identical Contexts are physically dragged into identical Coordinate positions!
- Once trained, the mathematical Output Network is destroyed, and the heavily optimized beautiful **300D Coordinate Matrix** (The Embeddings) is exported globally!
