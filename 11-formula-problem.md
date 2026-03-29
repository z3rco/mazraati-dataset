# 11. Why the formula wasn't enough

Our model achieved R² = 0.9991. That means it explains 99.91% of the variation in the suitability score. Sounds perfect. It wasn't.

## The problem with R² = 0.999

The model was learning to reconstruct a formula. The suitability score came from a hand-coded calculation:

```
score = average(pH_match, temperature_match, rainfall_match) × adjustments
```

The input features contain the exact variables used in that formula (soil_ph, crop_phopmn, temp_mean, crop_topmn, rainfall_mm, crop_ropmn). So the model could achieve near-perfect accuracy by learning to replicate the formula's arithmetic.

This is like giving a student the answer key and then being impressed when they score 100% on the test. The model wasn't learning about agriculture — it was learning about our formula.

## Why it matters

If the formula is wrong, the model faithfully reproduces the wrong answer with high confidence.

And the formula IS wrong in important ways:

**It can't model compound stress.** In the real world, a crop experiencing both drought and heat at the same time suffers far more than the sum of the individual stresses. The formula scores each independently and averages them.

**It can't model timing.** A frost event during flowering destroys the harvest. The same frost during dormancy does nothing. The formula uses a season average and can't distinguish when stress occurs.

**It can't model accumulation.** A crop needs to accumulate a certain amount of thermal energy to reach maturity. If it doesn't get enough, it simply never finishes growing. The formula has no concept of this.

**It can't model water dynamics.** Three months of rain followed by three months of drought is very different from even rainfall. The formula sees only the total.

## The circular trap

```
Formula generates scores → Model learns to copy formula → R² = 0.999
```

High R² doesn't mean accurate recommendations. It means the model successfully memorized the formula. To break out of this loop, we needed to replace the formula with something grounded in actual physics.

## The solution

Replace the formula with a simulation that models crop growth month by month, tracking:
- How much thermal energy accumulates each month
- How the water balance changes as rain falls and evaporation draws it out
- When frost hits and what growth stage the crop is in
- Whether the crop has enough time and heat to reach maturity

The simulation produces scores that no simple formula could generate — because they emerge from the interaction of multiple factors over time. Now when the model achieves R² = 0.85 on the simulation output, that 0.85 is real learning, not formula memorization.

A lower R² on a better target is worth more than a perfect R² on a bad target.
