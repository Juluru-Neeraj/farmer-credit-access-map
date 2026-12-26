# Farmer Credit Access Map

## Problem
Some districts may get much less farm credit than others, and total loan amounts hide this.
This project compares farm credit across Maharashtra's districts to find possibly
under-served regions. It can help banks and planners decide where to focus outreach.

## Data
- Farm credit: RBI BSR-1, Table 3.9, March 2026 (direct finance)
- Farm holdings: Agriculture Census 2015-16, from the Statistical Abstract of Maharashtra, Table 12.13
- District boundaries: udit-001/india-maps-data

## Method
I matched district names across the credit, holdings and map files, and combined the two
Mumbai districts. Coverage is the number of direct farm loan accounts per 100 farm holdings.
I also calculated the average loan size per account. K-means clustering on these two measures
grouped the districts into 5 clusters (silhouette score 0.49).

**Tools:** Python, pandas, GeoPandas, Matplotlib, Plotly, scikit-learn

## Results
![Coverage map](map_coverage.png)
![Cluster map](map_clusters.png)

- Gadchiroli, Gondia, Bhandara and Chandrapur have both few loans and small loans
  (about 20-23 accounts per 100 holdings, ₹1.2-1.6 lakh each).
- Sindhudurg, Ratnagiri, Palghar and Raigad have the lowest coverage (below 20),
  but larger loans (₹2.3-2.7 lakh).
- Pune has the most farm credit in total, but its coverage is only about 48.

## Limitations
- Cooperative bank loans are not included.
- Holdings data is from 2015-16, credit data from 2026.
- One person can hold several loan accounts, so coverage is not the share of farmers with loans.
