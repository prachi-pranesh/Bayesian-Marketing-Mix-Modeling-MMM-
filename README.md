## Bayesian Marketing Mix Modeling

This project implements a **Bayesian Marketing Mix Model (MMM)** to evaluate the effectiveness of marketing channels and optimize marketing budget allocation.

The model analyzes how different marketing channels contribute to sales while accounting for real-world advertising dynamics such as **carryover effects and diminishing returns**.

---

## Project Objective

The goal of this project is to:

* Measure the **impact of different marketing channels on sales**
* Estimate **channel contribution and ROI**
* Optimize **marketing budget allocation**
* Demonstrate how **Bayesian modeling can improve marketing analytics**

---

## Dataset

The project uses a simulated **weekly marketing dataset spanning two years**.

### Features

| Variable         | Description                     |
| ---------------- | ------------------------------- |
| Week             | Time index                      |
| TV_Spend         | TV advertising spend            |
| Google_Spend     | Google search advertising spend |
| Facebook_Spend   | Facebook advertising spend      |
| Influencer_Spend | Influencer marketing spend      |
| Sales            | Total sales revenue             |

---

## Methodology

The project follows a typical **Marketing Mix Modeling pipeline**.

### 1 Data Preparation

Marketing spend and sales data were generated for weekly observations.

### 2 Exploratory Data Analysis

Visualization and correlation analysis were performed to understand relationships between marketing channels and sales.

### 3 Adstock Transformation

Adstock modeling captures the **carryover effect of advertising**, where marketing impact persists over time.

### 4 Saturation Transformation

Saturation functions model **diminishing returns**, where increased advertising spend produces smaller incremental gains.

### 5 Bayesian Modeling

A Bayesian regression model was built using PyMC to estimate the probabilistic impact of each marketing channel.

### 6 Channel Contribution

The model estimates how much each channel contributes to total sales.

### 7 ROI Analysis

Return on Investment (ROI) was calculated for each marketing channel.

### 8 Budget Optimization

The model suggests improved marketing budget allocation based on channel performance.

---

## Key Insights

* **Google Ads** showed the highest contribution to sales and delivered the strongest ROI.
* **TV advertising** contributed significantly through awareness but showed diminishing returns at higher spending levels.
* **Facebook Ads** had moderate impact and could benefit from campaign optimization.
* **Influencer marketing** contributed less to direct sales but may support brand awareness.

---

## Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* PyMC
* ArviZ

---

## Project Structure

```
Bayesian-Marketing-Mix-Model/
│
├── Bayesian_Marketing_Mix_Modeling.ipynb
├── marketing_data.csv
├── README.md
```

---

## Results

The Bayesian MMM framework provides:

* Channel contribution estimates
* Marketing ROI analysis
* Budget allocation recommendations

These insights help marketers **optimize marketing spend and improve overall marketing effectiveness**.

---

## Future Improvements

Possible enhancements include:

* Incorporating seasonality and holiday effects
* Using real marketing datasets
* Adding response curves for spend optimization
* Building an interactive dashboard for marketing planning

---

If you want, I can also help you make a **really strong LinkedIn post announcing this project**, which helps a lot if you're trying to showcase analytics work.
