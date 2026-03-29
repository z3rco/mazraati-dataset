# 5. What is suitability?

Suitability is a number between 0 and 1 that answers: "How well does this crop fit this place?"

- 0.0 = impossible. The crop will die here.
- 0.5 = marginal. It might grow but won't thrive.
- 1.0 = perfect. Conditions are ideal.

## The simple version (how we started)

Imagine wheat needs:
- Temperature: 15-25°C optimal, survives 0-40°C
- Rainfall: 400-750mm optimal, survives 200-1200mm
- Soil pH: 5.5-7.5 optimal, survives 4.5-8.5

Now take Blida: 18°C average, 700mm rain, pH 7.2.

For each parameter, we score how well Blida matches wheat's needs:
- Temperature 18°C is within 15-25°C → score = 1.0
- Rainfall 700mm is within 400-750mm → score = 1.0
- pH 7.2 is within 5.5-7.5 → score = 1.0

Average: (1.0 + 1.0 + 1.0) / 3 = 1.0. Wheat is perfectly suited to Blida.

Now try the same for Adrar: 28°C average, 15mm rain, pH 8.0.
- Temperature 28°C is above 25°C but below 40°C → partial score ≈ 0.7
- Rainfall 15mm is far below 200mm minimum → score = 0.0
- pH 8.0 is above 7.5 but below 8.5 → partial score ≈ 0.5

Average: (0.7 + 0.0 + 0.5) / 3 = 0.4. Marginal — and that zero in rainfall kills it.

This is the formula-based approach. Simple. Fast. But wrong in important ways.

## What the formula gets wrong

The formula treats each factor independently. It doesn't know that:

- **Drought + heat together is worse than either alone**. A crop can handle 30°C if it has water. It can handle low rainfall if it's cool. But hot AND dry? That's a death sentence the formula can't express.

- **Timing matters**. 35°C in January (vegetative stage) might be fine. 35°C in April (flowering) kills the grain. The formula uses a season average — it can't see which month the heat falls in.

- **The crop has to finish growing**. A crop needing 1,500 growing degree days planted in a place that only accumulates 1,000 will never mature. The formula doesn't track thermal time.

- **Water accumulates and depletes**. A month of rain followed by three dry months is different from evenly spread rain. The formula sees only the annual total.

## The better version (what we built)

Instead of a formula, we built a **simulation** that models crop growth month by month, tracking all these interactions. That's the subject of lessons 12-14.

The key idea: suitability should emerge from simulating what actually happens to a crop in that environment, not from comparing numbers against ranges.
