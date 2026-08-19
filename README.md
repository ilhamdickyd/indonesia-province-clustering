# Uncovering Development Patterns Across Indonesia (2010-2023): A Clustering Analysis

![Next JS](https://img.shields.io/badge/Next-black?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

![Project Screenshot](https://i.imgur.com/2bbDhqA.png)
![Project Screenshot](https://i.imgur.com/B3PIef2.png)
![Project Screenshot](https://i.imgur.com/GCDKpZU.png)

An end-to-end data science project that clusters Indonesia's 34 provinces based on their development and welfare profiles. Results are presented through an interactive web dashboard built from scratch.

**[View Live Dashboard](https://dashboard-klaster-provinsi.vercel.app/)** | **[Read the Full Paper](https://drive.google.com/file/d/1rJoiu9hM5Oe8wg60ES1baxNwev3Qgs0U/view?usp=sharing)**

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

1. **Data collection & cleaning**: merged and cleaned 5 datasets from BPS to handle inconsistencies.
2. **Standardization**: scaled features before modeling.
3. **Optimal cluster determination**: used the Elbow Method and Silhouette Score, which pointed to 7 clusters.
4. **K-Means modeling**: grouped the 34 provinces into the 7 identified clusters.
5. **Cluster interpretation**: analyzed each cluster's profile and assigned a descriptive name.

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

The analysis identified 7 distinct provincial profiles, ranging from the "Leading Economic Center" (DKI Jakarta), with the strongest economic standing, through a "Stable Middle" profile covering most provinces, down to a "Vulnerable" cluster (Papua, West Papua, East Nusa Tenggara) with the lowest welfare levels and the highest exposure to economic shocks.

---

## Contact

**Ilham Dicky Darmawan**

[ilham.dicky.darmawan@gmail.com](mailto:ilham.dicky.darmawan@gmail.com) | [LinkedIn](https://www.linkedin.com/in/ilham-dicky-darmawan) | [GitHub](https://github.com/ilhamdickyd)
