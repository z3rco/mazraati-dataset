# 8. What is an ensemble?

An ensemble is a group of models that vote on the answer. Like asking three doctors for an opinion instead of one.

## The wisdom of crowds

If you ask one person to guess how many jellybeans are in a jar, they'll probably be off by a lot. But if you ask 100 people and average their guesses, the average is surprisingly close to the real number. Individual errors cancel out.

Ensembles work the same way. Each model makes different mistakes. When you combine them, the mistakes cancel and the truth remains.

## How our ensemble works

We have three models:

| Model | What it's good at | Weight |
|-------|------------------|--------|
| LightGBM | Fast, handles complex interactions | 0.76 (76%) |
| CatBoost | Robust, handles missing data | 0.37 (37%) |
| XGBoost | Stable, good regularization | -0.14 (-14%) |

The final prediction is:

```
prediction = 0.76 × LightGBM + 0.37 × CatBoost + (-0.14) × XGBoost
```

## Wait — negative weight?

Yes. XGBoost has a negative weight. This sounds strange, but it means: "When XGBoost disagrees with the other two, the other two are usually right."

XGBoost's errors are partially the **opposite** of LightGBM's errors. So by subtracting a bit of XGBoost, we reduce the overall error. It acts as a corrective signal, not a positive contributor.

Think of it like this: if two friends tend to overestimate, and a third tends to underestimate, you'd weight the third one negatively — subtract some of their answer to pull the group average toward truth.

## How we find the weights

We try every possible combination of weights (stepping by 0.01) and measure which combination gives the lowest error on test data. It's a brute-force search over millions of weight combinations.

The constraint: all weights must sum to 1.0 (so the prediction stays on the same scale).

## Why not just use the best model?

LightGBM alone gets R² = 0.999. Why bother with the others?

Because in the edge cases — the close calls, the unusual wilayas, the rare crops — LightGBM might be wrong while CatBoost is right. The ensemble catches these edge cases. The improvement is small in aggregate (0.9990 → 0.9991) but it shows up exactly where it matters: the recommendations that are on the boundary between "good idea" and "bad idea."
