# Uncovering Development Patterns Across Indonesia (2010-2023): A Clustering Analysis

![Next JS](https://img.shields.io/badge/Next-black?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

![Dashboard with national averages, cluster filter, and map](docs/dashboard-1.jpg)
![Map filtered to one cluster](docs/dashboard-2.jpg)
![Average profile of each cluster and the national trend](docs/dashboard-3.jpg)

An end-to-end data science project that clusters Indonesia's 34 provinces based on their development and welfare profiles. Results are presented through an interactive web dashboard built from scratch.

**[View Live Dashboard](https://indonesia-province-clustering.vercel.app/)** | **[Read the Full Paper](https://portfolio-ilham.vercel.app/files/reports/Indonesia_Welfare_Clustering_Report.pdf)**

---

## Table of Contents
- [About The Project](#about-the-project)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Analysis Workflow](#analysis-workflow)
- [Getting Started](#getting-started)
- [Results & Findings](#results--findings)
- [Contact](#contact)

---

## About The Project

This project segments Indonesia's 34 provinces based on their socio-economic welfare characteristics. Using official statistics from BPS (Statistics Indonesia) for 2010-2023, it groups provinces into clusters with similar development profiles.

The output is an interactive dashboard where users can explore each cluster's profile, compare clusters, and see how uneven socio-economic conditions are across the country.

## Key Features

- **Interactive choropleth map**: colors each province by its assigned cluster, with tooltips on hover.
- **Dynamic filtering**: narrow the map down to specific clusters, with matching provinces highlighted in real time.
- **Comparative charts**: bar, pie, and line charts to compare cluster profiles and track trends over time.
- **Responsive layout**: works across mobile and desktop screen sizes.

## Tech Stack

This project spans two disciplines: data analysis and web development.

| Category | Technologies Used |
| :--- | :--- |
| **Data Analysis** | `Python`, `Pandas`, `GeoPandas`, `Scikit-learn`, `Matplotlib`, `Seaborn` |
| **Frontend Dashboard** | `Next.js`, `React`, `TypeScript`, `Tailwind CSS`, `Recharts`, `React-Leaflet` |

## Analysis Workflow

1. **Data collection & cleaning**: merged and cleaned 5 datasets from BPS to handle inconsistencies. Poverty uses the March figure of every year, HDI uses the BPS series based on the 2010 census, and Papua and Papua Barat follow the boundaries before the 2022 split. Kalimantan Utara has no HDI, expenditure, or schooling data before 2013 and no poverty data before 2015, so those years are left empty.
2. **Standardization**: scaled features before modeling.
3. **Optimal cluster determination**: used the Elbow Method to narrow the range to 3 or 4, then the Silhouette Score, which peaks at 3 clusters.
4. **K-Means modeling**: grouped the 34 provinces into 3 clusters.
5. **Cluster interpretation**: analyzed each cluster's profile.

## Getting Started

To run this project locally, follow these steps.

### Prerequisites

- [Node.js](https://nodejs.org/en/) (v18 or later recommended)

### Installation

1. Clone the repository:
    ```bash
    git clone https://github.com/ilhamdickyd/indonesia-province-clustering
    cd indonesia-province-clustering
    ```

2. Install dependencies:
    ```bash
    npm install
    ```

3. Run the development server:
    ```bash
    npm run dev
    ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

### Running the analysis

The notebook `analysisCode.ipynb` runs from the repository folder with Python 3:

```bash
pip install -r requirements.txt
jupyter notebook analysisCode.ipynb
```

Start from **Tahap 2**, which reads the merged data in `public/data/data_provinsi_gabungan.csv`. Tahap 1 merges the raw BPS files, which are not included here, so those three cells only show their original output.

## Results & Findings

| Cluster | Provinces | Poverty (%) | Expenditure (million Rp) | HDI |
| :--- | :--- | ---: | ---: | ---: |
| 0 | Bali, DI Yogyakarta, DKI Jakarta, Kalimantan Timur, Kepulauan Riau | 6.95 | 13.87 | 76.15 |
| 1 | The other 26 provinces | 10.79 | 9.82 | 68.89 |
| 2 | Nusa Tenggara Timur, Papua, Papua Barat | 25.19 | 7.17 | 61.54 |

The Silhouette Score peaks at 3 clusters (0.474). Values are simple averages of the provinces, so they differ from the population-weighted national figures published by BPS.

**How stable the result is.** Across 200 runs with different starting points, the five provinces in cluster 0 always stay together, and so do the three in cluster 2. The provinces that move are the ones near the edge, mainly Maluku, which joins cluster 2 in 125 runs. HDI already includes expenditure, so the two indicators overlap. Without expenditure, cluster 2 stays the same but the line between clusters 0 and 1 moves.

**Map file.** The original province boundaries were 170 MB. `peta_indonesia.geojson` is a simplified version (about 200 m tolerance, 1.9 MB), so the dashboard opens quickly. The original is still in the git history.

---

## Contact

**Ilham Dicky Darmawan**

[ilham.dicky.darmawan@gmail.com](mailto:ilham.dicky.darmawan@gmail.com) | [LinkedIn](https://www.linkedin.com/in/ilham-dicky-darmawan) | [GitHub](https://github.com/ilhamdickyd)
