# 16. What is a language model?

A language model is a computer program trained on billions of sentences that can read text and respond to instructions. It's not intelligent — it's a pattern-completion engine that's very good at understanding the structure of language.

## How it works (simplified)

Imagine you've read every book, paper, and website in existence. Someone shows you the start of a sentence: "The base temperature for wheat germination is approximately..."

You'd probably complete it with "4-5°C" because you've seen that pattern many times. A language model does the same thing, but statistically: it calculates the probability of every possible next word and picks the most likely one.

## What we use it for

We don't use it for conversation or creative writing. We use it as a **structured data extraction tool**.

Input: A 3-page research paper about salt stress in barley.

Instruction: "Extract any numeric crop parameters from this paper. Return them as structured data: parameter name, value, unit, growth stage."

Output:
```
parameter: ece_threshold, value: 8.0, unit: dS/m, stage: whole_season
parameter: ece_50pct, value: 18.0, unit: dS/m, stage: whole_season
parameter: ece_slope, value: 5.0, unit: %/dS/m, stage: whole_season
```

The model reads the natural language text and converts it into structured numbers that our simulation can use.

## Why we need a model for this

Can't we just search for numbers with a script? Partially. A script can find "8.0 dS/m" in the text. But it can't determine:

- Is 8.0 the threshold for yield decline, the point of 50% loss, or the experimental treatment level?
- Is it for barley or for the control crop mentioned in the same paper?
- Is it for germination, vegetative growth, or the whole season?
- Is it measured in the field or estimated from a model?

The language model understands context. It reads: "Yield began to decline at 8 dS/m" and knows that's a threshold, not a treatment level. A search script can't make that distinction.

## What the model can't do

- It can **hallucinate**: make up plausible-sounding numbers that aren't in the paper. This is why we require 2+ independent papers to agree before trusting a value.
- It can **misattribute**: assign a number to the wrong crop or growth stage. We validate against plausibility ranges to catch obvious errors.
- It can **miss context**: a value reported "under irrigation" is different from one "under rainfed conditions." The model tries to capture this but sometimes fails.

## The specific model we use

Qwen2.5-14B-Instruct: a 14-billion parameter model, compressed to 4-bit precision so it fits on a single GPU with 24GB of memory. It runs on a rented GPU and processes papers through an HTTP API — the papers never leave our computer, only the prompts are sent over the network.

Processing 1,711 filtered papers took about 15 minutes.

## The key insight

The language model is a **one-time tool**, not part of the final system. It reads papers once, extracts numbers, and those numbers become a static CSV file. The crop recommendation system never uses the language model at inference time — it just uses the numbers the model extracted.

Think of it like a translator. You hire a translator to convert Arabic research papers into a spreadsheet of numbers. Once the spreadsheet is done, you don't need the translator anymore.
