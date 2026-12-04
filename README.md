# Bike-Sharing Demand Forecasting & Weather Profile Clustering

## Project Overview:
* The Problem - Bike-sharing systems have volatility in customer demand due to external factors such as temperature, precipitation, wind speed, humidity, and seasonality. The problem I am solving is the inability to accurately anticipate these fluctuations, which leads to inefficient inventory management and unpredictable revenue.

* Primary Outcome Variable (Target) - The primary outcome variable for my predictive modeling is 'cnt' (Total Daily Bike Rentals).

* Real-World Importance - Solving this problem is important to the financial and operational health of a bike-sharing business. If demand can be accurately predicted, bike-sharing systems can allocate adequate inventory based on demand, schedule maintenance strategically during low-demand periods, and ultimately maximize profitability through efficiency. 

   
## Repository Contents
* [`MDS620 Final Project.ipynb`](./MDS620%20Final%20Project.ipynb) — Complete Jupyter Notebook containing EDA visualizations, preprocessing, regression and clustering models, and business recommendations.
* [`day.csv`](./day.csv) — Historical daily bike-sharing dataset.

## Key Findings & Recommendations

* Model Comparison: Multiple Linear Regression performed best for solving the business problem because it provides an exact numerical demand forecast (~82% accuracy, average error of ~556 bikes), whereas K-Means is descriptive and better suited for broader strategic planning.

* Primary Demand Drivers & Deterrents:
  * Strongest Motivators: Feeling temperature (`atemp`) and actual temperature (`temp`) are the strongest positive predictors of daily rentals.
  * Strongest Deterrents: High wind speed (coefficient `-2411.12`), adverse weather (`weathersit_3` rain/snow), and high humidity cause sharp drops in ridership.

* Operational Weather Profiles:
  * Cluster 1 — Peak Conditions (~5,821 avg. daily rentals): Warm (`0.68`), calm (`0.17`), low-humidity days driving maximum revenue and demand.
  * Clusters 0 & 2 — Mild / Brisk Days (~3,768 and ~3,679 avg. daily rentals): Transitional moderate days driving steady baseline commuter traffic.

* Business Recommendations:
  1. Daily Inventory Forecast: Input next-day weather and calendar forecasts into the Multiple Linear Regression model each afternoon to determine how many bikes need to be loaded onto trucks for morning distribution.
  2. Peak Conditions Deployment: Direct extra inventory to high-traffic tourist and commuter stations when forecasts align with Cluster 1 (Peak Conditions).
  3. Maintenance Scheduling: Schedule fleet repairs during forecasted high-wind or adverse-weather days when demand drops sharply.

* Future Iterations: Drop either `temp` or `atemp` to eliminate multicollinearity in the regression model, and test a 2-cluster K-Means model (Peak Days vs. Standard Days) to reduce boundary overlap and improve the Silhouette Score.
