# NYS-Traffic-Data
## Team Traffic | Joseph Mele, Daniel Antunes, Jason Haimovici

This is a repository for the ENGR 315 project. It analyzes New York State traffic ticket data.

## Project Files
- [Project Proposal](Project%20Proposal.pdf)
- [Presentation](NYS%20Traffic%20Presentation.pptx)
- [Source Code](Data%20Analysis/)
- [Data](Data/)

# Motivation
This repository is used to analyze New York State traffic violations by driver age, gender, location, and day of the week. The goal is to organize and analyze traffic ticket records to identify differences across groups and times, and to communicate the findings in Python through statistical methods and visualizations.

**Dataset:** [Traffic Tickets Issued: Four Year Window (Data.gov)](https://catalog.data.gov/dataset/traffic-tickets-issued-four-year-window)
- Issued by the NYS DMV
- Relevant columns are age, gender, violation code/description, violation date, location or jurisdiction, and vehicle registration state, subject to availability and completeness in the downloaded dataset.

# Research Questions
1. **Does age significantly predict traffic violations among adult male drivers?**
   - We expect younger drivers to receive more violations than older drivers because of their inexperience.
2. **How does the distribution of traffic violation types differ between male and female drivers in New York City, Long Island, and the rest of New York State?**
   - We expect men and women to receive different mixes of violation types, with men receiving a larger share of aggressive or reckless violations.
3. **How do age and traffic violations correlate across different days of the week?**
   - We expect Friday to have the highest count, since more people go out at night, and the peak age to lean toward young adults on the weekend.

**Potential benefits:** Answering these questions could reveal traffic patterns that help inform enforcement policies in NYS.

# Introduction
NYS records far more traffic data each day than anyone could process by hand. Using Python, we can clean and analyze NYS traffic records to build a meaningful dataset that helps answer our research questions.

# Implementation Details: Methods, Metrics, Tools, and Plots
The tools used to prepare and analyze the data are Python, pandas, NumPy, Matplotlib, and SciPy. Loading the data consists of:
- Loading the CSV file into a pandas DataFrame
- Selecting the columns relevant to the question being asked
- Fit a curve over the distribution of violations
- Find the mode of the distribution of violations

## Question 1
**Method:** Filter the dataset to include only male drivers 18 or older. Group ages into ranges and count the violations within each group.

**Metrics:**
- Number of recorded violations by age
- Percentage of the adult male ticket sample in each age group
- Differences between age groups and fitted trend/model statistics, including a p-value where appropriate

**Tools:** pandas, NumPy, Matplotlib

**Plot:** Bar chart of violation counts by age range

## Question 2
**Method:** Filter the violations by gender and violation type. Plot the count of each violation type with more than 500 occurrences for each gender, then break the results down by jurisdiction.

**Metrics:**
- Violation counts by gender, category, and jurisdiction
- Percentage distribution of violation types within each gender and location
- Chi-square test of independence and Cramér's V

**Tools:** pandas, NumPy, Matplotlib, SciPy

**Plot:** Stacked bar charts of violation types by gender

## Question 3
**Method:** Total the violations for each day of the week and split each day's total by driver age. The resulting table has a row for each age and a column for each day of the week.

**Metrics:**
- Number of violations by weekday and age group
- Percentage of each day's violations in each age group
- Mean and median age by weekday
- Weekday-versus-weekend differences and relevant statistics

**Tools:** pandas, NumPy, Matplotlib

**Plot:** Multi-line chart of ticket counts by age for each weekday

# Results
## Question 1
The dataset was trimmed to include only violations by males between the ages of 18 and 100. A gamma distribution was fitted over a histogram of the data, and the two modes were compared. The mode of the data was 23, and the mode of the fitted gamma distribution was roughly 25. Violations are concentrated among young adult men and decline with age after the peak.

## Question 2
The chi-square test showed a statistically significant relationship (p < 0.001) between gender and violation type across New York, but the relationship is weak (Cramér's V = 0.14). Male and female drivers do differ, but the practical size of the difference is small. Women were more likely to be ticketed for speeding and phone use while driving, while men were more likely to be ticketed for tinted windows and driving unlicensed. Violation patterns changed more by area than by gender; for example, New York City had far more traffic violations than any other area.

## Question 3
The dataset was filtered to include only adults (ages 18 to 100). Violations were organized by age and day of the week, creating a table of the number of violations for each age on each day.
- The mean age ranged from 35.89 to 37.37 years. Tuesday had the highest mean age (37.37) and Sunday the lowest (35.89).
- The median age ranged from 33 to 35 years. Tuesday and Wednesday both had a median of 35 years, and Saturday and Sunday both had a median of 33 years.

# Conclusions
## Question 1
Traffic violations for men over 18 peak at about 23 years old.

## Question 2
The likelihood of certain traffic violations varies by gender and area, but the gender effect is small.

## Question 3
The mean and median ages of drivers receiving traffic violations were fairly consistent through the week. Tuesday had the highest mean age and Sunday the lowest, a difference of only about 1.48 years. Drivers ticketed on weekends skew slightly younger, but overall the age of people receiving violations does not change much by day of the week.

# References
- New York State Department of Motor Vehicles. *Traffic Tickets Issued: Four Year Window.* Data.gov. https://catalog.data.gov/dataset/traffic-tickets-issued-four-year-window
