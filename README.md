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
- Retrieve and plot the proportion of violation in the data set
- Compute the Chi-square and Cramer's V of various columns in the data set.

## Question 1
**Method:** Filter the dataset to include only male drivers 18 or older. Group ages into ranges and count the violations within each group. The best way to visualize and confirm the predictability of violations based on age is to fit a model that closely matches the distribution of data. If a model can be found that reaches the same conclusion about the data, it can be used to extrapolate further information.

**Metrics:**
- Number of recorded violations by age
- Percentage of the adult male ticket sample in each age group
- Differences between age groups and fitted trend/model statistics, including a p-value where appropriate

**Tools:** pandas, NumPy, Matplotlib

**Plot:** Bar chart of violation counts by age range overload with a fitted distribution.

## Question 2
**Method:** Filter the violations by gender and violation type. Plot the count of each violation type with more than 500 occurrences for each gender, then break the results down by jurisdiction. A good way to verify difference or similarities in traffic behavior is to plot the makeup of violation side by side based on gender, collecting multiple plots over jurisdiction illustrate how the relationship changes. Tests such as Chi-square and Cramer's V allow for the association between gender, jurisdiction, and traffic violations to be tested.

**Metrics:**
- Violation counts by gender, category, and jurisdiction
- Percentage distribution of violation types within each gender and location
- Chi-square test of independence and Cramér's V

**Tools:** pandas, NumPy, Matplotlib, SciPy

**Plot:** Stacked bar charts of violation types by gender

## Question 3
**Method:** Total the violations for each day of the week and split each day's total by driver age. The resulting table has a row for each age and a column for each day of the week. It is expected that a population and age groups behave differently depending on the day of the week. Verifying this is simple, track the distribution of ages and overlay the graphs for each day of the week. By doing this, it is possible to see shifts in the median ages and quantity over the week.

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

<figure>
  <img width="795" height="597" alt="image" src="https://github.com/user-attachments/assets/3ba9a457-3b85-4fa7-961a-c2d87e526fbf" />
  <figcaption>Figure 1: Resultant Distribution for Men above 18 and fitted model (Red).</figcaption>
</figure>

<figure>
<img width="486" height="65" alt="image" src="https://github.com/user-attachments/assets/00e73e23-4092-4865-8077-1b5f8d4c92d6" />
  <figcaption>Figure 2: Comparison Between True Distribution and Model.</figcaption>


