# 7. How does a tree model work?

All three models in our system (LightGBM, XGBoost, CatBoost) are tree-based. Understanding one decision tree explains the foundation of all of them.

## A decision tree is a flowchart

Imagine you're helping a farmer decide what to plant. You'd ask questions in sequence:

```
Is rainfall above 400mm?
├── YES: Is temperature below 30°C?
│   ├── YES: Is soil pH between 5.5 and 7.5?
│   │   ├── YES → Plant wheat (score: 0.85)
│   │   └── NO  → Plant barley (score: 0.60)
│   └── NO: Is it above 35°C?
│       ├── YES → Plant date palm (score: 0.70)
│       └── NO  → Plant sorghum (score: 0.55)
└── NO: Is temperature above 25°C?
    ├── YES → Plant date palm (score: 0.65)
    └── NO  → Nothing grows well (score: 0.10)
```

Each branch is a question about one feature. Each leaf is a prediction. The tree learns WHICH questions to ask and WHERE to set the thresholds (why 400mm and not 350mm?) from the training data.

## How the tree learns

Given 39,000 training examples, the tree asks: "Which question splits these examples into the most distinct groups?"

If splitting on "rainfall > 450mm" separates high-scoring crops from low-scoring ones better than any other split, that becomes the first question. Then within each group, it finds the next best split.

The tree keeps splitting until it either:
- Runs out of useful splits
- Reaches a maximum depth
- Has too few examples in a group to split reliably

## Why one tree isn't enough

A single tree is rigid. It makes hard binary decisions: above 400mm or below. Reality is smoother than that.

Also, a single tree tends to "overfit" — it memorizes the training data's quirks instead of learning general patterns. It might learn that "Blida + winter + wheat = 0.85" as a specific case instead of learning the general rule about rainfall and temperature.

## Gradient boosting: many trees working together

The solution: build hundreds or thousands of small trees, each one correcting the errors of the previous ones.

1. Tree 1 makes predictions. It gets some right, some wrong.
2. Tree 2 focuses on the examples Tree 1 got WRONG. It tries to fix those errors.
3. Tree 3 focuses on the remaining errors after Trees 1+2.
4. Continue for thousands of rounds.

The final prediction is the sum of all trees' predictions. Each tree is weak individually, but together they're powerful. This is called **gradient boosting**.

## Why three different gradient boosting algorithms?

LightGBM, XGBoost, and CatBoost all use gradient boosting but with different strategies:

- **LightGBM** grows trees leaf-by-leaf (finds the most impactful leaf to add next). Fast and accurate.
- **XGBoost** grows trees level-by-level (all leaves at the same depth at once). Very robust.
- **CatBoost** handles missing data and category features natively. Resists overfitting well.

Each has slightly different strengths. By combining all three, their individual weaknesses cancel out. This is the ensemble — lesson 8.
