# 9. How does training work?

Training is the process of showing the model thousands of examples and letting it discover patterns. Like a student studying flashcards — but a million flashcards per second.

## The training data

Each example is a row with 55 numbers (features) and one answer (suitability score):

```
Wilaya: Blida | Season: winter_2020
soil_ph: 7.2 | rainfall: 700 | temp_mean: 18.3 | ... (55 features)
→ suitability_score: 0.72
```

We have 39,000 such examples across Algeria, Morocco, and Tunisia.

## The process

1. **Split the data**: 80% for learning (training set), 20% for testing (test set). The model never sees the test set during training — it's held back to check if the model actually learned or just memorized.

2. **Start predicting**: The model makes initial guesses. They're terrible — just predicting the average for everything.

3. **Measure the error**: For each example, how far off was the prediction? This is measured in RMSE (root mean square error) — roughly, the average amount the model is wrong by.

4. **Build a tree to fix the errors**: The first tree finds the single best split to reduce error the most. Maybe "if rainfall > 500mm, predict higher."

5. **Repeat**: Build another tree targeting the remaining errors. And another. And another. Each tree is small and weak, but each one makes the model slightly better.

6. **Stop when it stops improving**: We check the error on the test set after every tree. When the test error stops going down for 500 trees in a row, we stop. This is called **early stopping**.

## Why early stopping matters

Without it, the model would keep adding trees forever. Eventually it would start memorizing the training data — learning noise instead of signal. The error on training data would keep dropping, but the error on test data would start rising. This is called **overfitting**.

Early stopping catches the exact moment where the model has learned all the real patterns but hasn't started memorizing noise.

## An analogy

Imagine studying for an exam. At first, studying helps — you learn the key concepts. But at some point, you start memorizing the exact wording of practice questions instead of understanding the material. On the real exam (test set), the memorized answers don't help.

Early stopping is like a friend who says: "You know the material. Stop studying. More practice questions will just confuse you."

## Training time

Our LightGBM model trains for about 47,000 rounds (trees) before early stopping kicks in. On a modern CPU with 12 threads, this takes about 5 minutes. The XGBoost and CatBoost models each take another 2-3 minutes.

Total training time: ~10 minutes for the entire ensemble. This is fast enough that we can retrain every time we update the data.

## What changes between training runs

Every time we improve the data (better suitability scores from the simulation, more crop parameters from papers, fresher yield data), we retrain. The model architecture stays the same — it's the training data that evolves.
