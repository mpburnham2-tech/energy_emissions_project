# Assessing emissions-reduction impacts of renewable energy in Washington State \(1960-2020)

Project: Environmental Data Science Certificate Capstone

Author: Michael Burnham

Date: March 2027

---

## OVERVIEW

This capstone project explores how shifting from consuming fossil fuel-generated energy to renewable resources can help my home state, Washington, reduce its greenhouse gas (GHG) emissions. The state has an economywide target of net zero GHG emissions by 2050, so this data analysis can help the state begin to identify the most impactful clean-energy sources and design climate mitigation policy interventions. 

## RESEARCH QUESTIONS

My hypothesis is there’s a strong correlation between using more renewable energy and reducing emissions. As I explain in greater detail below, I will analyze U.S. Energy Information Administration (EIA) data in R to test my hypothesis and answer my first question: What is the relationship between total renewable energy consumption and greenhouse gas emissions in Washington. I anticipate that answering this question will involve conducting linear regression and bivariate analysis of two variables (renewable energy consumption and GHG emissions) to produce a correlation plot and Pearson correlation score.  I will also examine per-capita emissions to provide additional context.

My second question: Which energy sources show the strongest associations with changes in emissions? I plan to examine the relationship between greenhouse gas emissions and three of the largest renewable energy sources in Washington -- hydropower, solar energy, and wind energy. I plan to conduct linear regression and bivariate analysis of each renewable energy source and GHG emissions to help answer this question.

## FINAL DATASETS

Given the availability of panel (longitudinal) data from the EIA dataset, the temporal and geographic scope of analysis for my first question will be 1960 to 2020 in the Washington. The temporal and geographic scope for my second question will be 2002 to 2020 in Washington, given more limited data availability. I plan to use the following data, which are all publicly available on the U.S. Energy Information Administration's website:

•	Data Variable and Units: Annual Renewable energy consumption (in billion Btu)
•	Data Type: Numeric in tabular format (CSV)
•	Data Source: U.S. Energy Information Administration (EIA)
•	Data Time Series: 1960-2020
•	Data Geography: Washington State
•	Link: https://www.eia.gov/state/seds/seds-data-complete.php#Consumption
•	Notes: I needed to filter the data to WA and will need to pivot the table long, so each row includes the year and total. There were no missing values. To help answer my first research question, I plan to combine this dataset with total annual energy CO2 emissions to conduct correlational analysis. As a check, I also plan to combine this dataset with the per capita energy-related CO2 emissions dataset and conduct correlational analysis. 

•	Data Variable and Units: Total annual energy CO2 emissions (in million metric tons of CO2)
•	Data Type: Numeric in tabular format (Excel)
•	Data Source: U.S. EIA
•	Data Time Series: 1960-2024
•	Data Geography: Washington State
•	Link: https://www.eia.gov/environment/emissions/state/
•	Notes: I needed to filter the data to WA and needed to pivot the table long, so each row includes the year and total. There were no missing values. As a first analysis step, I combined this dataset with the total energy consumption data and conducted a correlation analysis.

•	Data Variable and Units: Renewable energy production estimates by source -- annual (in billion Btu) [note: I will use this dataset to look separately at hydropower, wind, and solar energy]
•	Data Type: Numeric in tabular format (CSV)
•	Data Source: U.S. EIA
•	Data Time Series: 1960-2024
•	Data Geography: Washington State
•	Link: https://www.eia.gov/state/seds/seds-data-complete.php#Production
•	Notes: I needed to filter the data to WA and will need to pivot the table long, so each row includes the year and total. There were no missing values. For each of the four renewable sources, common annual data are only available from 2002 to 2020. I plan to combine each renewable energy source with the per capita energy-relations dataset to conduct correlational analysis to help answer my second research question.

•	Data Variable and Units: Per capita energy-related CO2 emissions -- annual (in metric tons of CO2) 
•	Data Type: Numeric in tabular format (CSV)
•	Data Source: U.S. EIA
•	Data Time Series: 1960-2024
•	Data Geography: Washington State
•	Link: https://www.eia.gov/environment/emissions/state/
•	Notes: I needed to filter the data to WA and will need to pivot the table long, so each row includes the year and total. There were no missing values.

•	Data Variable in Units: Total Energy Consumption -- annual (in billion Btu) 
•	Data Type: Numeric in tabular format (CSV)
•	Data Source: U.S. EIA
•	Data Time Series: 1960-2024
•	Data Geography: Washington State
•	Link: https://www.eia.gov/state/seds/seds-data-complete.php#Consumption
•	Notes: I needed to filter the data to WA and will need to pivot the table long, so each row includes the year and total. There were no missing values.

