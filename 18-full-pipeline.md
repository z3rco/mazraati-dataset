# 18. The full pipeline

From satellite to recommendation. Here's the complete journey.

## Stage 1: Data Collection

Automated downloaders fetch data from 13 sources in parallel. Satellite imagery, soil maps, climate reanalysis, trade statistics, government reports, and scientific papers. Everything is stored locally.

**Time**: ~2 hours (mostly downloading large raster files)

## Stage 2: Normalization

Raw data comes in different formats: GeoTIFF rasters, JSON APIs, CSV tables, PDF documents. The normalization step converts everything into per-wilaya features.

For spatial data (soil, rainfall, elevation), this means computing "zonal statistics" — averaging the raster values within each wilaya's boundary polygon.

**Result**: One master table where each row = one wilaya × crop × season, with all environmental measurements as columns.

**Time**: ~10 minutes

## Stage 3: Scientific Parameter Extraction

75,000 paper abstracts and 35,000 full-text papers are downloaded from scientific databases. A keyword filter keeps only agronomic papers (1,711 out of 35,000). A language model reads each paper and extracts 35 crop parameters per species.

Extracted values are validated, aggregated across papers, and merged with the EcoCrop baseline database.

**Result**: A crop parameter table with field-validated thresholds for temperature, water, salinity, phenology, and stress tolerance.

**Time**: ~2 hours (download) + ~15 minutes (extraction)

## Stage 4: Growth Simulation

The Monte Carlo engine runs on a GPU. For every combination of wilaya, crop, season, and year (372,096 combinations), it simulates 1,000,000 growing seasons with perturbed crop parameters.

Each simulation steps through 6-9 months of real ERA5 climate data, tracking thermal accumulation, water balance, frost events, heat stress, and 8 other factors.

**Result**: A suitability distribution for every combination — mean, uncertainty, and failure probability.

**Time**: ~10 minutes on GPU

## Stage 5: Model Training

The ensemble model (LightGBM + CatBoost + XGBoost) trains on the simulation output. 55 features per example. 39,000 examples from three countries. The model learns which features best predict the simulated suitability scores.

Post-training, weights are optimized to blend the three models into a single prediction.

**Result**: Three trained models + blending weights, ready for inference.

**Time**: ~10 minutes on CPU

## Stage 6: Inference

A farmer (or agricultural extension officer) asks: "What should I plant in Blida this winter?"

The system:
1. Loads Blida's environmental data for the most recent winter season
2. For each of 51 market crops, builds a feature vector (55 numbers)
3. Runs all three models and blends the predictions
4. Applies post-prediction adjustments based on regional production history
5. Returns a ranked list with scores, market data, and the top feature drivers (via SHAP)

**Result**: "1. Wheat (0.82), 2. Barley (0.78), 3. Broad bean (0.71)..."

**Time**: <1 second, on any computer, no GPU needed

## The complete flow

```
Satellites + APIs + Papers
        ↓
  Download & Normalize
        ↓
  Crop Parameter Extraction (LLM, one-time)
        ↓
  Monte Carlo Growth Simulation (GPU, one-time)
        ↓
  Model Training (CPU, ~10 min)
        ↓
  Inference (CPU, <1 sec per query)
```

Stages 1-4 run once (or annually for updates). Stage 5 runs whenever data changes. Stage 6 runs every time a user asks a question.

The expensive computation happens upfront. The daily use is instant and free.
