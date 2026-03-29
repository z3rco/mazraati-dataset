# 3. Where does our data come from?

Every number in our system has a source. Here's where each type comes from and why we trust it.

## Climate: ERA5-Land

Imagine a grid covering the entire Earth, with a weather station every 9 kilometers. That's ERA5. It's not actual weather stations — it's a "reanalysis" product from the European Centre for Medium-Range Weather Forecasts (ECMWF). They take real observations from weather stations, satellites, weather balloons, and ships, then run a physics simulation of the atmosphere to fill in the gaps.

**What we get**: Monthly temperature, dewpoint (humidity), precipitation, soil moisture, evaporation, solar radiation, wind speed, and vegetation cover.

**How far back**: 1950 to 2025. That's 76 years of monthly data for every wilaya.

**Why it matters**: 76 years means we see droughts, wet years, heat waves, cold snaps — the full range of what a farmer might face.

## Rainfall: CHIRPS

CHIRPS is a satellite rainfall product at 5km resolution. It combines infrared satellite imagery (cold cloud tops = rain) with actual rain gauge measurements on the ground.

We use CHIRPS as a cross-check against ERA5 rainfall. When two independent sources agree, we're more confident.

## Soil: ISRIC SoilGrids

A global map of soil properties at 250-meter resolution. Built from hundreds of thousands of soil samples worldwide, then interpolated using machine learning.

**What we get**: pH, nitrogen content, clay percentage, organic carbon — for every point in Algeria.

Think of it as a blood test for the soil. pH tells you if the soil is sweet or sour. Nitrogen tells you if it's well-fed. Clay tells you how it handles water.

## Elevation: SRTM

The Shuttle Radar Topography Mission flew on the Space Shuttle in 2000 and mapped the elevation of 80% of Earth's land surface at 90-meter resolution.

**Why elevation matters**: A wilaya at 1,500m altitude has completely different growing conditions than one at sea level, even if they're only 100km apart. Many crops have altitude ceilings.

## Crop production: FAOSTAT

The Food and Agriculture Organization of the United Nations collects crop production data from every country. Algeria reports how many tonnes of wheat, barley, potatoes, etc. it produces each year.

This gives us the **national** picture — but not the wilaya-level detail.

## Wilaya-level yields: MADR SERIE-B

The Ministry of Agriculture publishes "SERIE-B" reports with crop areas, production, and yields for each of Algeria's 48 wilayas. We extracted data from PDF documents covering 2016-2019.

This is the most valuable data we have — it tells us what **actually grows where**. But it's also the oldest (5+ years stale).

## Market prices: MADR + WFP

Daily retail prices from the Ministry of Agriculture's price bulletins (2024), plus the World Food Programme's price monitoring database (2015-2026).

If a crop grows well but nobody buys it, it's not a good recommendation. Market data adds the economic dimension.

## Crop requirements: EcoCrop + Scientific papers

EcoCrop is an FAO database of 2,570 plant species with basic requirement ranges — what temperatures, rainfall, and pH each crop tolerates.

But EcoCrop gives textbook values, not field-tested ones. So we also downloaded 75,000 paper abstracts and 35,000 full-text research papers, then used an AI to extract precise, experiment-backed numbers. More on this in lessons 15-17.

## How much data is that?

| Source | Volume |
|--------|--------|
| ERA5 monthly climate | 43,776 records (48 wilayas × 76 years × 12 months) |
| CHIRPS rainfall | 120 monthly raster files (10 years) |
| SoilGrids | 4 raster files at 250m resolution |
| FAOSTAT production | 3,153 national records (131 crops, 24 years) |
| MADR wilaya yields | 5,509 records (48 wilayas, 42 crops, 4 years) |
| Market prices | 5,200+ price observations |
| EcoCrop | 2,570 species |
| Scientific papers | 110,000+ papers |

All of this gets combined, cleaned, and fed into the system.
