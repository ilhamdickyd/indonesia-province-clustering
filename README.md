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

1. **Data collection & cleaning**: merged and cleaned 5 datasets from BPS to handle inconsistencies. Kalimantan Utara has no HDI, expenditure, or schooling data for 2010-2012, so those years are left empty.
2. **Standardization**: scaled features before modeling.
3. **Optimal cluster determination**: used the Elbow Method to narrow the range to 3 or 4, then the Silhouette Score, which peaks at 3 clusters.
4. **K-Means modeling**: grouped the 34 provinces into 3 clusters.
5. **Cluster interpretation**: analyzed each cluster's profile.

## Getting Started

To run this project locally, follow these steps.

### Prerequisites

- [Node.js](https://nodejs.org/en/) (v18 or later recommended)
- [Git LFS](https://git-lfs.com) (this project uses Git LFS for the large map files)

### Installation

1. Clone the repository:
    ```bash
    git clone https://github.com/ilhamdickyd/indonesia-province-clustering
    cd indonesia-province-clustering
    ```

2. Pull LFS files (downloads the large `.geojson` map file needed for the visualization):
    ```bash
    git lfs pull
    ```

3. Install dependencies:
    ```bash
    npm install
    ```

4. Run the development server:
    ```bash
    npm run dev
    ```

5. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Results & Findings

| Cluster | Provinces | Poverty (%) | Expenditure (million Rp) | HDI |
| :--- | :--- | ---: | ---: | ---: |
| 0 | Bali, DI Yogyakarta, DKI Jakarta, Kalimantan Timur, Kepulauan Riau | 6.94 | 13.87 | 76.15 |
| 1 | The other 26 provinces | 10.71 | 9.82 | 68.89 |
| 2 | Nusa Tenggara Timur, Papua, Papua Barat | 24.73 | 7.17 | 61.54 |

The Silhouette Score peaks at 3 clusters (0.474). Maluku sits close to the edge between clusters 1 and 2.

**Correction, December 2026.** The first version used 7 clusters. The missing 2010-2012 values for Kalimantan Utara had been counted as zeros, which pushed the province into a cluster of its own. The `klaster` field inside `peta_indonesia.geojson` still holds the old numbers and is not used; the dashboard reads `klaster_provinsi.json`.

---

## Contact

**Ilham Dicky Darmawan**

[ilham.dicky.darmawan@gmail.com](mailto:ilham.dicky.darmawan@gmail.com) | [LinkedIn](https://www.linkedin.com/in/ilham-dicky-darmawan) | [GitHub](https://github.com/ilhamdickyd)
