# 10. What are features and importance?

After training, the model can tell us which features mattered most for its predictions. This is called **feature importance**.

## How it works

Every time a tree splits on a feature, it reduces the prediction error by some amount. The feature importance is the total error reduction across all trees for each feature.

If "rainfall_mm" is used in 10,000 splits across 47,000 trees, and each split reduces error significantly, it gets a high importance score. If "wind_speed" is barely used and doesn't help much when it is, it gets a low score.

## What our model learned

The top features, ranked by importance:

| Rank | Feature | What it means |
|------|---------|--------------|
| 1 | rainfall_mm | Total seasonal rainfall. The single biggest factor. |
| 2 | crop_ropmn | Crop's minimum rainfall requirement. |
| 3 | crop_ropmx | Crop's maximum rainfall tolerance. |
| 4 | soil_ph | How acidic or alkaline the soil is. |
| 5 | crop_phopmx | Crop's upper pH tolerance. |
| 6 | soil_nitrogen_gkg | Soil fertility. |
| 7 | rain_trend_decade | Is rainfall increasing or decreasing over 75 years? |
| 8 | import_quantity_t | How much of this crop Algeria imports. |
| 9 | temp_mean | Average seasonal temperature. |
| 10 | crop_topmx | Crop's upper optimal temperature. |

## What this tells us

**Water is king**. The top 3 features are all about rainfall vs crop water needs. In a semi-arid country like Algeria, this makes sense — water is the primary constraint for most crops in most wilayas.

**Soil matters more than temperature**. pH and nitrogen rank 4th and 6th, above temperature (9th). This is surprising until you realize that temperature varies smoothly across Algeria (coast to Sahara), while soil chemistry can change sharply between adjacent wilayas.

**The market signal works**. Import quantity (rank 8) and price trend both contribute. The model learned that crops with high imports = unmet demand = opportunity.

**Paper-extracted parameters contribute**. Flowering temperature (rank 16), salinity threshold (rank 23), and GDD to maturity (rank 29) all appear in the top 30. These are numbers extracted from scientific papers — they provide information that the basic EcoCrop ranges can't.

## Dead features

Some features contribute nothing (importance = 0):

- `frost_months`: Already captured by temperature features
- `crop_dra` (drainage): No matching soil drainage data
- `price_min_dzd`, `price_max_dzd`: Redundant with avg_price and volatility

We removed these to keep the model clean. Fewer features = less noise = better generalization.

## The analogy

Imagine you're a detective solving a case. You have 55 pieces of evidence. Feature importance tells you: "The fingerprint on the doorknob (rainfall) was by far the most useful. The shoe size (temperature) helped a little. The suspect's favorite color (wind speed) was irrelevant."

It doesn't mean wind speed never matters for farming. It means that for distinguishing which crops suit which wilayas, wind speed doesn't add information beyond what the other features already provide.