## Question 2
The chi-square test showed a statistically significant relationship (p < 0.001) between gender and violation type across New York, but the relationship is weak (Cramér's V = 0.14). Male and female drivers do differ, but the practical size of the difference is small. Women were more likely to be ticketed for speeding and phone use while driving, while men were more likely to be ticketed for tinted windows and driving unlicensed. Violation patterns changed more by area than by gender; for example, New York City had far more traffic violations than any other area.

<figure>
<img width="1917" height="1115" alt="image" src="https://github.com/user-attachments/assets/d5b6b9ca-5d9f-4481-82de-235544d38304" />
  <figcaption>Figure 3: Bar Chart showing Make up of Violation Types Separated Based on Gender and Jurisdiction.</figcaption>

<figure>
<img width="506" height="86" alt="image" src="https://github.com/user-attachments/assets/6ef76b4c-63cb-4aab-aaad-bf894db7de9b" />
  <figcaption>Figure 4: Chi-squared and Cramer's V for each Jurisdiction and all of NY.</figcaption>

## Question 3
The dataset was filtered to include only adults (ages 18 to 100). Violations were organized by age and day of the week, creating a table of the number of violations for each age on each day.
- The mean age ranged from 35.89 to 37.37 years. Tuesday had the highest mean age (37.37) and Sunday the lowest (35.89).
- The median age ranged from 33 to 35 years. Tuesday and Wednesday both had a median of 35 years, and Saturday and Sunday both had a median of 33 years.

<figure>
<img width="1496" height="877" alt="image" src="https://github.com/user-attachments/assets/58dfd018-efbd-4498-adb6-624d4f42f111" />
  <figcaption>Figure 5: Overlaid Distribution of Violation Ages Throughout the Week.</figcaption>
   
<figure>
<img width="360" height="527" alt="image" src="https://github.com/user-attachments/assets/da2e29e2-fab8-4232-bd98-e1d59ce4dcea" />
  <figcaption>Figure 6: Table of Mean and Median Violation Ages for each Day of the Week</figcaption>
   
# Conclusions
## Question 1
Traffic violations for men over 18 peak at about 25 years old. The distribution is maximum at the youngest and steadily declines with age, this is likely due to the relative lack of very old male drivers and also the general tendencies of younger drivers.

## Question 2
The likelihood of certain traffic violations varies by gender and area, but the gender effect is small but consistently has men committing the majority of violation in the "other" category. In every location women are more likely to commit common traffic violations. The diversity of violations increases outside of population hubs such as NYC and Long Island. A clear trend in violation types can be observed when taking into account the density of the urban environment, where NYC and Long Island had lower rates of speeding compared to the rest of state. 

## Question 3
The mean and median ages of drivers receiving traffic violations were fairly consistent through the week. Tuesday had the highest mean age and Sunday the lowest, a difference of only about 1.48 years. Drivers ticketed on weekends skew slightly younger, but overall the age of people receiving violations does not change much by day of the week. A possible reason for the rise on age between Sunday and Tuesday could be the general behavior of younger and older drivers, where older drivers typically have to commute at the start of the work week after a restful weekend, and younger drivers tend to go out over the weekend.

# References
- New York State Department of Motor Vehicles. *Traffic Tickets Issued: Four Year Window.* Data.gov. https://catalog.data.gov/dataset/traffic-tickets-issued-four-year-window

# Reflections
## Daniel Antunes
Working on this assignment helped learn about the more practical aspects of writing a code with a purpose. I was surprised at how short answering the question would be. I used many tricks I learned throughout the class and it made the process more streamlined. I learned that many of the trends in traffic violation can be correlated with simply just gender and age. Using Chi squared for large data sets is dubious because large numbers mess up the test. If I were to do it differently, I’d try to organize the data along 3D plots. Beginning the class I was already proficient in python and other languages. I feel I just fortified my skills even more. My work habits haven’t changed at all since what I’ve been doing has carried me through senior year of university and it works. I believe the class should focus more on the individual units and be more interactive.

## Joseph Mele
Working on this assignment was like solving a 1000 piece puzzle. It was confusing when I first looked at it, took a while to complete, and I messed up in many places. But, in the end when it all come together, the satisfaction of it all made it worth it. Working on this assignment made me realize that most of my questions I ask are linear and not multidimensional. When working with datasets like this, it is easy to find how much of something or who does something, but to find relationships between sets of data is much more complex and a lot more revealing. I think it is a lot more interesting to know the differences of violation type between genders than just how many violations a certain gender gets. If I were to do this project differently, I would group violation types into certain categories that matched our hypothesis, such as “aggressive” and “distracted.” My growth through the semester has been noticeable. I started with no coding skills whatsoever, and now I am sorting data and running analysis tests on them. It is really amazing how useful coding can be, especially when it comes to data analysis. I suggestion I have for teaching would for us to do coding examples in class. We learn what something is, like a chi-square test, and then I don’t know how to code it until we are already onto the next unit.

## Jason Haimovici
I found the process of this project to be very helpful in implementing the computational methods to real world applications. This project forced us to think about what insight we would like to gain about real world patterns from the vast dataset about New York State traffic violations. This course was extremely beneficial in learning to start working with coding using Python, however this project itself felt the most impactful as we had to work together as a group in order to find patterns from data that we selected which felt a lot more like applied work rather than learning basics. Overall I feel very proud of us as we all put a good foot forward in the completion of this project. I think my skills definitely have improved from where they were before the code, because I knew nothing, but I don’t think I want to stop learning about coding after this class, and I look forward to exploring even more. However, if I could change our approach to this project I would like to have done some more exploration into the younger ages associated with traffic violations, as some were far younger than you would expect for a traffic violation dataset, and I think there is some interesting insight to gain from further exploration there
