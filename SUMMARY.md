# Project Summary: Data Visualization with Matplotlib & Seaborn

## Dataset Overview
- **Source:** Seaborn `penguins` dataset (Palmer Penguins).
- **Original size:** 344 rows and 7 columns (`species`, `island`, `bill_length_mm`, `bill_depth_mm`, `flipper_length_mm`, `body_mass_g`, `sex`).
- **Missing values:** 2 rows were missing all 4 numerical body measurements, and 11 rows were missing `sex`.
- **Handling:** Rows with missing values were dropped (`dropna()`), leaving **333 complete rows** for consistent analysis and plotting.

## Key Chart Takeaways
1. **Penguin Count by Species:** Adelie is the most common species (146), followed by Gentoo (119) and Chinstrap (68) in the cleaned dataset.
2. **Average Body Mass by Species:** Gentoo penguins are much heavier on average (~5,092 g) than Adelie (~3,706 g) and Chinstrap (~3,733 g).
3. **Body Mass Distribution:** Body mass is right-skewed, ranging from 2,700 g to 6,300 g, with most penguins between 3,300 g and 4,200 g and a heavier group above 4,700 g.
4. **Flipper Length Distribution:** Flipper length is bimodal, peaking around 190 mm and 215 mm.
5. **Body Mass by Species (Box Plot):** Gentoo's lower quartile sits above the medians of both Adelie and Chinstrap.
6. **Flipper Length by Species (Box Plot):** Gentoo penguins have noticeably longer flippers (~216 mm median) with minimal overlap with Adelie and Chinstrap.
7. **Flipper Length vs. Body Mass:** Longer flippers strongly associate with higher body mass across all three species, with Gentoo forming a distinct upper-right cluster.
8. **Bill Length vs. Bill Depth:** Bill dimensions cleanly separate the three species into distinct clusters (Adelie: short/deep; Gentoo: long/shallow; Chinstrap: long/deep).
9. **Correlation Heatmap:** Flipper length and body mass have the strongest positive correlation (`r = 0.87`), while bill depth and body mass show a moderate negative correlation (`r = -0.47`) when all species are combined.

## Conclusion
Gentoo penguins stand out as the largest species in body mass and flipper length, while bill dimensions effectively distinguish all three species. Importantly, **correlation does not prove causation**: flipper length and body mass are strongly correlated (`r = 0.87`) because both scale together with overall body size and species-level biology, not because one directly causes the other.
