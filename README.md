# Global-Plastic-Pollution-Analysis
Exploratory data analysis of global plastic waste generation vs. GDP per capita across countries. Cleans and profiles a 48K-row dataset (waste, mismanaged waste, population, GDP), then uses Pandas, Matplotlib, and Seaborn regression plots to visualize how plastic waste output scales with economic development.

Dataset
	•	Rows / Columns: 48,168 records × 7 columns
	•	Fields:
	•	Entity — country/region name
	•	Code — ISO country code
	•	Year
	•	Per capita plastic waste (kg/person/day)
	•	GDP per capita, PPP (constant 2011 international $)
	•	Total population (Gapminder, HYDE & UN)
	•	Continent
	•	Source files:
	•	per-capita-plastic-waste-vs-gdp-per-capita.csv
	•	per-capita-mismanaged-plastic-waste-vs-gdp-per-capita.csv
What This Project Does
	1.	Data Cleaning & Profiling
	•	Inspects shape, dtypes, and structure (df.shape, df.info())
	•	Quantifies missing data per column (df.isnull().sum() and % null breakdown)
	2.	Exploratory Analysis
	•	Examines coverage gaps (e.g., plastic waste and continent fields are sparsely populated)
	3.	Visualization
	•	Scatter plots of GDP per capita vs. per-capita plastic waste and mismanaged plastic waste
	•	Regression fit (seaborn.regplot) to surface the overall trend and confidence band
Tech Stack
	•	Python
	•	Pandas
	•	Matplotlib
	•	Seaborn
	•	Google Colab / Jupyter Notebook

  Project Structure
├── global-plastic-waste-2010.ipynb                              # main analysis notebook
├── per-capita-plastic-waste-vs-gdp-per-capita.csv                # raw data
├── per-capita-mismanaged-plastic-waste-vs-gdp-per-capita.csv     # raw data
└── README.md

Key Findings (in progress)
	•	Plastic waste and continent data have significant missingness (>99% in some slices), so results should be interpreted with that caveat in mind.
	•	Preliminary regression trends suggest a relationship between GDP per capita and waste/mismanaged-waste output — full findings to be documented as analysis progresses.
