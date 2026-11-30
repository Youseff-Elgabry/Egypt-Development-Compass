# Egypt Development Compass (2000–2023)

A comprehensive multi-page analytical Power BI dashboard tracking Egypt’s macro-economic, health, and demographic development indicators compared with Arab peers and global benchmarks.

Built during my journey in the **Digital Egypt Pioneers Initiative (DEPI)** under the supervision and guidance of our instructor **Maged Magdy**.

## 📊 Project Overview

This project pulls socio-economic data directly from the **World Bank API (`api.worldbank.org/v2`)** covering **10 core indicators** from **2000 to 2023**, cleaned and filtered in **Power Query** and structured into a **Star Schema** (`Fact_Indicators` connected to `Dim_Country`, `Dim_Indicator`, and `Dim_Year`) with custom **DAX** measures.

### Key Metrics Covered:
- **GDP Egypt:** $3,457
- **Population:** 114.5M
- **Life Expectancy:** 71.63 years
- **Infant Mortality:** 21.3
- **Urban Population:** 42.7%
- **Health Spending:** 4.9%
- **Education Spending:** 3.8%
- **Unemployment:** 6.8%
- **Internet Users:** 74.0%
- **CO2 Emissions:** 2.4

## 📸 Dashboard Preview

### Background & Architecture
![Background](./images/Egypt%20Development%20Compass(Background).jpg)

### Page 1: Overview & Benchmarks
![Page 1](./images/Egypt%20Development%20Compass(Page1).jpg)

### Page 2: Health & Demography
![Page 2](./images/Egypt%20Development%20Compass(Page2).jpg)

### Page 3: Economy & Scorecard
![Page 3](./images/Egypt%20Development%20Compass(Page3).jpg)
