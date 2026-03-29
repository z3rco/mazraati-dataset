# 19. What can go wrong

No system is perfect. Here's what we know is wrong, incomplete, or uncertain — and what it means for the recommendations.

## The irrigation blind spot

This is our biggest limitation. The simulation assumes rainfed agriculture — crops depend on rainfall alone. But several wilayas in southern Algeria (Adrar, Ghardaia, El Oued, Ouargla, Biskra) practice fully irrigated agriculture using groundwater.

In these wilayas, the simulation sees 15mm of annual rainfall and says "nothing grows here." In reality, farmers grow dates, tomatoes, and potatoes under irrigation and achieve high yields.

**Impact**: The system systematically underrates crop potential in irrigated regions. Don't use it for Saharan wilayas without adding irrigation data.

## Stale yield data

The Ministry of Agriculture yield data covers 2016-2019. That's five years ago. Farming changes — new varieties are planted, new areas are cultivated, droughts or good years shift the baseline.

**Impact**: The "regional specialization" signal (does this wilaya already grow this crop?) is outdated. A wilaya that started growing strawberries in 2021 won't get credit for it.

## Simulated target, not observed

The model trains on suitability scores from the simulation, not on actual crop yield. The simulation is physics-based but simplified — it can't model:

- **Pest and disease pressure**: A crop might be perfectly suited to the climate but devastated by a local pest
- **Farmer expertise**: Some regions have generations of experience with specific crops
- **Market access**: A remote wilaya might grow great tomatoes but can't transport them before they spoil
- **Water infrastructure**: Dams, canals, and wells change what's possible
- **Government subsidies**: Some crops are subsidized, changing the economics

**Impact**: A high suitability score means "the climate and soil support this crop." It does not mean "this crop will succeed commercially."

## Uneven paper coverage

We extracted parameters from 110,000 papers, but coverage varies enormously:

| Crop | Papers | Quality |
|------|--------|---------|
| Wheat | 306 filtered full-text | Excellent — multiple independent values for most parameters |
| Chickpea | 104 | Good |
| Tomato | 39 | Decent |
| Cumin | 8 | Sparse — some parameters rely on category defaults |
| Lentil | 0 filtered | No agronomic papers passed the filter — uses EcoCrop only |

**Impact**: Major crops get field-validated parameters. Minor crops get textbook defaults. The recommendations for wheat are more trustworthy than for cumin.

## No soil salinity measurement

We extracted crop salinity thresholds from papers (e.g., wheat declines at 6 dS/m). But we don't have actual soil salinity measurements for each wilaya. We estimate it from clay content and aridity — a rough proxy.

**Impact**: Salinity-related recommendations are approximate. A wilaya might have high salinity from underground salt deposits that our proxy can't detect.

## Monthly resolution

ERA5 climate data is monthly averages. A frost event lasting one night can destroy a crop — but if the monthly average stays above freezing, our simulation misses it.

**Impact**: Frost risk is underestimated. The simulation uses monthly mean temperature as a proxy for minimum temperature, which misses extreme events.

## Compound uncertainties

Each data source has its own error margin. When we multiply 12 stress factors together, errors compound. If each factor has ±10% error, the final score could be off by much more.

**Impact**: The absolute suitability score is less reliable than the **ranking**. "Wheat ranks higher than barley in Setif" is more trustworthy than "wheat scores exactly 0.65 in Setif."

## What this means in practice

Use the system for:
- Comparing crops against each other within a wilaya (rankings)
- Identifying promising crop-wilaya combinations for further investigation
- Understanding WHY a crop might or might not work (the feature drivers)

Don't use it for:
- Making planting decisions without local knowledge
- Predictions in irrigated Saharan wilayas
- Guarantees of success ("the model says 0.8 so it will definitely work")
