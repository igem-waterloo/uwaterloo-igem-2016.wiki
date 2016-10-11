# Overview
## Quantification 
Why it was important that math performed this quantitative analysis
## Hypotheses Tested
### Geographical 
To understand the effect of collaboration in relation to the flow of ideas within each geographical region, all the teams were first categorized in classes based on their continent. Geographical classification was done based on the assumption that the geographic positioning will be a clear factor affecting how the teams interact. The limitation of the data set was that it was only data from 2015. Any continuous trends or analysis based on time was limited because of this. 

# Methods
## Linear Regression
In order to aid with the assumption that teams from a particular geographical region may be biased towards collaboration (when we ignore the degree of this bias), a null hypothesis test was conducted with this data. The null hypothesis was that donor team was not biased towards collaboration. All the geographical region containing statistically significant sample size rejected the null hypothesis and showed a bias towards collaboration. The limitation was not having previous year's data to compare the degree of bias, so whether teams wanted to collaborate more or less, over the years. This hypothesis along with all the other tests conducted for our network analysis used p-value<0.01 to reject the null hypothesis. We used a threshold of 0.01 in our tests instead of 0.05 because we are dealing with several geographic regions, which raises the likelihood that one of these will falsely test positive. The lowered threshold of 0.01 provides greater validation of our results in this context. 
## ANOVA
An anova test was also conducted to test the medal variation between and within the different geographical region. The single-factor Anova test was conducted with a random sample of 47 teams from North America, Latin America, Europe, and Asia. The null-hypothesis that was being tested for this was if we hold the factor of collaboration constant, then the mean of the medal won from region to region should stay constant. 
## ALAAMs
How they add to our representation

# Assumptions
ALL OF THE ASSUMPTIONS
## Defining Success
The qualitative data that was mined from the 2015 iGEM website included the type of medal won (if any), special awards won (if any), and evidence of collaboration (based on parameters laid out in the Codebook). This was then converted into quantitative data for the purpose of analysis. Each medal win was assigned a particular success value. For example, Gold received a value of 1, Silver medal 0.5, bronze 0.25, and the absence of a medal received 0. Winning a special award afforded an additional value of 1 to a team's "success" score. Teams that did not win special awards received no addition to this measure. These parameters was further used to help calculate the total awards won by any given team. If a team won a gold medal and a special award, the team was given a total award score of 2. The purpose of setting the scoring in this manner allowed quantification total award results. We fully acknowledge the arbitrary nature of this kind of value assignment, so to mitigate this, we tested the data set using several different value assignments (e.g. gold = 7, silver = 5, bronze = 2, special = 9), but our conclusions did not change. 

# Results 
## Linear Regression
A linear regression was performed to test the null hypothesis: If team size is an independent variable and the medal win is the dependent variable, then the independent variable has no effect on the responding. A p-value of 0.99 was used as well for this test. The null hypothesis was also extended to total award value where the total award value (medal + special award) was the dependent value. The result of this regression rejected the null-hypothesis for all regions holding statistically significant sample size except for Latin America. The deviation from the trend that is seen in the Latin America region is discussed in detail in our paper. The global data (which included all teams), also rejected the null hypothesis. However, it is important to note the adjusted-R squared value for this regression. The R-squared value for the global data when the dependent variable was total awards  (medal + special award) was 0.028. This means that the independent variable of team size explains only 2.81% of the variation of our dependent variable. This number changed to 1.67% for just the medal winnings. 
## ANOVA
The test rejected the null hypothesis. Therefore, when we hold the factor of collaboration a constant, from region to region, there was a statistically significant difference between the mean medal value won in each population.
