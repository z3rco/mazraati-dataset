# 4. What is a feature?

Raw data is like raw ingredients. You can't cook with a whole chicken — you need to cut it, season it, prepare it. Features are data that's been prepared for the machine to use.

## From raw to useful

**Raw data**: "In Setif, January 2020, the average temperature was 4.2°C, February was 5.8°C, March was 9.1°C..."

That's 12 numbers for one year. The machine could use them, but they'd be noisy and hard to learn from. Instead, we compute:

**Feature**: "Growing Degree Days (GDD) for winter 2020 in Setif = 1,847°C-days"

That single number captures the entire thermal energy available during the growing season. The machine can now directly compare Setif's thermal capacity to what wheat needs (about 1,500 GDD).

## The features we compute

Think of each feature as answering a specific question about a place and time:

**Soil questions**
- How acidic is the soil? → `soil_ph`
- How fertile is it? → `soil_nitrogen_gkg`
- Does water drain or pool? → `soil_clay_pct`

**Climate questions**
- How much thermal energy is available? → `gdd` (growing degree days)
- How long was the drought? → `drought_duration` (months below 10mm rain)
- Is it getting hotter or drier over time? → `temp_trend_decade`, `rain_trend_decade`
- How humid is it? → `humidity_index` (from dewpoint)
- Is evaporation exceeding rainfall? → `water_balance_mm`

**Crop questions**
- What temperature does this crop need? → `crop_topmn`, `crop_topmx`
- How much rain does it need? → `crop_ropmn`, `crop_ropmx`
- Can it survive frost? → `crop_frost_kill`
- How salt-tolerant is it? → `crop_ece_threshold`
- At what temperature does flowering fail? → `crop_temp_opt_flower`

**Market questions**
- What does this crop sell for? → `avg_price_dzd`
- Is the price going up or down? → `price_trend_pct`
- Does Algeria import a lot of this? → `import_quantity_t`

**Local questions**
- Has this wilaya grown this crop before? → `wilaya_yield_qx_ha`
- Is this wilaya a specialist? → `production_share`

## Why features matter

The machine learning model doesn't "understand" agriculture. It sees numbers. Our job is to give it numbers that capture real agricultural meaning. A well-chosen feature is the difference between a model that works and one that's useless.

We use 55 features. Each one was chosen because it answers a question that matters for crop selection. None are redundant. Several were extracted from scientific papers specifically for this purpose.

## The analogy

Imagine you're choosing a restaurant. The raw data is: the menu, the prices, the Yelp reviews, the location, the wait time, your budget, your dietary restrictions.

The features are: "price per dish," "average rating," "distance from me," "has vegetarian options." You've distilled the raw information into decision-relevant numbers. That's exactly what we do for crops.
