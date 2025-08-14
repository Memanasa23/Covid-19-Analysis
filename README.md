# COVID-19 Case Study

## Overview

The COVID-19 pandemic, caused by the SARS-CoV-2 virus, emerged in late 2019 and rapidly spread across the globe, leading to severe health, economic, and social impacts.
This unprecedented crisis highlighted the **critical role of data analysis** in managing pandemics.
By tracking and analyzing data on confirmed cases, recoveries, and deaths, policymakers and health professionals can make informed decisions to **control the spread** and **allocate resources effectively**.

---

## Dataset Details

This case study uses **three key datasets**, each providing **daily updates** for different aspects of the pandemic across countries and regions:

1. **Confirmed Cases Dataset**

   * Cumulative number of confirmed COVID-19 cases per day for each country/region.
   * Covers January 22, 2020 → May 29, 2021.
   * Over 276 geographic entries.

2. **Deaths Dataset**

   * Cumulative number of deaths attributed to COVID-19.
   * Same structure as confirmed cases dataset.
   * Crucial for assessing outbreak severity and lethality.

3. **Recovered Cases Dataset**

   * Cumulative number of individuals recovered from COVID-19.
   * Helps understand disease progression and treatment effectiveness.

**Dataset Columns:**

* Province/State
* Country/Region
* Geographic Coordinates (`Lat`, `Long`)
* Series of dates with daily cumulative totals.

---

## Objectives of the Case Study

* **Practical Application of Python:**
  Enhance skills in Python for **data manipulation, cleaning, and visualization**.
* **Insightful Data Analysis:**
  Understand **COVID-19 spread, recovery, and mortality rates** across regions.
* **Skill Development:**
  Gain hands-on experience with libraries like **Pandas**, **Matplotlib**, and **NumPy**.

---

## Analysis Questions

### 1. Data Loading

* Load the COVID-19 datasets (Confirmed, Deaths, Recoveries) into Python using Pandas.

### 2. Data Exploration

1. Inspect dataset structure (rows, columns, data types).
2. Plot confirmed cases over time for **top countries**.
3. Plot confirmed cases over time for **China**.

### 3. Handling Missing Data

* Identify missing values and **impute** using **forward fill** for time-series.

### 4. Data Cleaning & Preparation

* Replace blank values in the *Province* column with `"All Provinces"`.

### 5. Independent Dataset Analysis

1. Peak daily new cases in **Germany, France, and Italy** — identify highest surge and date.
2. Compare **recovery rates** (recoveries/confirmed cases) between **Canada** and **Australia** (as of Dec 31, 2020).
3. Distribution of **death rates** in Canadian provinces — find **highest** and **lowest**.

### 6. Data Transformation

1. Transform `Deaths` dataset from **wide format** to **long format** with `Date` in datetime format.
2. Calculate **total deaths per country**.
3. Top 5 countries with **highest average daily deaths**.
4. Trend of **total deaths over time** in the **United States**.

### 7. Data Merging

1. Merge transformed datasets (**Confirmed, Deaths, Recoveries**) on `Country/Region` and `Date`.
2. Analyze **monthly sum** of confirmed cases, deaths, and recoveries globally.
3. Repeat for **United States, Italy, and Brazil**.

## 8. Combined Data Analysis

1. Identify top 3 countries with **highest average death rates** in 2020.
2. Compare **total recoveries vs. deaths** in **South Africa**.
3. Monthly **recovery ratio** (recoveries/confirmed) for **United States** from Mar 2020 → May 2021, and find peak month.

