# How a Neighbourhood Feels: Mapping Urban Green Supply vs Restorative Immersion

**#30DayMapChallenge // Day 28: Senses: Feeling**  
📖 **Reading time:** ~18 min (~27,000 characters) · 🗺️ **Gallery:** [#30DayMapChallenge 2026](https://gvddool.github.io/projects/30dayMapChallenge-2026/index.html) · 📓 **Code:** [GitHub Gist Notebook](https://gist.github.com/GvdDool/91382372f992466b39f59814b4bd17e8) *(long notebook)*

![Bruges, Belgium: 45-minute walkscape from Station Brugge](images/F00-banner-bruges-walkscape.png)
*Bruges, Belgium: 45-minute walkscape from Station Brugge. Image by the author.*

## Table of Contents

- [The Dual-Axis Framework](#the-dual-axis-framework)
- [How the Data Stack Fits Together](#how-the-data-stack-fits-together)
- [Measuring Spatial Supply (Axis A)](#measuring-spatial-supply-axis-a)
- [Measuring Immersion (Axis B)](#measuring-immersion-axis-b)
- [Day 28: How a Neighbourhood Feels (Bruges, Belgium)](#day-28-how-a-neighbourhood-feels-bruges-belgium)
- [Contrasting Archetypes: Montpellier and Annecy](#contrasting-archetypes-montpellier-and-annecy)
- [Blind Test and Methodological Critique: Arcueil-Cachan](#blind-test-and-methodological-critique-arcueil-cachan)
- [Day 27 (New Tool) and Open Collaboration](#day-27-new-tool-and-open-collaboration)
- [Code and Reproducibility](#code-and-reproducibility)
- [Acknowledgements and Contributions](#acknowledgements-and-contributions)
- [References and Credits](#references-and-credits)

---

**For Day 28 (Senses: Feeling)**, I took on the challenge's most abstract prompt: *how do you map a feeling?* Instead of reducing urban green space to a single score, this Proof of Concept (PoC) asks two questions: (i) What green space is near your block? (ii) Can you actually take a quiet, restorative 30-minute walk from your door? Answering them brought together **Hexagons** (*Day 20*), **OpenStreetMap** (*Day 21*), **Networks** (*Day 24*), **Rasters** (*Day 29*) and a preview of **New Too**l (*Day 27*).

The idea behind the challenge is one map a day, but some topics take longer. This one began before it: I had wanted to map Konijnendijk's **3-30-300** rule since I first learned about its principles, and I had been looking for a way to show its results. The same question came up when I learned about Finland's** 3-30-300** Nature Recommendation by Juho Jäppinen, which asks for visits to nature three times a week, of at least 30 minutes each. A CITIES FORUM post about their guide "*How a Neighbourhood Feels: 10 Principles for Sensory Comfort and Well-being*" then gave me the idea of combining the two into a dual-axis framework, and this year's #30DayMapChallenge theme, **Senses: Feeling**, was the occasion to try it. This write-up is the result.

## The Dual-Axis Framework

**Axis A (Spatial Supply)** builds on Konijnendijk's (*2023*) 3-30-300 rule, which asks for at least three well-established trees in view from every home, at least 30% tree canopy in every neighbourhood, and no more than 300 m to the nearest public green space. Here, the rule is tested for each hexagon: at least three mature-tree canopy cells (10 m) stand in for trees in view, at least 30% of the hexagon is covered by canopy, and a shaded public green space of at least 0.5 ha lies within a 300 m walk.

**Axis B (Behavioural Immersion)** adapts Finland's 3-30-300 Nature Recommendation (*Jäppinen, 2025*), which encourages visiting nature three times a week for at least 30 minutes, to the street network. Research on stress recovery and time spent in nature supports this kind of dose (*Tyrväinen et al., 2014; Hunter et al., 2019; White et al., 2019*). A street is deemed tranquil-green if at least half of its length is shaded or lies within a qualifying park, and it lies outside a 50 m noise buffer around an arterial road. Each hexagon is then tested at three scales: whether at least half of its doorsteps have a tranquil street within 100 m, whether at least 2,500 m of tranquil path lies within a 300 m walk, and whether it connects to a corridor of at least 4,000 m.

**The 3×3 Bivariate Matrix (Sensory Geography)** combines the two axes. On each axis, a hexagon scores Low (none of the three rules met), Partial (one or two met) or Full (all three met). The horizontal axis shows 30-Min Immersion, and the vertical axis shows Spatial Supply, running from *Sensory Deficit* in the bottom left to *Effortless Calm* in the top right.

![Conceptual overview—combining satellite canopy, street & noise networks, and parks & water into Spatial Supply (Axis A) and 30-Minute Immersion (Axis B) to map a neighbourhood's sensory feeling.](images/F01-conceptual-overview.png)
*Conceptual overview—combining satellite canopy, street & noise networks, and parks & water into Spatial Supply (Axis A) and 30-Minute Immersion (Axis B) to map a neighbourhood's sensory feeling.*

---

## How the Data Stack Fits Together

First, a 45-minute pedestrian walkscape at 4 km/h was generated from each city's main railway station using OSMnx and NetworkX (*Networks, Day 24*). This area was then divided into Uber H3 resolution 10 hexagons of approximately 1.3 to 1.5ha each (Hexagons, Day 20), and each hexagon was split into 49 resolution 12 micro-doorsteps, spaced about 9m apart, so that accessibility would not be distorted by a single centroid. In Google Earth Engine, Meta's 1m canopy height (6m or taller) was combined with a Sentinel-2 summer NDVI composite (0.35 or higher) to produce a 10m mature-tree raster (*Rasters, Day 29*). OpenStreetMap (*Day 21*) supplied the footways, parks of 0.5ha or larger, water bodies and the arterial road hierarchy. Hexagons with 50% or more water coverage were excluded before scoring, because open water carries no canopy and would unfairly lower a city's compliance rate.

![End-to-end dual-axis workflow—from a 45-minute railway-station walkscape and water-masked H3 grid to 10 m canopy rasters, tranquil-green street filtering, and the 3×3 sensory matrix.](images/F02-End-to-end-dual-axis-workflow.png)
*End-to-end dual-axis workflow—from a 45-minute railway-station walkscape and water-masked H3 grid to 10 m canopy rasters, tranquil-green street filtering, and the 3×3 sensory matrix.*

**OSMnx and NetworkX (*Networks, Day 24*): **Each PoC area is selected based on its pedestrian network rather than administrative boundaries. Using OSMnx and NetworkX, the walkable street graph (26,506 directed edges) within a 3.3km radius of Station Brugge is mapped, and a Dijkstra isochrone at 4km/h is run to produce the actual 45-minute walkable area. That boundary defines the hexagon grid scored in** Axis A** (Spatial Supply), while for** Axis B** (*Behavioural Immersion*) the same graph directly underpins three network tests: matching over 61,000 micro-doorsteps to the nearest tranquil street within 100m, summing the length of quiet paths accessible within a 300m walk, and measuring connected corridor depth of at least 4,000m (so isolated pocket squares do not count as full greenways).

![The 45-minute pedestrian walkscape isochrone (4 km/h) radiating from Station Brugge.](images/F03-pedestrian-walkscape-isochrone.png)
*The 45-minute pedestrian walkscape isochrone (4 km/h) radiating from Station Brugge.*

***OpenStreetMap (Day 21):*** OpenStreetMap provides the built-environment backbone: pedestrian paths, canals and lakes, public parks (merged and filtered to at least 0.5 ha), and the arterial road hierarchy (motorway, trunk, primary and secondary). A key lesson from the city tests was that network_type='walk' cannot be used for traffic noise, because it removes foot=no roads such as motorways and divided national roads. Querying all OSM highway tags directly via Overpass (758 arterial segments in Bruges) lets the 50 m acoustic exclusion buffer capture the streets and paths exposed to high traffic noise.

![Walk-graph arterials (left) vs. full Overpass highway extraction (right)—restoring foot=no expressways and ring-road barriers (orange) alongside their 50 m acoustic exclusion buffer.](images/F04-highway-extraction.png)
*Walk-graph arterials (left) vs. full Overpass highway extraction (right)—restoring foot=no expressways and ring-road barriers (orange) alongside their 50 m acoustic exclusion buffer.*

**Other OSM Land Use Layers:** Road tags (highway=*) are used for routing, walkscapes, and acoustic buffers. OpenStreetMap also provides two important land-use layers: **green space** and** water**.

- **Green spaces:** Extracted from public park, garden, woodland, and meadow polygons, dissolved into a continuous space of at least 0.5ha, and filtered for established tree cover. As per the** Methodology Workflow** diagram above, they feed into** Rule A3** (park within 300m in Axis A) and** the** tranquil green corridor zone in Axis B. They complement the 10m satellite canopy raster, as the restorative value of a park is greater than that of an isolated green pixel; OSM provides public access, continuity of space, and open recreational ground that canopy height alone can't provide.
- **Water bodies** (canals, rivers, lakes, and basins) are used in** Walkscape & Grid** (see the workflow diagram) to remove any H3 hexagon with** 50% or more water cover** before scoring, and again in** Axis B** to remove micro-doorsteps that fall on water. Removing any hexagon with 50% or more water is necessary, because water cannot be walked on, and since tree canopy and NDVI are the active supply variables, open water cells will have zero canopy and would therefore artificially depress the compliance score of a waterfront city.
***Using Uber H3 Polygons (Hexagons, Day 20):*** Administrative districts vary widely in shape and size across cities, making direct comparisons unreliable. To create a consistent spatial unit, the selected walkscape is converted to an Uber H3 resolution 10 hexagonal mesh (about 1.3–1.5 ha, with edge lengths of 66–76 m), so that every city is divided into the same geodesic neighbourhood unit; Bruges contains 1,324 raw cells. OSM water bodies are overlaid, and the 11 cells that are at least 50% water, including areas around Minnewater and the northern docks, are excluded so that water does not reduce green-supply scores. For the Axis B doorstep rule, each resolution 10 cell is subdivided into 49 H3 resolution 12 children, spaced about 9 m apart, so the result isn’t biased by a single centroid.

![H3 Resolution 10 tessellation over Bruges with ≥ 50% water-covered cells masked out before scoring.](images/F05-H3-Resolution.png)
*H3 Resolution 10 tessellation over Bruges with ≥ 50% water-covered cells masked out before scoring.*

***How Green is the Neighbourhood (Rasters, Day 29):*** Not every city stores street trees systematically in OSM, but fortunately we can use satellite data in Google Earth Engine (GEE) to estimate canopy cover***.*** The GEE catalogue includes many data sources, but here Meta's 1 m Canopy Height product (crowns at least 6 m tall) was combined with a Sentinel-2 summer 2024 NDVI composite; a threshold of 0.35 keeps active summer foliage and excludes non-vegetative objects such as buildings, and the result was resampled to a binary 10m mature tree-crown raster. The 10m pixels were converted to vectors and buffered by 15m to represent street-corridor shade, which links the satellite data to the real streetscape. For Bruges, 79.8% of blocks have at least three canopy cells, but only 11.8% meet the 30% canopy cover rule.

![10m mature tree crown raster (Meta ≥ 6m + Sentinel-2 NDVI ≥ 0.35) overlaid on Bruges' H3 grid and waterways.](images/F06-mature-tree-crown-raster.png)
*10m mature tree crown raster (Meta ≥ 6m + Sentinel-2 NDVI ≥ 0.35) overlaid on Bruges' H3 grid and waterways.*

---

## Measuring Spatial Supply (Axis A)

By combining the 10m canopy raster with the OSM park layer, we can check each of Konijnendijk’s 3-30-300 rules separately before merging them into one supply score:

- **Rule A1 — ≥ 3 Mature Trees in View:** A hexagon passes if it has at least three 10m mature canopy cells (each with at least 20% crown cover, 6m tall, and summer NDVI of 0.35 or more). This acts as a proxy for upper-floor visibility: if three mature tree cells are in a ~1.4ha neighbourhood hex, greenery is generally visible. If not, it’s a clear local deficit, and the hexagon is put in the lowest class.
- **Rule A2 — ≥ 30% Canopy Cover:** At least 30% of the hexagon’s 10m raster cells must have mature canopy. Since these measures established summer crown density, not just scattered street trees, it’s the toughest test in European urban cores.
- **Rule A3 — ≤ 300m to a Shaded Public Green Space:** Nearby OSM park, garden, woodland, and meadow parcels are merged into continuous areas of at least 0.5ha and filtered to need at least 25 mature canopy cells (2,500m² of shade), so treeless lawns are left out. A hexagon meets the rule if its centroid is within 300m of the nearest qualifying park’s boundary.
These rules are adaptations, used here as a concept to test whether a neighbourhood can be classified with minimal public data, not as a strict implementation of the guideline. Applied to Axis A in Bruges, three or more mature canopy cells (79.8% of blocks) and a shaded park within 300 m (80.5%) are common, so the main filter is the 11.8% of blocks that reach 30% canopy cover.

![ Axis A spatial supply breakdown across Bruges, including OSM qualifying public green spaces (≥ 0.5 ha, bottom-left).](images/F07-AxisA-spatial-supply.png)
*Axis A spatial supply breakdown across Bruges, including OSM qualifying public green spaces (≥ 0.5 ha, bottom-left).*

---

## Measuring Immersion (Axis B)

As with Axis A, these rules are adaptations, used here as a concept to test whether a neighbourhood can be classified with minimal public data, not as a strict implementation of the Finnish recommendation. To move from measuring tree presence to measuring the walking experience, we convert the 10m canopy raster to vectors, buffer it by 15m for street-corridor shade, merge it with qualifying parks, and then clip it with the 50m arterial noise buffer (using the full OSM highway hierarchy).

A walkable street counts as tranquil-green only if at least half its length is in that quiet, shaded area. This forms the basis for the three network tests:

- **Rule B1 — 3×/Week Habit Friction (***Micro: Doorstep Scale***):** Each H3 resolution 10 hexagon is split into 49 H3 resolution 12 micro-doorsteps (~9 m spacing, water points removed). A hexagon passes if at least 50% of its doorsteps can reach a tranquil-green street within a 100 m walk, which avoids the artefact of single-centroid snapping.
- **Rule B2 — 30-Minute Immersion Capacity (***Meso: 300 m Catchment***):** From each hexagon centroid, we trace every walkable street reachable within a 300 m network walk and sum the length of tranquil-green edges within that area. A hexagon passes if at least 2,500 m of tranquil path is reachable, the length of a 30-minute walk at 4–5 km/h. This measures available path length, not an actual route.
- **Rule B3 — 300-Minute Corridor Depth (***Macro: Connected Greenway***):** Isolating the tranquil-green subgraph across the whole walkscape, we measure the total length of each connected component. A hexagon passes only if it feeds into a continuous tranquil corridor of at least 4,000 m, which separates isolated residential pockets from genuine greenways such as the Bruges Vesten canal ramparts.
In Bruges, 70.8% of blocks have doorstep access within 100 m (B1), 84.4% have enough tranquil path for a 30-minute walk (B2), and 57.3% connect to a continuous greenway of at least 4 km (B3). 40.1% of blocks meet all three, which is the full Axis B compliance across the walkscape.

![ Axis B Behavioural Immersion breakdown across Bruges, including OSM qualifying public green spaces (≥ 0.5 ha, bottom-left).](images/F08-AxisB-behavioural-immersion.png)
*Axis B Behavioural Immersion breakdown across Bruges, including OSM qualifying public green spaces (≥ 0.5 ha, bottom-left).*

---

## Day 28: How a Neighbourhood Feels (Bruges, Belgium)

![ Day 28: How a Neighbourhood Feels (Bruges, Belgium)](images/F09-How-Neighbourhoods-Feel-hero.png)
*Day 28: How a Neighbourhood Feels (Bruges, Belgium)*

Looking outwards from Station Brugge, the 45-minute walkscape shows the difference between ordinary greenery and dense tree cover. Most blocks pass the tests for three mature canopy cells and a shaded park within 300m, but only a few reach 30% canopy, so the canopy rule remains the main challenge, even in a city that is already green and walkable.

On Immersion, most blocks pass at least two of the three tests (a quiet, shaded street within 100 m of the doorstep, enough tranquil path for a 30-minute walk, and a connection to a long greenway), but only 40.1% pass all three. The historic brick fabric mostly falls into Transitional Balance, with Green Corridor Access circling the shaded Vesten canal ramparts and the outer green belt. Effortless Calm appears where the mature rampart woodland meets the continuous waterside paths, and Sensory Deficit is rare, occurring only at a few road junctions.

The map suggests that Bruges feels calm mainly because of its continuous ring of largely traffic-free canal ramparts, not because of dense street-level canopy.

```text
BRUGES 45-MIN WALKSCAPE (Station Brugge)
1,313 hexagons · 26,506 street edges (30.2% tranquil-green)

Axis A — Spatial Supply (11.2% pass all three)
· A1: 3+ mature canopy cells    79.8%
· A2: 30% canopy cover          11.8%
· A3: Shaded park within 300 m  80.5%

Axis B — Immersion (40.1% pass all three)
· B1: Doorstep green access     70.8%
· B2: 30-minute walk capacity   84.4%
· B3: Corridor depth            57.3%

Sensory Geography (main classes)
· Transitional Balance: historic brick fabric         46.7%
· Green Corridor Access: Vesten ramparts, green belt  31.5%
· Effortless Calm: mature woodland meets water        7.5%
· Sensory Deficit: heavy road junctions               0.6%
```

---

## Contrasting Archetypes: Montpellier and Annecy

To see whether the framework works for different city types, the same process was applied to Montpellier, which has a compact Mediterranean stone centre, and Annecy, an Alpine lake town surrounded by forested slopes.

Montpellier's dense limestone streets have little overhead canopy. L'Écusson, the car-free historic centre, and the Rives du Lez greenway give just over half the walkscape (50.3%) full 30-minute immersion. Effortless Calm is rare (4.6%), and the multi-lane boulevards and railway areas south of the station have the highest level of Sensory Deficit in the PoC (2.3%).

Annecy scores highest of the three cities on both supply (16.7%) and Immersion (56.3%). Effortless Calm increases sharply where the wooded slopes of Le Semnoz and the lakeside parks, like Le Pâquier and Jardins de l'Europe, meet the city. At 14.1%, it is almost twice as high as in Bruges and three times as high as in Montpellier. In all three cities, most blocks do not reach 30% canopy on their own. Green Corridor Access is a common pattern (31.5% to 45.0% of blocks), where less-shaded or mineral areas are well connected to calmer spots.

![ Side-by-side comparison of 45-minute walkscapes in Annecy (left, 14.1% Effortless Calm) and Montpellier (right, 4.6% Effortless Calm), highlighting how Alpine forest-edge access contrasts with a dense Mediterranean stone core.](images/F10-Side-by-side-comparison.png)
*Side-by-side comparison of 45-minute walkscapes in Annecy (left, 14.1% Effortless Calm) and Montpellier (right, 4.6% Effortless Calm), highlighting how Alpine forest-edge access contrasts with a dense Mediterranean stone core.*

```text
CROSS-CITY COMPARISON (45-Min Walkscapes)

Montpellier (Gare Saint-Roch · 1,361 hexagons)
• Full supply (Axis A): 6.0%
• Full immersion (Axis B): 50.3%
• Effortless Calm: 4.6%
• Sensory Deficit: 2.3% (highest in the PoC)

Annecy (Gare d'Annecy · 1,195 hexagons)
• Full supply (Axis A): 16.7%
• Full immersion (Axis B): 56.3%
• Effortless Calm: 14.1% (nearly 2× Bruges, 3× Montpellier)

Pattern Across the 3 Cities (Bruges, Montpellier, Annecy)
• Green Corridor Access: 31%–45% of hexagons
```

---

**How to read the 9-square matrix:** To read the 9-square matrix, look from left to right for Immersion and from bottom to top for supply:

- **Top-Right (Deep Emerald) — Effortless Calm:** Full 3-30-300 supply and full 30-minute tranquil immersion.
- **Middle right (Meadow Green) — Green Corridor Access:** Partial supply (some canopy and a nearby park, but under 30% canopy cover), linked to a full 30-minute immersion. That pattern is present in all three cities (Bruges 31.5%, Annecy 41.3%, Montpellier 45.0%).
- **Middle Centre (Mint-Sage) — Transitional Balance:** Partial supply and partial immersion, typical of a fairly quiet residential street or historic centre.
- **Bottom right (Amber) — Gateway Blocks:** The block has very little canopy and no qualifying park within 300 m, but it connects to a quiet, continuous walking network, such as canal or river paths.
- **Top left (Cerulean) — Fragmented Green:** There is a good deal of local canopy, but traffic and/or severed footpaths break up the quiet walks.
- **Bottom left (Warm Stone) — Sensory Deficit:** Low supply and low immersion, ranging from 0.6% to 2.3% across the three cities.
*The remaining edge cells—Emerging Walkability in apricot, Shaded Neighbourhood in teal, and Low-Immersion Partial in sky blue—show transitional mixes between these main states.*

---

## Blind Test and Methodological Critique: Arcueil-Cachan

To see how the model matches real daily experience, I did a blind test starting from **Gare d’Arcueil-Cachan (RER B)** in the dense inner suburbs south of Paris. Unlike the historic centre of Bruges or the alpine lakefront of Annecy, this area is a complex metropolitan patchwork. Quiet, tree-lined *pavillonnaire* side streets, local parks, and regreening projects like the Bièvre-Lilas greenway sit right next to major barriers such as the Boulevard Périphérique in the north, the A6 motorway along the east, and the RD 920 running through the middle of the walkscape. Even with these barriers, its fine network of side streets gives Arcueil-Cachan the densest walkable street network of all four cities tested in this proof of concept (59,378 directed edges). This likely contributes to *Green Corridor Access* being even higher here, at 52.3% of hexagons, compared to Bruges (31.5%), Annecy (41.3%) and Montpellier (45.0%).

![ Day 28: How a Neighbourhood Feels (Arcueil-Cachan, France)](images/F11-How-Neighbourhoods-Feel.png)
*Day 28: How a Neighbourhood Feels (Arcueil-Cachan, France)*

```text
ARCUEIL-CACHAN 45-MIN WALKSCAPE (Gare d'Arcueil-Cachan)
1,373 hexagons · 59,378 street edges (33.7% tranquil-green)

Axis A — Spatial Supply (6.1% pass all three)
· A1: 3+ mature canopy cells    92.6%
· A2: 30% canopy cover          10.1%
· A3: Shaded park within 300 m  60.1%

Axis B — Immersion (57.6% pass all three)
· B1: Doorstep green access     72.8%
· B2: 30-minute walk capacity   96.5%
· B3: Corridor depth            75.7%

Sensory Geography (main classes)
· Green Corridor Access: quiet residential streets         52.3%
· Transitional Balance: denser, arterial-flanking blocks   36.9%
· Effortless Calm (PoC low)                                4.5%
· Sensory Deficit (PoC low)                                0.1%
```

Testing on streets I actually walk surfaced four lessons that no global benchmark catches automatically:

- **The foot=no highway trap.** Extracting arterial roads from OSMnx’s walk network omitted foot=no carriageways, so the A6 motorway and divided stretches of the RD 920 near La Vache Noire vanished from the 50m noise buffer, inflating Axis B to 82.1%. Querying the full OSM highway hierarchy via Overpass restored them and brought it to 57.6%.
- **The French cemetery blind spot.** On the map, the 61.5ha *Cimetière Parisien de Bagneux*, on the **western edge**, appears as a gap, treated like the nearby military base, even though it has walkable paths and tree cover. OpenStreetMap tags it landuse='cemetery' rather than leisure='park', and in Greater Paris, tree-lined cemeteries double as public green space. Whether a cemetery is restorative, though, depends on the person and the place: I don’t know how peaceful any given one feels, and no two are alike, so I excluded cemeteries from the model instead of assuming they contribute to a quieter state of mind. Local knowledge can flag an area’s importance, but without a rule change, it stays a blind spot.
- **The suburban zig-zag fallacy.** Arcueil-Cachan scores 96.5% on the 30-minute rule because low-density residential streets with garden trees pack a lot of road length into a small radius, yet nobody walks 30 minutes in zigzags across identical streets. Requiring half a walk inside car-free parks, as in Finland’s boreal forests, would fail in almost every European city. Here, quiet, tree-lined side streets connect front doors to local, smaller parks and the few pockets of Effortless Calm.
- **A possible future improvement is a flow filter.** By adding a turn-angle penalty, borrowed from pedestrian modelling, the tool could penalise routes that require frequent 90-degree street-grid turns and give full credit to smooth, continuous paths like canal towpaths, river promenades, and greenway corridors. This is an idea to explore in a future version of the tool.

---

## Day 27 (New Tool) and Open Collaboration

This pipeline is a working prototype, with the notebook and reproducible workflow available in the repository. If you work in urban forestry, pedestrian mobility, environmental psychology, or civic planning and would like to test, adapt, or refine this dual-axis method, especially on local OSM tagging conventions or the angular flow filter, I would be happy to collaborate.

Besides the improvements mentioned earlier, here is what the tool can already do today and how it can scale:

- What it delivers today (A Station-to-Greenway Walk Guide): Anchoring at the main railway station turns the map into a practical green city-walk guide, showing visitors arriving by train which routes lead out of the station through the quietest, greenest blocks.
- Where it scales next (City-Wide Assessment): Each walkscape currently covers 45 minutes from a single station, so the results describe the station-centred core, not the whole municipality. Hexagons near the outer perimeter also have their outward walking reach clipped at the boundary. Extending the H3 grid across the full municipal boundary with a padded network buffer would make this prototype an unbiased city-wide assessment.

## Code and Reproducibility

The full Python notebook (Day28_senses_feeling-shared.ipynb) is available as a GitHub Gist:

https://gist.github.com/GvdDool/91382372f992466b39f59814b4bd17e8

---

## Acknowledgements and Contributions

I designed, calibrated and ground-truthed this project, and I take responsibility for its content. I used Google Antigravity with Gemini 4 Hydrogen (Google) as a Python coding assistant for the pipeline, and for general AI assistance in editing the text and preparing the article images from my own material.

## References and Credits

### Frameworks and Challenge

- Konijnendijk, C. C. (2023). Promoting health and well-being through urban forests – Introducing the 3-30-300 rule. Journal of Forestry Research, 34, 821–830. https://doi.org/10.1007/s11676-022-01523-z
- Jäppinen, J. (2025). The 3–30–300 Nature Recommendation (3–30–300-luontosuositus). Meijän polku, Finland. https://www.meijanpolku.fi/3-30-300-nature-recommendation/
- Tjukanov, T. Creator of the #30DayMapChallenge https://30daymapchallenge.com/

### Data Sources and Open-Source Tools

- Tolan, J., Yang, H.-I., Nosarzewski, B., et al. (2024). Very high resolution canopy height maps from RGB imagery using self-supervised vision transformer and convolutional decoder trained on Aerial Lidar (Meta & World Resources Institute). Remote Sensing of Environment, 300, 113888. https://doi.org/10.1016/j.rse.2023.113888
- European Space Agency (ESA) / Copernicus Sentinel-2 Surface Reflectance, processed in Google Earth Engine.
- OpenStreetMap contributors (pedestrian networks, parks, water bodies, and arterial road hierarchy), queried via Overpass API.
- Boeing, G. (2025). Modeling and Analyzing Urban Networks and Amenities with OSMnx. Geographical Analysis, 57(4), 567–577. https://doi.org/10.1111/gean.70009
- Hagberg, A. A., Schult, D. A., & Swart, P. J. (2008). Exploring network structure, dynamics, and function using NetworkX. Proceedings of the 7th Python in Science Conference (SciPy 2008), 11–15.
- Uber Technologies (Isaac Brodsky & contributors). H3: Hexagonal Hierarchical Spatial Index.
