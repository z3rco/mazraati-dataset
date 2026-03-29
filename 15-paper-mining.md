# 15. Mining scientific papers

Scientists around the world have spent decades studying how crops respond to temperature, drought, salinity, and other stresses. Their findings are published in research papers — millions of them.

We read 110,000 of these papers to extract the numbers our simulation needs.

## Why papers?

The FAO's EcoCrop database says: "Wheat tolerates 0-40°C." That's a textbook range — one number for all wheat varieties, all growth stages, all climates.

A research paper says: "In field trials in semi-arid Tunisia, durum wheat yield declined sharply above 32°C during anthesis [flowering]. Base temperature for vegetative development was 4.5°C. At soil salinity of 6 dS/m, yield reduction of 7.1% per unit increase was observed."

The paper gives us:
- Temperature threshold specific to **flowering** (not whole season)
- Value from a **semi-arid Mediterranean** trial (relevant to Algeria)
- A **salinity curve** (not just "tolerant" or "sensitive")
- Backed by **field data**, not textbook estimates

## The process

### Step 1: Download

We searched two scientific databases:
- **OpenAlex**: 270 million papers across all fields. We searched for each of our 56 crops combined with terms like "temperature threshold," "salinity," "yield," "drought," "growth stage."
- **Europe PMC**: Open-access full-text papers. We downloaded the complete text (not just abstracts) for deeper extraction.

Total: 75,000 abstracts + 35,000 full-text papers.

### Step 2: Filter

Most papers that mention "wheat" and "temperature" are about molecular biology — gene expression under heat stress, protein responses, transcription factors. These papers study the biochemistry inside the plant cell but contain no useful numbers for our simulation.

We built a classifier that checks for:
- **Agronomic signals**: "base temperature," "GDD," "ECe," "yield decline," "water requirement," "chilling hours"
- **Molecular signals**: "gene expression," "RNA-seq," "GWAS," "transgenic," "CRISPR"

Papers with strong agronomic signals and numeric data pass. Molecular papers are dropped.

Result: 35,000 → 1,711 parameter-rich agronomic papers.

### Step 3: Extract

A language model reads each paper and pulls out structured data. For example, from the sentence:

*"Germination rate of chickpea was maximum at 28°C and ceased at 42°C, with a base temperature of 7.2°C."*

The model extracts:
```
crop: chickpea
parameter: temp_base
value: 7.2
unit: °C
growth_stage: germination

parameter: temp_opt_max
value: 28
unit: °C
growth_stage: germination

parameter: temp_lethal_max
value: 42
unit: °C
growth_stage: germination
```

### Step 4: Validate and aggregate

Each extracted number is checked against plausibility ranges (is a base temperature of 7.2°C reasonable? Yes. Is 500°C? No — discard).

For each crop and parameter, we take the weighted median across all papers that report it. Papers with more citations get higher weight — a value reported by a landmark study cited 200 times is trusted more than one from an obscure paper cited twice.

We require at least 2 independent papers to agree before accepting a value.

## What we extracted

6,561 valid parameter extractions across 54 crops. Key numbers:

- Salinity thresholds for 34 crop-stage combinations
- Flowering temperature limits for 29
- Water requirements for 47
- Nitrogen requirements for 45
- Days to maturity for 47 crops

These numbers directly feed into the simulation engine's monthly growth calculations.
