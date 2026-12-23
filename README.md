# Indonesia Province Clustering

Groups Indonesia's 34 provinces into three clusters based on poverty, expenditure, and the Human Development Index (HDI), using data from Statistics Indonesia (BPS) for 2010 to 2023. The results are shown in an interactive dashboard.

[Dashboard](https://indonesia-province-clustering.vercel.app/) | [Report](https://portfolio-ilham.vercel.app/files/reports/Indonesia_Welfare_Clustering_Report.pdf) | [Notes (in Indonesian)](https://portfolio-ilham.vercel.app/publications/indonesia-provinces-clustering)

![Dashboard with national averages, cluster filter, and map](docs/dashboard-1.jpg)
![Map filtered to one cluster](docs/dashboard-2.jpg)
![Average profile of each cluster and the national trend](docs/dashboard-3.jpg)

## Results

| Cluster | Provinces | Poverty (%) | Expenditure (million Rp) | HDI |
| :--- | :--- | ---: | ---: | ---: |
| 0 | Bali, DI Yogyakarta, DKI Jakarta, Kalimantan Timur, Kepulauan Riau | 6.95 | 13.87 | 76.15 |
| 1 | The other 26 provinces | 10.79 | 9.82 | 68.89 |
| 2 | Nusa Tenggara Timur, Papua, Papua Barat | 25.19 | 7.17 | 61.54 |

The Silhouette Score is highest at three clusters (0.474). Values are simple averages of the provinces, so they differ from the population-weighted national figures published by BPS.

In 200 repeated runs, the five provinces in cluster 0 always stayed together, and so did the three in cluster 2. Maluku sits on the edge and joined cluster 2 in 125 of them. HDI already includes expenditure, so the two indicators overlap. Without expenditure, cluster 2 stays the same but the line between clusters 0 and 1 moves.

## Data

`public/data/data_provinsi_gabungan.csv` combines four BPS tables: poverty, adjusted expenditure per capita, HDI, and expected years of schooling. Schooling is included for reference and isn't used in the clustering.

- Poverty uses the March figure of each year
- HDI uses the BPS series based on the 2010 census
- Papua and Papua Barat follow the boundaries before the 2022 split
- Kalimantan Utara has no data before 2013, and no poverty data before 2015, so those years are empty

`peta_indonesia.geojson` is a simplified version of the province boundaries (about 200 m tolerance), which brings the file from 170 MB down to 1.9 MB.

## Method

1. Average each indicator by province over the available years
2. Standardize the averages with Z-scores
3. Compare 2 to 10 clusters with the Elbow Method and the Silhouette Score
4. Run K-Means with three clusters
5. Check the result with repeated runs, Ward clustering, yearly data, and fewer indicators

All five steps are in `analysisCode.ipynb`.

## Running it

The dashboard uses Next.js, Recharts, and Leaflet, and needs Node.js 18 or later:

```bash
npm install
npm run dev
```

The notebook needs Python 3:

```bash
pip install -r requirements.txt
jupyter notebook analysisCode.ipynb
```

Start from Tahap 2. Tahap 1 merges the raw BPS files, which aren't included here.

## Contact

Ilham Dicky Darmawan, [ilham.dicky.darmawan@gmail.com](mailto:ilham.dicky.darmawan@gmail.com), [LinkedIn](https://www.linkedin.com/in/ilham-dicky-darmawan)
