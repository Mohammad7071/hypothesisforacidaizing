# Hypothesis Testing for Acidizing Treatments

## Project Overview

Acidizing is a common stimulation technique used to improve well productivity, particularly in carbonate reservoirs.

However, choosing between different acidizing treatments can be challenging. A more expensive treatment does not necessarily guarantee better production performance.

In this project, Python is used to analyze oil production before and after acidizing operations and investigate whether the observed production differences between two acid treatments are statistically significant.

The project demonstrates how statistical analysis can support operational decision-making in the oil and gas industry.

## Project Objectives

- Analyze oil production before and after acidizing operations.
- Calculate production increase for each treated well.
- Compare the production performance of two acid treatments.
- Apply hypothesis testing to evaluate differences between treatment groups.
- Interpret statistical results in an oilfield operational context.

## Dataset

The analysis uses two datasets:

**1. Production Dataset**

A daily oil production dataset containing well-level production information.

Main variables:
- `date`: Production date
- `well_id`: Well identifier
- `actual_oil_bopd`: Actual oil production rate in barrels per day

**2. Operational Events Dataset**

A dataset containing operational events recorded for different wells.

Relevant variables include:
- `well_id`: Well identifier
- `event_date`: Date of the operation
- `event_type`: Type of operational event
- `acid_type`: Acid treatment type, where available

## Methodology

### 1. Data Preparation

Production and operational event datasets are prepared using Pandas.

### 2. Identify Acidizing Operations

Acidizing events are selected from the operational events dataset, and treatment groups are identified based on the recorded acid type.

### 3. Production Performance Analysis

Average oil production is calculated for two periods:

- Before treatment: 7 days before acidizing.
- After treatment: 7 days after acidizing.

Production increase is calculated using:

\[
Production\ Increase(\%) =
\frac{Q_{after}-Q_{before}}{Q_{before}}\times100
\]

Where:

- \(Q_{before}\): Average oil production before treatment.
- \(Q_{after}\): Average oil production after treatment.

### 4. Hypothesis Testing

A two-sample Welch's t-test is used to compare the mean production increase between the two treatment groups.

**Null Hypothesis (H₀)**

There is no statistically significant difference in mean production increase between the two acid treatments.

**Alternative Hypothesis (H₁)**

There is a statistically significant difference in mean production increase between the two acid treatments.

The significance level is:

\[
\alpha = 0.05
\]

Decision criteria:

- If p-value < 0.05, reject the null hypothesis.
- If p-value ≥ 0.05, fail to reject the null hypothesis.

### 5. Data Visualization

Boxplots are used to compare production increases between the treatment groups and visualize the distribution of results.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Jupyter Notebook

## Key Skills Demonstrated

- Oilfield Production Data Analysis
- Operational Data Analysis
- Data Cleaning and Preparation
- Statistical Hypothesis Testing
- Welch's Two-Sample t-test
- Production Performance Evaluation
- Data Visualization
- Python for Petroleum Engineering

## Important Considerations

Statistical significance does not necessarily imply operational or economic significance.

Production changes may also be influenced by reservoir characteristics, well conditions, operational differences, and other factors.

The analysis identifies statistical differences between the observed treatment groups but does not, by itself, establish a causal relationship between acid type and production performance.

The results should therefore be interpreted in the context of field conditions and available operational information.

## Conclusion

This project demonstrates how hypothesis testing can be applied to petroleum production data to evaluate stimulation performance.

By combining production engineering knowledge with Python and statistical methods, operational data can be transformed into meaningful insights that support better engineering decisions.

---

**Author:** Mohammad  
**GitHub:** [Mohammad7071](https://github.com/Mohammad7071)
