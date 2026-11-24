# Urban Traffic Congestion Analytics (CTY-04)

**Course**: DSC3132 - Business Analytics  
**Department**: Computer Science & Engineering (Data Science), Heritage Institute of Technology  
**Student**: Anish Pal  
**Autonomy Roll**: 12624019005 | **College Roll**: 2462056  
**Instructor**: Prof. Subhajit Datta  

---

## Executive Summary

Metropolitan arterial networks face severe non-linear delays during peak commuter periods, exacerbated by weather fluctuations and unexpected traffic incidents. This project conducts an empirical business analytics investigation of 10 critical urban arterial corridors across 60 continuous days (August - September 2026, comprising 14,400 corridor-hour observations).

Following the four core pillars of business analytics taught in DSC3132:
- **Descriptive Analytics**: Quantifies baseline Travel Time Index (TTI), speed degradation, and diurnal commute curves (bimodal morning 08:00-10:00 and evening 17:00-20:00 peaks).
- **Diagnostic Analytics**: Deploys Ordinary Least Squares (OLS) multiple regression with non-linear volume-capacity terms ($R^2 = 0.812$) to isolate the marginal delay impacts of structural demand saturation, precipitation, and incident clearance duration.
- **Predictive Analytics**:
  - Generalized Linear Model (Binomial Logistic Regression) estimating the conditional probability of acute breakdown gridlock ($P(TTI \ge 1.65)$), revealing an odds ratio of $5.4\times$ under active incidents.
  - Seasonal Time-Series Decomposition (STL) and Seasonal ARIMA (SARIMA) multi-step forecasting of city-wide congestion trajectories over a 72-hour planning horizon.
- **Prescriptive Analytics**: Unsupervised K-Means clustering ($k=3$, validated via Elbow and Silhouette diagnostics) segmenting corridors into operational archetypes with tailored policy interventions (dynamic signal tuning, HOV priority lanes, pre-positioned incident clearance).

---

## Repository Structure

```
urban-traffic-congestion-analytics/
├── data/
│   └── urban_traffic_corridors.csv       # 14,400 hourly corridor observations
├── traffic_congestion_analytics.Rmd      # Master reproducible R Markdown notebook
├── traffic_congestion_analytics.html     # Self-contained compiled analytical report
├── README.md                             # Project overview, methodology & results
└── .gitignore                            # Standard R/RStudio ignore rules
```

---

## Dataset Description

The analysis leverages continuous hourly arterial sensor and probe data (`data/urban_traffic_corridors.csv`):
- `timestamp`, `date`, `hour`, `day_of_week`, `is_weekend`
- `corridor_id`, `corridor_name`, `corridor_type` (Core CBD, Radial, Suburban, Bottleneck)
- `corridor_length_km`, `num_lanes`, `capacity_vph`, `vehicle_volume`, `volume_capacity_ratio`
- `observed_speed_kmh`, `free_flow_speed_kmh`, `travel_time_min`, `free_flow_time_min`
- `travel_time_index` ($TTI = T_{obs} / T_{ff}$)
- `congestion_index` ($CI = 100 \times (1 - v_{obs}/v_{ff})$)
- `weather_condition`, `precipitation_mm`, `incident_reported`, `incident_duration_min`
- `is_severe_congestion` (Binary indicator: $TTI \ge 1.65$)

---

## Key Analytical Findings

1. **Non-linear Saturation Threshold**: Regression diagnostics confirm a quadratic inflection point around $V/C \approx 0.85$. Below this threshold, corridors absorb volume with modest speed reductions; above 0.85, queues build exponentially, compounding travel delay.
2. **Weather & Incident Sensitivity**: Heavy monsoon precipitation (>12 mm/hr) shifts the median TTI from 1.25 to 1.95. Unscheduled incidents more than quintuple the odds of severe gridlock ($OR = 5.42$).
3. **Diurnal Predictability**: System-wide congestion exhibits strong 24-hour periodicity. The fitted SARIMA model achieves an out-of-sample MAPE under 8.5% across a 72-hour test horizon.
4. **Corridor Archetypes**:
   - *Cluster 1: Chronic Bottlenecks* (e.g., Howrah Approach, AJC Bose, Park Street) — average speed < 22 km/h; severe congestion > 45% of hours. Requires signal retiming and curb parking removal.
   - *Cluster 2: High-Volume Peak Commuter Arterials* (e.g., EM Bypass North/South, VIP Road) — high peak TTI (> 1.85) but free-flowing off-peak. Requires peak-hour HOV/bus priority lanes.
   - *Cluster 3: Resilient Free-Flow Links* (e.g., Strand Road, Diamond Harbour) — low variance, stable throughput. Ideal for intelligent dynamic overflow routing.

---

## How to Run & Reproduce

### Prerequisites
- R (>= 4.2.0)
- RStudio (recommended) or R CLI
- Pandoc (>= 2.19)

### Required R Packages
```r
install.packages(c(
  "dplyr", "ggplot2", "tidyr", "corrplot", "car", 
  "forecast", "cluster", "factoextra", "gridExtra", "rmarkdown", "knitr"
))
```

### Rendering the Report
Open `traffic_congestion_analytics.Rmd` in RStudio and click **Knit**, or execute from the terminal:
```bash
Rscript -e "rmarkdown::render('traffic_congestion_analytics.Rmd')"
```
The output file `traffic_congestion_analytics.html` will be generated in the root directory.
