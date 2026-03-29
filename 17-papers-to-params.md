# 17. From papers to parameters

This lesson traces the complete journey of one number — from a sentence in a research paper to a factor in the growth simulation.

## The journey of "wheat ECe threshold = 6 dS/m"

### In the paper

A 2020 paper in Agricultural Water Management reports:

> "Bread wheat varieties showed initial yield decline at soil electrical conductivity (ECe) of 4-6 dS/m, with a linear decline of 7.1% per unit increase above the threshold."

### Extraction

The language model reads this and outputs:
```
crop: wheat
parameter: ece_threshold
value: 4.0
growth_stage: whole_season
paper_citations: 188
```

Another paper (2022, 16 citations) from a different research group reports:
```
crop: wheat
parameter: ece_threshold
value: 5.25
growth_stage: whole_season
```

And a third (2019, 45 citations):
```
crop: wheat
parameter: ece_threshold
value: 6.0
growth_stage: whole_season
```

### Aggregation

Three independent papers. Values: 4.0, 5.25, 6.0. Citation weights: log2(190)=7.6, log2(18)=4.2, log2(47)=5.6.

Weighted median: approximately **5.25 dS/m**.

Confidence: 3 sources / (3 + 2) = 0.6 (moderate confidence — more sources would increase this).

### In the crop parameters file

```
crop_name: wheat
growth_stage: whole_season
ece_threshold: 5.25
n_sources: 3
confidence: 0.6
source: llm
```

### In the simulation

When simulating wheat in M'sila (semi-arid steppe, clay soil 32%, aridity index 0.25):

```
Estimated soil ECe = 2.0 + 32 × 0.15 = 6.8 dS/m
Crop threshold = 5.25 dS/m (perturbed this iteration: 4.9 dS/m)
Exceedance = 6.8 - 4.9 = 1.9 dS/m
Decline rate = 7.0%/dS/m
Salinity factor = 1.0 - (1.9 × 7.0 / 100) = 0.87
```

This 0.87 multiplier means wheat loses 13% of its yield potential in M'sila due to salinity. Combined with the other 11 stress factors, the final suitability score for wheat in M'sila reflects this salt penalty.

In nearby Jijel (coastal, humid, low clay), the estimated ECe is near zero, and wheat pays no salinity penalty. The simulation correctly predicts that wheat grows better in Jijel than M'sila, in part because of salinity — a distinction the old formula couldn't make because it had no salinity data.

### In the model

The ML model sees `crop_ece_threshold = 5.25` as a feature. It learns that crops with low ECe thresholds (salt-sensitive) score poorly in wilayas where the simulation showed salinity stress. The model generalizes: even for wilayas it hasn't seen, it can predict that salt-sensitive crops will struggle in arid, clay-heavy regions.

## The full chain

```
Paper text → LLM extraction → Validation → Aggregation →
Crop parameters CSV → Simulation engine → Suitability score →
ML model feature → Crop recommendation
```

Every recommendation the system makes is traceable back to specific research papers. "We recommend chickpea over wheat in M'sila" isn't a guess — it's backed by measured salinity thresholds from named studies, processed through a physics simulation, and confirmed by a machine learning model trained on 39,000 examples.
