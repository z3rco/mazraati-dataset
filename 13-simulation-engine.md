# 13. The growth simulation engine

This is the heart of the system. For each crop in each wilaya in each season, we simulate what would happen if you planted it — month by month, from seed to harvest.

## How one simulation works

Imagine planting wheat in Setif in October 2020. The simulation walks through each month:

**October**: Temperature 16°C. Above base temp (0°C), so GDD accumulates: (16-0) × 31 = 496 degree-days. Rain: 40mm. ET: 35mm. Soil gains 5mm of water. No frost. Wheat is in vegetative stage.

**November**: Temperature 10°C. GDD: (10-0) × 30 = 300. Cumulative GDD: 796. Rain: 55mm, ET: 20mm. Soil water rising. Still vegetative.

**December**: Temperature 5°C. GDD: (5-0) × 31 = 155. Cumulative: 951. This is cold enough for chilling hours — 31 × 24 × (7-5)/7 = 213 hours. Rain: 60mm, plenty.

**January**: Temperature 3°C. GDD: 93. Cumulative: 1,044. More chilling. Vernalization: 31 days of 0-7°C. Soil water stable.

**February**: Temperature 6°C. GDD: 180. Cumulative: 1,224. Past 55% of maturity GDD → flowering begins!

**March**: Temperature 12°C. GDD: 360. Cumulative: 1,584. Flowering. Check: is 12°C above the frost kill temp? Yes. Below lethal max? Yes. Flowering succeeds.

**April**: Temperature 17°C. GDD: 510. Cumulative: 2,094. Post-flowering, grain fill. But soil water is dropping — ET now exceeds rain. Water stress begins.

**May**: Temperature 22°C. GDD: 660. Cumulative: 2,754. Beyond the 1,710 GDD maturity requirement — wheat has matured! But water deficit accumulated 45mm during the dry months.

**June**: Too late — crop already matured.

## Computing the yield fraction

After walking through the months, we compute 12 stress factors:

1. **Thermal progress**: Accumulated 2,754 GDD vs 1,710 needed = 100%. Score: 1.0
2. **Water balance**: 45mm deficit out of 200mm total ET = 77% water met. Score: 0.77
3. **Frost damage**: No frost during flowering. Score: 1.0
4. **Heat stress**: Max temp during flowering was 17°C, below 25°C optimum. Score: 1.0
5. **Soil pH**: 7.5 within 5.5-7.5 optimal. Score: 1.0
6. **Nitrogen**: Soil N = 2.1 g/kg vs need of 2.0. Score: 1.0
7. **Chilling**: Accumulated 800 hours vs 0 needed (spring wheat). Score: 1.0
8. **Vernalization**: 62 days vs 40 needed. Score: 1.0
9. **VPD stress**: Dewpoint depression < 15°C during flowering. Score: 1.0
10. **Photoperiod**: Daylength 12.5h at flowering, no penalty. Score: 1.0
11. **Salinity**: No salinity data for this wilaya. Score: 1.0
12. **Biomass accumulation**: Good solar radiation, adequate water, biomass on track. Score: 0.85

**Final yield fraction**: 1.0 × 0.77 × 1.0 × 1.0 × 1.0 × 1.0 × 1.0 × 1.0 × 1.0 × 1.0 × 1.0 × 0.85 = **0.65**

Water stress was the limiting factor. Everything else was fine.

## Why multiply, not average?

Because in reality, a single catastrophic failure kills the crop regardless of how good everything else is. If frost destroys the flowers (frost_factor = 0.0), it doesn't matter that rainfall was perfect. Multiplication enforces this: any factor at zero kills the entire score.

This naturally captures compound stress: drought (0.6) × heat (0.7) = 0.42. Much worse than either alone.

## What the simulation discovers

By running this process over 76 years of climate data, the simulation finds things no formula could:

- **1997 and 2003 were terrible for wheat in the highlands** — late frost events during flowering
- **Date palm thrives in Adrar even with zero rainfall** — enough thermal energy, and it's drought-tolerant (but our model can't capture irrigation)
- **Grapes in Jijel score consistently high** — mild temperatures, adequate rain, no frost during growing season
- **Barley outperforms wheat in the steppe** — it needs less water and matures faster

These insights emerge from the physics, not from someone's opinion.
