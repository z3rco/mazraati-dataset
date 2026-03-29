# 20. What comes next

The system works. But it can be better. Here's what would make the biggest difference, in order of impact.

## 1. Fresh wilaya-level yield data (2020-2025)

**What**: Updated MADR SERIE-B reports with crop production per wilaya for the last five years.

**Why**: This is the single highest-impact improvement. Current data is from 2016-2019. With fresh data, we could:
- Train the model on actual yields instead of simulated scores
- Update the regional specialization signal
- Validate the simulation against real outcomes

**How**: Request from the Direction des Statistiques Agricoles (DSPSA) at the Ministry of Agriculture. The data exists — they collect it annually — it's just not publicly available.

**Expected accuracy gain**: +5-8% real-world reliability.

## 2. Irrigation data

**What**: A map of which wilayas (or sub-regions) have irrigation infrastructure, and what type (groundwater, dam, drip, flood).

**Why**: Removes the biggest blind spot. The simulation currently penalizes all low-rainfall wilayas equally, but irrigated ones are productive. Adding an "irrigation available" flag would let the simulation bypass water stress calculations for irrigated zones.

**How**: Available from the Ministry of Water Resources or from MODIS satellite data (irrigated land can be detected from vegetation patterns in dry regions).

**Expected gain**: Dramatically improves accuracy for Saharan and steppe wilayas.

## 3. Soil salinity layer

**What**: A raster map of soil electrical conductivity (ECe) across Algeria at 250m or 1km resolution.

**Why**: We already have crop salinity thresholds extracted from papers. We just need the other half — actual soil salinity measurements — to match them against.

**How**: May be available from the soil science department at INRAA (Institut National de la Recherche Agronomique d'Algérie), or derivable from SoilGrids supplementary layers.

**Expected gain**: +2-3% accuracy, concentrated in marginal wilayas where salinity is the deciding factor.

## 4. Daily climate data

**What**: Daily temperature (min/max) and precipitation instead of monthly averages.

**Why**: Frost events, heat waves, and dry spells happen on daily timescales. Monthly averages smooth these out. Daily data would let the simulation catch one-night frost events that destroy flowering crops.

**How**: ERA5 provides daily data but the download and storage requirements are 30× larger. Feasible but expensive in disk space.

**Expected gain**: Significantly better frost and heat stress modeling.

## 5. Remote sensing (NDVI/vegetation indices)

**What**: Satellite-derived vegetation health indices per wilaya per season.

**Why**: NDVI (Normalized Difference Vegetation Index) from Sentinel-2 or MODIS directly shows what's actually growing. It's the closest thing to ground truth without sending someone to every field.

**How**: Google Earth Engine or Copernicus Data Space provide free access. Would need a new downloader + normalizer.

**Expected gain**: Real observed vegetation performance as a feature, replacing the ERA5 LAI proxy.

## 6. Field validation

**What**: Test the system's recommendations against actual outcomes in a small number of wilayas.

**Why**: Everything so far is model-based. The ultimate test is: does following the recommendation actually produce a good harvest? A pilot program in 3-5 wilayas over 2-3 seasons would provide ground truth.

**How**: Partner with a wilaya agricultural extension office. Plant their usual crops alongside the system's recommendations. Compare yields.

**Expected impact**: Converts theoretical accuracy estimates into measured real-world performance. Also identifies systematic biases the model might have.

## The long-term vision

Today: "What should I plant?"

Tomorrow: "What should I plant, when should I plant it, how much water will it need, what will it sell for, and what's the risk?"

The data and infrastructure are here. Each improvement builds on the last. The simulation engine can be extended to model irrigation scheduling, fertilizer timing, and harvest date prediction with the same Monte Carlo approach.

The goal isn't to replace farmer expertise. It's to give farmers information they couldn't get otherwise — a view across 76 years of climate, 2,570 crop species, and 100,000 research papers, distilled into a simple answer: here's what the data says will grow best in your field.
