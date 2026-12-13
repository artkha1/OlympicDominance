# Olympic Geospatial Dominance Analysis

## Background and Objective
Olympic medal tables rank countries, so we tend to think of Olympic success as a national achievement. But many of the things behind it, like coaching traditions, climate, training systems and sporting culture, are shared across borders. Kenya and Ethiopia in distance running and the Nordic countries in cross-country skiing are obvious examples. If success in a sport is really regional, the sport is less open to the rest of the world than the medal table makes it look.

My question was: which Olympic sports are dominated by a single country or region, and does that dominance form spatial clusters? I looked at the 17 Summer and Winter Games from 1992 to 2022.

This project was originally done for GGIS (Geographic Information Science and Systems) classes at the University of Illinois Urbana-Champaign.

## Tools Used
- Jupyter Notebooks
- Python
   - pandas
   - geopandas
   - matplotlib
   - libpysal
   - esda

## Methodology
1. **Prepare the data.** Rebuild medal counts for the 17 Games from 1992 to 2022 from athlete-level Olympedia results: count each team medal once, match Olympic NOC codes to Natural Earth country codes, keep zero-medal countries, and group events into 16 sport groups.
2. **Measure dominance.** For each sport group, calculate the top country's medal share, the Herfindahl-Hirschman Index (HHI) and the effective number of countries $N_{eff} = 1/HHI$.
3. **Define neighbors.** Reproject to an equal-area projection and link countries with a **300 km buffer + spatial join**, so that island nations such as Jamaica and Japan still have neighbors. Compare with Queen contiguity and 5-nearest-neighbor weights, and test a version that keeps only each country's largest polygon (to remove overseas territories).
4. **Test for clustering.** Global Moran's I and Local Moran's I (LISA) on log(1 + medals) and log(1 + medals per 10 M people), with 999 permutations.
5. **Test the effect of scale.** Dissolve countries into UN subregions and recalculate dominance (the modifiable areal unit problem, MAUP).
6. **Check robustness.** Benjamini-Hochberg false-discovery-rate correction of the LISA p-values, and LISA rerun with the alternative weights.

## 5. Conclusions and Results

* **Dominance.** The racket sports stand out: China won 53% of table tennis and 39% of badminton medals, as concentrated as if only three to five equal countries had shared them. Winter sports, athletics and swimming form a middle group. Boxing, weightlifting, rowing, wrestling, judo and shooting are the most open ($N_{eff}$ 14-19).
* **Clustering.** Medal success clusters in 15 of 16 groups (global Moran's I positive and significant everywhere except water polo). Table tennis (East Asia), wrestling (a belt from Eastern Europe through the Caucasus and Iran to Japan), cross-country skiing (Scandinavia and the Alps), ice hockey (the northern rim) and shooting (Europe) are the most clustered.
* **Dominance $\neq$ clustering.** Wrestling, boxing and shooting have no dominant country yet are clearly clustered, because a contiguous region shares their success. Sprints and swimming are the opposite: dominated by the USA but only moderately clustered, with Jamaica and Australia as winners whose neighbors rarely win.
* **Scale and method matter.** Aggregating to UN subregions made every sport look more dominated and turned "open" sports such as judo, rowing and weightlifting into regionally concentrated ones (MAUP). KNN weights gave weaker clustering for counts in every group and usually agreed on only a quarter to a half of the local hotspots. After correcting for multiple testing, hotspots in cross-country skiing, shooting, water polo and table tennis held up, while most running and ice hockey hotspots did not. Keeping only each country's largest polygon (grey bars) does what it was meant to do for countries like France and the Netherlands, whose territories in the Americas no longer give them neighbors, but also cuts legitimate links like Japan-Russia and South Korea-China, and increases the number of isolates. As a result China, Japan, South Korea and the USA drop out of several hotspots. Agreement with the main weights is high in most groups (Jaccard 0.8-1.0) but low for badminton (0.29) and sprints (0.46). A better rule would drop only *distant* polygon parts instead of every minor part.

Overall, Olympic dominance is strongly geographic. A few sports belong to a single country, but most "dominance" is really regional, and the most robust regional hotspots are East Asian racket sports, Nordic skiing, European shooting and the wrestling belt across Eurasia.


Main cluster map
![Main Cluster Map](output.png)


More methodology details, results, plots, limitations, and next steps can be found in the notebook in this repo.
