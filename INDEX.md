# Harvester — Learn How It Works

A course that explains everything we built, why we built it, and how it works. No code. No jargon without explanation. Just the ideas, in order.

Each lesson builds on the previous one. Read them in order.

---

## Part 1: The Foundation

1. [What is the problem?](01-the-problem.md)
   Why Algeria needs this. What farmers face today. What we're trying to solve.

2. [What is data?](02-what-is-data.md)
   Numbers that describe the real world. Where they come from. Why they matter.

3. [Where does our data come from?](03-our-data.md)
   Satellites, weather stations, soil sensors, government reports, scientific papers. Each source explained.

## Part 2: Making Sense of Data

4. [What is a feature?](04-features.md)
   How raw data becomes useful information. Temperature becomes "growing degree days." Rainfall becomes "drought duration."

5. [What is suitability?](05-suitability.md)
   How we measure whether a crop fits a place. The idea of scoring. Why a simple formula isn't enough.

6. [What is a model?](06-what-is-a-model.md)
   A machine that learns patterns from examples. Not magic. Not intelligence. Pattern recognition at scale.

## Part 3: The Machine Learning

7. [How does a tree model work?](07-tree-models.md)
   Decision trees explained with a real example. "If rainfall > 400mm AND temperature < 30C, then wheat grows well."

8. [What is an ensemble?](08-ensemble.md)
   Why three models are better than one. LightGBM, XGBoost, CatBoost — what they are and why we use all three.

9. [How does training work?](09-training.md)
   Feeding data to the machine. What it learns. How it improves. What "early stopping" means.

10. [What are features and importance?](10-feature-importance.md)
    How the model tells us what matters most. Why rainfall dominates. Why some features contribute nothing.

## Part 4: Beyond the Formula

11. [Why the formula wasn't enough](11-formula-problem.md)
    The R² = 0.999 trap. When perfect metrics hide real problems. Why we needed something better.

12. [What is Monte Carlo simulation?](12-monte-carlo.md)
    Running a million experiments in the computer. Coin flips, dice rolls, and crop growth. The power of randomness.

13. [The growth simulation engine](13-simulation-engine.md)
    How we model a crop growing month by month. Temperature, water, frost, heat, soil — all interacting.

14. [Why GPU?](14-why-gpu.md)
    372 billion simulations. Why a regular computer takes days but a graphics card does it in 10 minutes.

## Part 5: The Scientific Foundation

15. [Mining scientific papers](15-paper-mining.md)
    Teaching a computer to read 100,000 research papers and extract the numbers that matter.

16. [What is a language model?](16-language-model.md)
    How an AI reads text and extracts structured data. What it can and can't do. Why we don't trust any single paper.

17. [From papers to parameters](17-papers-to-params.md)
    How "wheat yield declined above 32°C during flowering" becomes a number the simulation can use.

## Part 6: Putting It All Together

18. [The full pipeline](18-full-pipeline.md)
    From satellite data to "plant wheat in Blida this winter." The complete journey.

19. [What can go wrong](19-limitations.md)
    Honest limitations. What we don't know. What could make predictions wrong. Why irrigation is our biggest gap.

20. [What comes next](20-next-steps.md)
    Where this goes from here. Better data. More papers. Real field validation.

---

**Teaching method**: Every concept is explained using the Feynman technique — if you can't explain it to a 10-year-old, you don't understand it. Each lesson uses real-world analogies first, then maps them to what we actually built.
