# FCSS-Final-Project
This is the repository for fcss final project for group 20.
# Temperature and Crime in Chicago (2018–2023)

This project analyzes the relationship between daily crime counts and weather conditions in Chicago, with a particular focus on the effect of temperature. Using publicly available crime and weather data, the study investigates whether higher temperatures are associated with increased crime levels and explores both linear and non-linear patterns.

The project was developed as part of a course in computational social science and follows a structured empirical workflow: research question formulation, data preparation, statistical analysis, visualization, and interpretation.

---

## Research Question

**Is daily temperature positively associated with daily crime counts in Chicago?**

### Hypothesis
Higher daily temperatures are associated with higher levels of reported crime.

---

## Data Sources

This project uses two open datasets:

1. **Chicago Crime Data (2001–Present)**  
   Source: City of Chicago Data Portal  
   https://data.cityofchicago.org/

2. **Chicago Weather Data (2018–2023)**  
   Source: Historical weather records (NOAA-based)

### Data Availability
Due to GitHub file size limitations, the raw datasets (over 2 GB) are **not included in this repository**.

📁 **All datasets are available via OneDrive:**  
👉 *https://unigraz-my.sharepoint.com/:f:/g/personal/junayed_fahim_edu_uni-graz_at/IgAVMg362F_tQK91XxEafw89AXPAA20a4m6yuqKMxDWumIM?e=hPh6Ot*

After downloading, place the files in a local `datasets/` directory.

Expected filenames:
- `Crimes_-_2001_to_Present_20260113.csv`
- `chicago_temps_18-23.csv`

---

## Project Structure

```text
project/
├── main.ipynb              # Main analysis notebook
├── README.md               # Project documentation
├── .gitignore              # Excludes datasets and environment files
└── datasets/               # Local folder for datasets (not tracked by Git)


```
## Methods

The analysis follows a structured empirical workflow:

- Crime incidents were aggregated to daily crime counts.
- Weather data were aligned to the same daily time scale.
- Crime and weather datasets were merged by date.
- Exploratory data analysis was conducted using descriptive statistics and visualizations.
- Ordinary Least Squares (OLS) regression was used to estimate the relationship between temperature and crime.
- A quadratic specification was included to test for non-linear temperature effects.
- Seasonal patterns were examined using time-series plots and grouped comparisons.

## Variables

- **Dependent variable**: Daily crime count
- **Independent variable**: Daily maximum temperature (°F)
- **Time period**: 2018 – 2023
- **Unit of analysis**: Day

## Key Results
- A statistically significant positive relationship exists between temperature and daily crime counts.
- A 1°F increase in daily maximum temperature is associated with approximately **two additional crimes per day**, on average.
- The relationship exhibits **non-linear effects**, with stronger increases at higher temperatures.
- Crime levels show strong **seasonal patterns**, peaking during warmer months.

## Statistical Model Summary
- Model: Ordinary Least Squares (OLS)
- Observations: 2,191 days
- R-squared: 0.183
- Temperature coefficient: β ≈ 2.28 (p < 0.001)

The results indicate that temperature alone explains a meaningful portion of daily crime variation, though substantial unexplained variation remains.

## Limitations
- The analysis is correlational and does not establish causality.
- Crime data exhibit strong temporal autocorrelation.
- Other important factors (e.g., socioeconomic conditions, holidays, policing intensity) are not explicitly controlled for.
- Weather effects may proxy increased outdoor activity rather than direct causal mechanisms.

## Tools and Libraries
	• Python 3
	• pandas
	• numpy
	• matplotlib
	• seaborn
	• statsmodels

## Author
**Junayed Kabir Fahim** <br>
University of Graz <br>
Course: _Foundation of Computational Social Systems_