## CAPSTONE REPOSITORY ORGANIZATION

My repository contains the following folders:

├── data/

│   ├── raw_data/

│   │   ├── raw_data_20261111/

│   │   │   ├── wind_energy_consumption.csv

│   │   │   ├── hydropower_consumption.csv

│   │   │   ├── solar_energy_consumption.csv

│   │   │   ├── total_energy_emissions.csv

│   │   │   ├── per_capita_emissions.csv

│   │   │   ├── total_energy_consumption_by_source.csv

│   │   │   ├── total_energy_consumption.csv

│   ├── clean_data/

│   │   ├── clean_data_20261111/

│   │   │   ├── df_wa_solar_energy_consumption.csv

│   │   │   ├── df_wa_hydropower_consumption.csv

│   │   │   ├── df_wa_wind_energy_consumption.csv

│   │   │   ├── df_wa_energy_consumption_by_source.csv

│   │   │   ├── df_wa_total_energy_emissions.csv

│   │   │   ├── df_wa_per_capita_emissions.csv

│   │   │   ├── df_wa_total_energy_consumption.csv

│   ├── analysis/

│   │   ├── data_analysis_20261111

│   │   ├── scripts_20261109

│   │   │   ├── 1_project_folder_setup

│   │   │   ├── 2_data_processing

│   ├── metadata/

│   │   ├── README_20261111

│   │   │   ├── README.md

│   ├── archive/

│   ├── outputs/

## Energy Emissions Project Order of Steps

1) Created project folders in GoogleDrive
2) Created README in Github that contains my research questions, data sources, links to original data sources, and other information
3) Uploaded data into Google Colab’s raw_data folder
4) Filtered data to only include Washington State figures and saved updated datasets in Colab’s clean_data folder
5) Added subheadings to my initial script “1_project_folder_setup” to document steps within
6) Landed on my final datasets (all publicly available for the U.S. Energy Information Administration online database) and added links and units of measurement to each dataset in my README. 
7) Documented in my README how I plan to use each final dataset (e.g., combining datasets and conducting correlation analysis) in my project’s analysis
8) Noted in my README inconsistencies in the data’s time periods and how I plan to deal with this in my analysis 
9) Added new (seventh) dataset to my raw_data: “total_energy_consumption.” I then filtered it to include Washington-only data and wrote it to my clean_data folders as “df_wa_total_energy_consumption” (I reflected this in my updated README)
10) Ensured all seven of my final datasets are fully filtered and cleaned consistently to show only Washington data over consistent time periods
11) Ensured that all of my cleaned datasets are saved in my clean_data folder and ready for analysis
12) Created a new script for data analysis: 2_data_processing and saved it in my Google Drive’s “Analysis” folder: MyDrive > energy_emissions_project > analysis > scripts > 2_data_processing
13) In my new script, I pivoted df_wa_total_energy_consumption so that the columns are State, Year, and Consumption, and each row contains a unique year (1960-2024) and total energy consumption value for each year.
14) Repeated this same pivoting for my df_wa_total_enerfy_emissions dataset, so that the tables are organized the same.
15) Joined total energy consumption and emissions tables for further analysis, including creating a scatterplot and conducting correlation analysis. [NOTE: I plan to repeat this process for my other cleaned datasets to help answer my research questions]
16) Created a scatterplot of my merged total energy consumption and energy emissions datasets.
17) Conducted a correlation analysis of my dataset to get a Pearson correlation coefficient of 0.82, indicating a strong positive linear relationship between my two variables. I expected such a strong relationship, given that total energy consumption included several types of fossil fuels – the dominant energy sources in the state. I plan to conduct additional correlation analysis of specific renewable energy types and emissions (total and per capita) to help answer my research questions. I hypothesize that as renewable energy consumption increases in Washington the rate of emissions falls.
18) Created a PNG of my correlation analysis plot and uploaded it to my project’s Outputs folder: MyDrive > energy_emissions_project > outputs > figures > WA Energy Consumption vs. CO2 Emissions (1960-2020)
19) To ensure someone else could reproduce my analysis, I created this ordered list of all steps I’m taking throughout the project and added it to my README. This will help ensure that someone new to my repo could follow them. Also, I clearly labeled the steps within my scripts and completed them in the same order for each dataset. All necessary scripts and files are included in my repo. 



As my capstone progresses, I may adjust my folder structure and the files within.

