# 6. What is a model?

A model is a machine that learns patterns from examples, then uses those patterns to make predictions about things it hasn't seen.

That's it. No magic. No intelligence. Pattern recognition at scale.

## The analogy

Imagine you move to a new city and want to learn which restaurants are good. You try 50 restaurants and notice patterns:

- Restaurants with long queues tend to be good
- Places with outdoor seating near the water charge more
- Small family-run places have better food than chain restaurants
- High Google ratings above 4.5 are usually trustworthy

You didn't read a book about restaurant quality. You learned from **examples**. Now when someone asks about a restaurant you haven't tried, you can predict: "Long queue, family-run, 4.7 stars — probably good."

A machine learning model does exactly this, but with thousands of examples and dozens of patterns, all at once.

## How it applies to crops

We show the model thousands of examples:

"In Blida, winter 2018, with 700mm rain, pH 7.2, 18°C average, wheat scored 0.65 suitability."

"In Adrar, summer 2019, with 15mm rain, pH 8.0, 33°C average, wheat scored 0.02 suitability."

"In Jijel, winter 2020, with 900mm rain, pH 6.5, 16°C average, grape scored 0.91 suitability."

After seeing 39,000 such examples, the model learns:
- More rainfall → higher score for most crops
- Each crop has different temperature preferences
- Import demand signals economic opportunity
- Local yield history indicates proven viability

Now we can ask: "What about chickpea in Constantine, winter 2024?" The model hasn't seen this exact combination, but it has seen enough similar ones to make a prediction.

## What a model is NOT

- It's not a formula. A formula is written by a human. A model discovers its own rules.
- It's not AI in the Hollywood sense. It has no understanding, no reasoning, no consciousness.
- It's not always right. It's a sophisticated guess based on patterns. Patterns can be misleading.
- It's not a black box — we can inspect what it learned (lesson 10: feature importance).

## The key insight

The model is only as good as the examples you train it on. If you train it on a bad suitability score (from a flawed formula), it learns the flaws. If you train it on a better score (from a physics simulation), it learns better patterns.

This is why we spent so much effort on the simulation engine — not to replace the model, but to give it better training data.
