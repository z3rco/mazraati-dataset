# 12. What is Monte Carlo simulation?

Monte Carlo simulation is running an experiment millions of times with slightly different inputs to see what range of outcomes is possible.

## The name

Named after the Monte Carlo casino in Monaco. Gambling is all about probability and randomness — and so is this technique.

## The coin flip example

What's the probability of getting exactly 7 heads in 10 coin flips?

You could calculate it with math (combinatorics). Or you could flip a coin 10 times, write down the result, and repeat the experiment a million times. Count how many times you got exactly 7 heads. Divide by a million. That's your probability.

Both methods give the same answer. But the Monte Carlo approach works even when the math is too complicated to solve by hand — which is exactly the situation we're in with crop growth.

## Why we need it for crops

We know wheat's base temperature is approximately 0-5°C. But is it exactly 0°C, 2°C, or 4.5°C? Different research papers report different values. Different wheat varieties have different tolerances.

Instead of picking one "correct" value, we say: "We think it's around 2°C, but it could be anywhere from 0 to 5°C." Then we run the simulation a million times:

- Run 1: base temp = 1.8°C → wheat matures, yield = 0.72
- Run 2: base temp = 3.1°C → wheat barely matures, yield = 0.45
- Run 3: base temp = 0.5°C → wheat matures easily, yield = 0.81
- ...
- Run 1,000,000: base temp = 2.9°C → wheat matures, yield = 0.61

After a million runs, we have a **distribution** of outcomes. The average might be 0.65, with a standard deviation of 0.15. This tells us:

- Wheat probably scores around 0.65 here (the mean)
- There's uncertainty of about ±0.15 (the spread)
- In the worst case (unlucky parameter combination), it might score only 0.30
- There's a 15% chance of complete failure

## What we perturb

For each of the million runs, we slightly randomize 30 crop parameters:

- Temperature thresholds: ±8-15% (cultivar variation)
- GDD requirements: ±20% (high uncertainty from inferred values)
- Water needs: ±15-20% (depends on soil and management)
- pH tolerance: ±5% (well-studied, low uncertainty)
- Crop coefficient: ±10% (varies by growth stage)

Climate data is NOT randomized — it's observed reality from satellites. We randomize the **crop response** to that climate, because that's where the real uncertainty lives.

## What we get out

For each wilaya × crop × season × year combination:

- **Mean suitability**: the expected outcome
- **Standard deviation**: how uncertain we are
- **Failure probability**: chance of total crop failure

A crop scoring 0.70 ± 0.05 is a confident recommendation.
A crop scoring 0.70 ± 0.30 is a risky gamble.
Both have the same mean, but the second one has a 30% chance of disaster.

## The power of millions

With 100 runs, the results are noisy. With 10,000, they're stable. With 1,000,000, the statistical precision is extreme — the mean is accurate to ±0.001. This is more precision than our input data warrants, but it means we can trust the rankings: if crop A scores higher than crop B, that ranking is real, not noise.

We run 1,000,000 iterations for each of 372,096 combinations = 372 billion total simulations.
