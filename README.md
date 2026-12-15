# Rethinking the Housing–Commute Trade-Off: LA Renter Analysis (2015–2024)
An analysis of how stable working renters in Los Angeles County experience the housing–commute trade-off through affordability, commuting patterns, household structure, and work-from-home trends using the 2019 and 2024 ACS 5-year estimates with R.


### Why This Project
As a renter living in Los Angeles, the trade-off between housing affordability and commute time is a real and often difficult decision, given high housing costs and heavy rush-hour traffic. During my time as an international student in LA, I experienced this trade-off directly: living closer to school meant shorter commute times but higher rent, despite sharing housing with a roommate, while living farther away provided more affordable options but could require commutes of up to two hours. Early in my time in LA, I prioritized a shorter commute and accepted shared housing. Later, as my schedule became more flexible and I only needed to attend school two to three times per week, my priorities shifted toward privacy and affordability over proximity.

For workers with less flexible schedules, this trade-off can be even more challenging, particularly for those working full-time or commuting multiple days per week. Therefore, this project examines how Los Angeles renters across different household types manage the trade-off between housing affordability and commute time using the 2015–2019 and 2020–2024 ACS 5-year estimates. As a secondary analysis, this project also explores whether the rise of remote work following COVID-19 has changed this relationship.



## Data

The data were retrieved from IPUMS USA using the ACS 5-Year datasets for **2015–2019** and **2020–2024**, restricted to **Los Angeles County, California**. 

**Data Source Citation:**
> Steven Ruggles, Sarah Flood, Matthew Sobek, Daniel Backman, Grace Cooper, Julia A. Rivera Drew, Stephanie Richards, Renae Rodgers, Jonathan Schroeder, and Kari C.W. Williams. IPUMS USA: Version 16.0 [dataset]. Minneapolis, MN: IPUMS, 2025. https://doi.org/10.18128/D010.V16.0

Raw ACS/IPUMS data files are not included in this repository and can be obtained by registering through IPUMS USA and downloading the corresponding ACS 5-year samples. For details on variable selection and definitions, please refer to the [Variable Selection Details](variable-selection-details.md) page.


### Renter Household & Unit Structure Criteria

* The household tenure must be renter-occupied with cash rent.
* The housing structure must be a residential unit: a 1-family house (detached or attached) or a multi-family building with 2 or more units.
* For multi-person households, only households with 2–5 persons were retained, representing the majority of the selected ACS samples (82.4% in ACS 2019 and 83.3% in ACS 2024).

### Stable Worker Definition

A stable worker is defined as a person who meets all of the following criteria:

1. Aged 24–64,
2. Currently employed and at work,
3. Usually working 20–80 hours per week, and
4. Earning annual income greater than or equal to the California minimum wage threshold for the corresponding ACS survey year, calculated using the published hourly minimum-wage and the minimum weekly hour benchmark for each working-hour category.
   > **Note:** The minimum income threshold was calculated separately for each ACS survey year using California's published hourly minimum wage rate ([U.S. DOL Minimum Wage History](https://www.dol.gov/agencies/whd/state/minimum-wage/history)). The annual threshold varies by working-hour category, using 20 hours/week as the benchmark for part-time workers and 35 hours/week as the benchmark for both full-time and overtime workers.


### Renter Household Classifications

**Single Renter Household** 
A single-person household in which the person is a stable worker living alone. Following data wrangling, 21,974 observations remain for analysis.

**Roommate Renter Household** 
A multi-person household in which the head is a stable worker and all other household members are non-family roommates. Following data wrangling, 9,229 observations remain for analysis.

**Family Renter Household** 
A multi-person household in which the head is a stable worker and all other household members share a family-based relationship. Following data wrangling, 85,848 observations remain for analysis. 

**Mixed Renter Household** 
A multi-person household in which the head is a stable worker and lives with both family members who share a family-based relationship with the head (who are not required to be workers) and at least one non-family roommate who is also a stable worker. Following data wrangling, 3,454 observations remain for analysis.


### Analytical Framework & Groupings

To facilitate exploratory data analysis (EDA) and modeling, the four original household types were combined into three distinct analytical groups.

  > **Note:** Mixed renter households contribute observations to different analytical groups based on each individual's household role: family members are included in Group Two, while stable working roommates are included in Group One.


**Group One**

Group One represents an individual-level analytical framework focusing on nonfamily living arrangements. This group combines individuals from single renter households, roommate renter households, and roommates living in mixed renter households. Following the data wrangling and merging process, Group One retains a sample of 32,604 observations for descriptive and predictive analysis.


**Group Two**

Group Two represents a household-level analytical framework focusing on family living arrangements. This group combines family renter households and the family component of mixed renter households to examine how household composition, particularly the number of working earners and the presence of children, shapes household rent burden and commute time. Following data wrangling and merging, Group Two retains 87,901 observations for descriptive and predictive analysis.


**Group Three**

Group Three is an additional group focusing exclusively on work-from-home (WFH) individuals across all households. Following the data wrangling and merging process, Group Three retains a sample of 13,979 observations for descriptive analysis.


## Exploratory Data Analysis (EDA)
The primary goal of the EDA is to examine how each analytical group experiences the trade-off by comparing rent burden and commute time across different household structures.

### At a Glance

<img width="600" alt="overall_prop_type_household" src="https://github.com/user-attachments/assets/83b897ad-87dd-4faa-840d-3121c48685a4" />

Overall, family households are the most common renter household type in Los Angeles County, representing 69.7% of all renter households. In contrast, mixed households, another family-based household structure, account for only 3%, suggesting that relatively few family households share their living space with additional roommates. When comparing nonfamily living arrangements, more renters live alone in single-person households (18.8%) than in roommate households (8.4%). This distribution suggests that living alone is more common than sharing housing with nonfamily roommates among Los Angeles renters.


<img width="850" alt="housing_burden_dashboard" src="https://github.com/user-attachments/assets/fd3b9f90-16d0-4c68-b497-f629d2eeccb1" />

Overall, the majority of renters in Los Angeles County meet the 30% rent burden affordability standard (65.4%), while almost a quarter (23.8%) have a rent burden between 30% and 50%. This means that 89.2% of renters have a rent burden below 50%. Meanwhile, 7.5% are severely burdened and 3.2% face extreme rent burden, indicating that some renters continue to experience substantial financial strain. The weighted mean rent burden also remained relatively stable, decreasing slightly from 28.6% in the 2019 ACS 5-year sample to 28.1% in the 2024 sample.


Among the four household groups in Los Angeles County, single households carry the highest rent burden, with only 53.6% of renters meeting the affordability threshold. In contrast, mixed households have the highest share of renters meeting this threshold, at 82.3%. In terms of renters experiencing more than 50% rent burden, mixed and roommate households are less likely to face severe financial strain, at 4% and 5.5%, respectively. By comparison, family and single households have higher shares, at 10.3% and 15.7%, respectively. These patterns suggest a potential "privacy tax" associated with living alone, as single renters tend to face greater housing cost burdens than those sharing their living arrangements.


<img width="800" alt="boxplot_rent_by_household_perweigth" src="https://github.com/user-attachments/assets/75a9fe32-8617-4def-a4d6-c605d7750c34" />

The boxplot shows that non-sharing households (single and family) have relatively narrower and more stable rent distributions compared to space-sharing households (roommate and mixed). While single and family households have similar medians and box sizes, their main difference lies in the outliers: single household outliers remain between $4,000 and $5,000, while family household outliers extend beyond $5,000.

Roommate-only households show the widest rent distribution, with the highest median rent (around $2,150) and upper whisker ($4,500). Their outliers extend well beyond the chart's $5,000 limit. Although mixed households have a similar box size and spread, their median rent and upper whisker are comparatively lower. Their outliers are less frequent but also extend beyond the $5,000 limit.


<img width="850" alt="transit_performance_dashboard" src="https://github.com/user-attachments/assets/7a218b57-c7f2-45a7-87e2-cd732d12ba5e" />

As expected, the majority of renters commute by private auto (77.2%), with this share exceeding 70% across all household groups. Notably, a sizable share of renters work from home (11.7%), while much smaller proportions commute by public transit or active transit, at 5.9% and 3.7%, respectively. Overall, this commuting pattern reflects LA's car-oriented urban landscape.


<img width="850"  alt="transit_hh_performance_dashboard" src="https://github.com/user-attachments/assets/5a9e9403-4679-4530-9ba5-08d09a4f54c7" />

Overall, the average commute time stays around 30 minutes across all household groups, ranging from 29.5 to 31.3 minutes. However, rent burden varies across household groups: single households have the highest mean rent burden (33.3%), followed by family households (28.2%), roommate households (24.1%), and mixed households (21%). This suggests that renters generally experience similar commute times regardless of household type, while rent burden varies considerably by household structure, reinforcing the "privacy tax" pattern observed earlier.


The trade-off by transit mode looks quite different from the trade-off by household type. While mean rent burden stays around 30% across most transit modes, public transit users have the highest average rent burden and commute time, at 31.4% and 49.6 minutes, respectively. This suggests that public transit users face greater challenges in balancing housing affordability and commute time. By contrast, active transit users average a 30.4% rent burden with the shortest mean commute time of 16 minutes. Private auto and other transit users have relatively similar average rent burdens and commute times, both remaining around 30% and 30 minutes, respectively.



### Group One (Nonfamily)

<img width="600" alt="independent_share_pie" src="https://github.com/user-attachments/assets/59b0ad49-ee0f-4186-9b6e-221beba20ddc" />

Group One focuses on the trade-off at the individual level. Single-person households account for the majority of renters in this group (65.8%), followed by roommate-only households (29.4%). Only a small share comes from mixed households (4.7%).


<img width="850" alt="nonfamily_housing_dashboard" src="https://github.com/user-attachments/assets/e7868352-cac3-4d4b-9d67-535945928cbe" />

Overall, 87.9% of renters in Group One have a rent burden below 50%. Among the three household types, space-sharing households (roommate and mixed) have a higher share of renters with rent burdens below 50% and a lower share with rent burdens above 50% compared to single households.

Additionally, the weighted mean rent burden remained nearly unchanged between the 2019 and 2024 ACS 5-year samples, increasing slightly from 29.4% to 30.0%. This stability was also reflected across household types: mixed households increased slightly from 17.7% to 18.1%, roommate households from 24.0% to 24.1%, while single households decreased slightly from 33.2% to 32.9%.

<img width="850" alt="rent_burden_socioeconomic_profiles" src="https://github.com/user-attachments/assets/98c7f329-0f0c-43a9-bcb5-6b9e9ae8e3ec" />

Regarding the socioeconomic profile, all age groups show a similar distribution across rent burden levels in Group One. Renters aged 24–34 represent the largest share across all burden categories (approximately 45–50%), while the share of renters decreases with age.


In contrast, income tier reveals a much clearer pattern of financial vulnerability among low-income renters. At the affordable level, more than 80% of renters come from upper- and middle-income groups, while only 14.5% are low-income. At the burdened level, middle- and upper-income renters still account for about half of this category, while the share of low-income renters rises to 43.2%. At the severely burdened and extreme levels, the share of upper-income renters drops to nearly zero, while low-income renters account for an increasing majority, rising from 78.2% to 94.5%, respectively.


<img width="600" alt="rent_burden_racial_ethnic_profile" src="https://github.com/user-attachments/assets/7072c7e5-5afd-4fb1-a003-dba3f01517d8" />

Much like age, racial and ethnic groups show a relatively consistent distribution across all rent burden categories in Group One. Non-Hispanic White renters represent the largest share (39.1–42.5%), followed by Hispanic/Latino renters (26.6–28.9%). Black/African American and Asian renters account for similar shares, ranging from 10.8–14.9% and 10.9–15.3%, respectively. Other/multi-racial renters represent a smaller share (4.5–5.3%), while Native American renters account for a negligible share across all rent burden levels.


<img width="850" alt="transit_performance_dashboard" src="https://github.com/user-attachments/assets/53143cb1-dfec-43ab-970c-b03348543d86" />


Consistent with the overall transit distribution, private auto remains the most common commuting mode. Interestingly, renters in mixed households who are classified as roommates are less likely to work from home than those in other household types.


<img width="650" alt="transit_mode_income_profile_high_contrast_green" src="https://github.com/user-attachments/assets/11c4c7c2-58ec-45f7-9588-fefd5bfd8ff7" />

Across all transit modes, low-income renters account for the largest share of public transit users (57%) but the smallest share of those who work from home (18.9%). In contrast, middle-income renters represent the largest share of WFH renters (52.5%), followed by upper-income renters (28.6%).

<img width="850" alt="nonfamily_transit_hh_performance_dashboard" src="https://github.com/user-attachments/assets/e51d9e6a-1ce8-4390-867b-ebab2ae8c4b3" />

Again, the "privacy tax" contributes to higher rent burden, while mean commute times remain similar across household types. Single households experience the highest rent burden (33.3%), followed by roommate households (24.1%) and mixed households (17.8%). This pattern is also consistent across transit modes: household types have comparable mean commute times, while rent burden continues to decrease from single to roommate to mixed households. Notably, single households commuting by public transit face the greatest trade-off, experiencing both the highest rent burden and the longest commute time. In contrast, mixed households using active transit experience the lightest trade-off, with the lowest rent burden and the shortest commute time.



### Group Two (Family)

<img width="850" alt="family_housing_dashboard" src="https://github.com/user-attachments/assets/56274dd9-07fe-4de4-9fd7-4005bdc69a8c" />

Overall, the majority of Group Two renters come from family households (97.7%), with only 2.3% from mixed households. Mixed households have a slightly higher share of renters in the affordable category, while family households have higher shares in the burdened, severely burdened, and extreme categories.

Additionally, the weighted mean rent burden in Group Two decreased from 28.3% in 2019 to 27.4% in 2024. This decline was observed across both household types, falling from 28.4% to 27.5% among family households and from 24.5% to 22.6% among mixed households.

<img width="850" alt="family_rent_burden_socioeconomic_profiles" src="https://github.com/user-attachments/assets/46883e5d-9809-41b1-a18e-20e083b47139" />

Regarding the socioeconomic profile, renters nearing retirement (55–64) remain a relatively small share across all rent burden categories (11.9%–13.4%). The shares of renters aged 35–44 and 45–54 increase slightly as rent burden rises. In contrast, renters aged 24–34 represent the largest share in the affordable category, but their proportion decreases as rent burden increases.

In terms of income tier, low-income renters show the largest shift across rent burden categories, representing only 10.1% of affordable renters but accounting for the vast majority of severely burdened (92.7%) and extreme (99.1%) renters. In contrast, upper-income renters are concentrated almost entirely in the affordable category, while middle-income renters also decline sharply as rent burden increases.


<img width="600" alt="family_rent_burden_racial_ethnic_profile" src="https://github.com/user-attachments/assets/c758ac4f-5e53-4766-80c8-485eaa915968" />

Overall, Hispanic/Latino renters represent the majority across all rent burden categories, increasing slightly from 51.3% in the affordable category to 60.7% in the extreme category. In contrast, Non-Hispanic White renters decrease from 24.3% to 16.2% as rent burden increases, while Black/African American, Asian, and Other/multi-racial renters maintain relatively stable shares.


<img width="850" alt="family_mixed_worker_profile_dashboard" src="https://github.com/user-attachments/assets/d62870ba-48aa-4e25-b068-bfd44eb22c7c" />


In family-based households, the number of earners and the presence of children are closely associated with rent burden. Multiple earners without children have the lowest rent burden, representing the largest share of affordable renters in both family (54.1%) and mixed households (71.8%). In contrast, single earners with children face the greatest affordability challenges, with their share increasing substantially as rent burden rises. Mixed households with single earners and children show even greater financial strain, particularly in the extreme burden category. Overall, households with multiple earners tend to have lower rent burdens, while households supporting children on a single income face the greatest affordability challenges.


<img width="850" alt="family_transit_performance_dashboard" src="https://github.com/user-attachments/assets/9d7450c5-b773-4055-825e-0c54840814ad" />


Similarly, most Group Two renters commute by private auto, with a sizable share working from home. Although public transit accounts for a relatively small share, it remains the most common alternative to private auto, followed by active and other transit. This pattern is consistent across both family and mixed households.


<img width="650" alt="family_transit_mode_income_profile" src="https://github.com/user-attachments/assets/5366edf7-bb7c-4008-a911-07e4ce2187a2" />


Across private auto, active, and other transit modes, the income distribution remains relatively consistent, following the overall 30/50/20 pattern. Low-income renters range from 30.6% to 37.1%, middle-income renters from 45.7% to 51.1%, and upper-income renters from 16.3% to 18.3%. Public transit has a higher concentration of low-income renters (48.6%) and a smaller share of upper-income renters (8.5%). In contrast, WFH renters show the opposite pattern, with a higher share of upper-income renters (35.2%) and a lower share of low-income renters (17.2%). These findings highlight a clear contrast between the income profiles of public transit and WFH renters.


<img width="850" alt="family_transit_performance_dashboard copy" src="https://github.com/user-attachments/assets/e3d96930-d076-41b2-9183-e8940b934ca2" />


Overall, family and mixed households show similar rent burden and commute patterns across transit modes. Rent burden remains relatively stable across modes, while commute time varies more substantially, with active transit showing the shortest and public transit the longest commutes. Private auto and other transit show more moderate patterns, with relatively similar rent burdens and commute times. Additionally, mixed households consistently show slightly lower mean rent burdens and commute times across all transit modes, with rent burden ranging from 23.4% to 25.5%, compared with 27.9% to 31.7% for family households.


<img width="850" alt="family_mixed_tradeoff_dashboard_wk_child" src="https://github.com/user-attachments/assets/630d3074-ab12-4c62-86a4-c460d28238cf" />


From a household working structure perspective, commute time remains relatively stable across family household profiles, while rent burden increases as the number of earners decreases and the number of children increases. Mixed households show a similar rent burden pattern, although multiple earners with children and single earners without children experience comparable burden levels. Commute time in mixed households varies slightly more, with households with children generally showing longer commutes than those without. Overall, both family and mixed households show a clear pattern between household resources and rent burden: households with multiple earners and no children have the lowest burden, while single-earner households with children face the greatest affordability challenges.


### Group Three (WFH)


<img width="800" alt="wfh_population_trends_10yr" src="https://github.com/user-attachments/assets/9050a938-b8b0-444a-9e1d-71c0f69e79c0" />


The last group is an additional analysis focusing exclusively on renters who work from home (WFH). All four household groups experienced a significant increase in WFH renters starting in 2020, with numbers continuing to increase or remaining relatively stable through 2021 and 2022 before declining slightly in 2023, reflecting the return-to-office trend.


<img width="850" alt="wfh_dashboard" src="https://github.com/user-attachments/assets/23d200eb-0903-4a3a-9594-3e9bb85fd614" />

Overall, most WFH renters come from non-sharing households, with 61.3% living in family households and 27.0% in single households. In contrast, roommate-only and mixed households account for only 9.5% and 2.2% of WFH renters, respectively.

Interestingly, the share of WFH renters living in family households decreased by 3 percentage points after COVID-19, while the roommate-only share declined by 0.5 percentage points. In contrast, the shares of single and mixed households increased by 3.3 and 0.2 percentage points, respectively.


<img width="800" alt="wfh_rent_burden_trends_corrected" src="https://github.com/user-attachments/assets/c7faa34c-7ee2-49cc-98a9-f2bc57e60637" />

Overall, the average rent burden remained below 50% for all household types throughout the 10-year period, with single households consistently experiencing the highest burden and mixed households the lowest. Rent burden generally declined across household types after COVID-19. Family households exhibited the most consistent trend, while roommate households showed greater stability after COVID-19. Single households experienced a sharp decline in 2020, followed by a gradual increase, whereas mixed households generally saw a decline before stabilizing during the pandemic.


<img width="850" alt="wfh_housing_burden_dashboard" src="https://github.com/user-attachments/assets/0013eb6d-26b1-4cd7-bb28-49045807eb86" />

Overall, 90.8% of WFH renters have a rent burden below 50%, with the majority falling into the affordable category. Again, single households have the lowest shares of renters with a rent burden below 50%, but the highest shares of severely burdened and extremely burdened renters (above 50%) among all household groups. This suggests that even with the flexibility associated with working from home, the "privacy tax" persists for single-person households.


## Modeling

While the EDA describes patterns in the trade-off between housing affordability and commuting, the modeling section aims to examine and predict these patterns more formally. To remain consistent with the EDA, modeling is conducted separately for Group One and Group Two. This project uses two models:

**K-Means Clustering** – Groups renters into clusters based on income, rent burden, commute time, working hours, and age to identify naturally occurring renter profiles.

**Logistic Regression** – Predicts which renters are most likely to experience both high rent burden and long commute times simultaneously, using the 30/30 rule (>30% rent burden and >30-minute commute) as the threshold. It also identifies key demographic and transportation characteristics associated with this outcome.

### K-Means Clustering

#### Group One (Nonfamily Households)

<img width="1000" alt="K-MEAN(G1)" src="https://github.com/user-attachments/assets/08e6ce7e-d9cc-4a29-8bc8-3a977d713b79" />

In Group One (nonfamily households), which includes single households, roommate-only households, and roommates living in mixed households, renters are grouped into five clusters (k = 5). Since these renters manage the housing affordability and commute trade-off at the individual level, the clustering variables focus on individual income, rent burden, commute time, working hours, and age rather than household-level measures.

**Cluster 1** groups renters with the highest average income ($302,559) and the lowest average rent burden (10.5%) among the five clusters. Renters in this cluster are in their mid-career, with an average age of 41.4, and generally work full-time. Interestingly, their average commute time is not the shortest among the five clusters, despite their relatively strong financial position and lower rent burden. This suggests that commute time may not be the primary consideration in their housing choices, which may also reflect other factors such as housing quality, neighborhood characteristics, or personal preferences.


**Cluster 2** groups the youngest renters (average age 31.5) who work an average of 43.8 hours per week, with a relatively low rent burden (23.9%) and the shortest average commute (24 minutes). This cluster has the largest sample size among the five clusters. Despite being the youngest group, their average annual income is the second highest ($72,343). The large sample size and relatively favorable outcomes suggest that this represents a common profile among younger renters who maintain relatively affordable housing costs and shorter commutes.


**Cluster 3** groups renters with the highest average rent burden (58.3%) and lowest average annual income ($32,908), with the third-largest sample size among the five clusters. Renters in this cluster have an average age of 36.8 and the lowest average weekly working hours (35.1) across all clusters, suggesting a concentration of workers with relatively limited earnings and working hours. Interestingly, their average commute time remains relatively moderate at 26.5 minutes, despite having the highest rent burden. This may suggest that maintaining proximity to work is an important consideration for some renters in this cluster, despite their limited financial resources.


**Cluster 4** groups the oldest renters (average age 52.9), with a typical commute time (25.3 minutes) and moderate rent burden (25.4%). This cluster has the second-largest sample size among the five clusters. Renters are generally in their late-career to pre-retirement stage, with an average annual income of $69,191. Similar to Cluster 2, this group manages the trade-off relatively well despite having a moderate income. Their relatively low rent burden may reflect more established housing arrangements or other factors that help maintain housing affordability.


**Cluster 5** has the smallest sample size among the five clusters, with the longest average commute time (72.9 minutes) and a moderate rent burden (26.3%). Renters in this cluster are generally in their young-to-mid career, working full-time and earning a moderate average annual income ($65,381). Although it represents the smallest cluster, this pattern reflects a recognizable housing and commuting trade-off in Los Angeles: accepting substantially longer commutes, potentially from locations farther from major employment centers, to maintain relatively affordable housing costs. This cluster illustrates a different trade-off from Cluster 3, where renters experience high rent burdens despite relatively moderate commute times.


Overall, nonfamily households exhibit two different types of trade-offs. The first, represented by Clusters 1 through 4, involves relatively stable commute times of around 25 minutes, while rent burden varies considerably with income. Higher-income renters generally experience lower rent burdens, suggesting that within a relatively similar commuting range, income plays a larger role in determining housing affordability. The second pattern, represented by Cluster 5, reflects the central trade-off examined in this study: renters accept substantially longer commutes to maintain lower rent burdens and greater financial stability.



<img width="800"  alt="png_nonfamily_renter_bubble_chart_high_legibility-1" src="https://github.com/user-attachments/assets/b85d6e4e-14cf-4856-949a-e5ce4bdab606" />

The scatterplot shows Cluster 1 (red, highest income) and Cluster 3 (green, lowest income) positioned at opposite ends of the chart, highlighting the contrast between income and rent burden. Clusters 2, 4, and 5 overlap densely in the middle-to-left portion of the chart, representing lower-to-moderate income levels. However, a few outliers from Cluster 5 (purple) and Cluster 4 (yellow) extend toward the higher rent burden area, suggesting that some renters in these clusters still experience financial constraints. With bubble size representing commute time, most observations remain within the 30-minute range, while Cluster 5 stands out with noticeably larger bubbles. This reinforces the finding that rent burden and income are the primary sources of variation across most nonfamily renters, while Cluster 5 represents the clearest example of the classic housing affordability and commute trade-off.


#### Group Two (Family Households)

<img width="1000" alt="k-mean(g2)" src="https://github.com/user-attachments/assets/21c0a1a8-82e5-43b4-bded-d18898eb2660" />


In Group Two (family households), which includes family-only households and family members living in mixed households, renters are grouped into six clusters (k = 6), reflecting the additional household-level variables, such as family size, number of family workers, and number of children, that shape this group's trade-off.

**Cluster 1** groups family-based renters with the highest average household income ($218,361) and lowest rent burden (14.3%). Households in this cluster have an average family size of 2.51 and 1.93 earners, with relatively few children (0.3 on average). Renters are generally in their mid-career and work full-time. Interestingly, this cluster closely resembles Cluster 1 in Group One, with a typical commute time of 31.5 minutes despite having the highest household income and greater financial flexibility. This suggests that housing choices may also reflect factors beyond the rent and commute trade-off, such as neighborhood characteristics, housing quality, or manageable commute times for household members.



**Cluster 2** groups family-based renters with the largest average family size (4.39) and highest average number of children (2.03) among the six clusters. It also has the third-largest sample size. With an average of 1.73 earners and household income of $83,141, these households have relatively limited financial resources compared with their larger family size. Despite these constraints, the cluster maintains a moderate rent burden (27.5%) and average commute time (31.3 minutes), suggesting that these households manage the housing affordability and commute trade-off relatively well. However, the combination of a large family size and fewer earners may leave less financial flexibility for other household expenses.



**Cluster 3** groups family-based renters with relatively high average household income ($124,722) and an average family size of 4.14. This cluster has the highest average number of earners (3.16) among the six clusters and relatively few children (0.24 on average), suggesting strong financial capacity supported by multiple working adults. In terms of the trade-off, this cluster maintains a relatively low average rent burden (18.6%) and a typical commute time of 30.6 minutes. This represents a financially stable household group, where multiple earners and fewer children may contribute to greater housing affordability. Similar to Cluster 1, higher household income and greater financial flexibility do not necessarily translate into substantially shorter commute times.



**Cluster 4** groups family-based renters with the lowest average household income ($33,997) and fewest average earners (1.32) among the six clusters. Their average family size is 3.12, with approximately one child per household (1.01). As expected, this cluster also has the highest average rent burden (62.3%), despite maintaining a typical commute time of 30.5 minutes. The combination of low household income and limited earners indicates significant financial pressure in supporting family members. Compared with Cluster 2, which has a higher household income and larger family size, this cluster experiences substantially greater housing affordability challenges. Despite the high rent burden, commute times remain around 30 minutes, suggesting that the primary challenge for this group is housing affordability rather than commuting distance.



**Cluster 5** groups family-based renters with the third-highest average household income ($91,002) and the largest sample size among the six clusters. This cluster represents a relatively young, dual-earner household profile, with an average family size of 2.39, 1.86 earners, and few children (0.22 on average). Renters in this cluster are the youngest among all six clusters, with an average age of 31.5. They manage the trade-off relatively well, with an average rent burden of 25.0% and commute time of 31.2 minutes. Overall, this cluster reflects younger family households with relatively strong earning capacity and manageable housing costs early in their careers.



**Cluster 6** represents the second-largest group and the oldest renters (average age 52.7) among the six clusters. This group has a moderate average household income ($81,381), with 1.66 earners supporting an average family size of 2.69. The relatively small family size and low number of dependent children (0.23) suggest that these households may be at a later family life stage. With an average rent burden of 26.1% and commute time of 31.8 minutes, these households manage the trade-off relatively well, similar to Cluster 5.


Overall, all six clusters maintain average commute times around 30 minutes despite substantial differences in rent burden across household structures. The number of dependent children and earners appears closely associated with rent burden, consistent with the patterns identified in the EDA. Therefore, the trade-off in family-based households appears to shift: rather than balancing commute time against rent burden, families are more likely balancing housing affordability within a relatively consistent commuting range against their household composition and financial capacity.


<img width="800" alt="family_renter_bubble_chart_high_legibility-1" src="https://github.com/user-attachments/assets/614f1ff4-2690-4178-b338-506974b5d3d1" />

Just like nonfamily households, family clusters show the same core pattern: rent burden is strongly associated with income rather than commute time. Cluster 4 (yellow, lowest income) and Cluster 1 (red, highest income) sit at opposite ends of the chart. However, unlike nonfamily renters, the remaining clusters (2, 3, 5, and 6) overlap densely across the middle and right side of the chart, with many households positioned in the higher-income range. This rightward shift reflects the difference between individual and household income: nonfamily renters primarily rely on individual earnings, while family households reflect pooled household resources. Despite this shift, a few outlier bubbles from Cluster 2 extend toward the lower-income area occupied by Cluster 4, suggesting that some family households still experience financial constraints. Unlike nonfamily households, most bubbles across all six clusters remain within the 30-to-60-minute range, with relatively few larger bubbles. This further reinforces that the trade-off for family households is more closely associated with income and rent burden than commute time.


### Logistic Regression (Binomial GLM)


#### Group One (Nonfamily Households)

<img width="390" alt="glm(g1)" src="https://github.com/user-attachments/assets/8f51d6aa-caca-4263-9a80-93fa2fdbdd7a" />

To examine the socioeconomic factors associated with renters experiencing the dual burden (30/30 threshold), a logistic regression model was fitted using upper-income, single households, private auto users, and Non-Hispanic White renters as the baseline categories. All predictors are statistically significant. Most show strong statistical significance (p < 0.001), with Non-Hispanic Native American renters as the exception (p = 0.012), which remains significant at the 0.05 level.


**Income Tier**: 
Income tier shows the strongest association with dual-burden status. Compared with upper-income renters (the reference category), middle-income renters have 13.4 times the odds of experiencing the dual burden, while low-income renters have 43.5 times the odds. This reinforces income as the strongest predictor of dual-burden status among nonfamily renters.


**Household Structure**: 
Compared with single households (the reference category), roommate households have 69% lower odds (OR = 0.31), while mixed households have 89% lower odds (OR = 0.11) of experiencing the dual burden. These results reinforce the "privacy tax" finding from the EDA, showing that shared living arrangements are strongly associated with lower odds of falling into dual-burden status.


**Transit Mode**: 
Compared with private auto commuters (the reference category), public transit renters have 2.57 times the odds of experiencing the dual burden, consistent with the EDA finding that public transit renters face the toughest housing and commute trade-off. Active transit renters, on the other hand, have 77% lower odds (OR = 0.23) of falling into dual-burden status, potentially reflecting their shorter commute times and greater proximity to work.


**Age and Weekly Hours**: 
Both age and weekly hours worked show small but statistically significant negative associations with dual-burden status (OR = 0.99 for both). Each additional year of age and each additional weekly working hour are associated with approximately 1% lower odds of experiencing the dual burden. These effects are relatively small compared with income and household structure, suggesting that age and working hours play a more limited role in explaining dual-burden outcomes among nonfamily renters.


**Race / Ethnicity**: 
Compared with Non-Hispanic White renters (the reference category), most racial and ethnic groups have lower odds of experiencing the dual burden. Hispanic (OR = 0.70), Asian (OR = 0.72), Black (OR = 0.87), and Other/multi-racial (OR = 0.93) renters have 30%, 28%, 13%, and 7% lower odds, respectively. In contrast, Non-Hispanic Native American renters have 22% higher odds (OR = 1.22), although this finding should be interpreted cautiously given the smaller representation of this group in the sample. Overall, differences across racial and ethnic groups are relatively modest compared with the stronger associations observed for income, household type, and transit mode.


<img width="600" alt="model_performance(g1)" src="https://github.com/user-attachments/assets/8cf924e0-3b1f-4d40-9612-0f919b19a329" />

The classification threshold was set at 12%, closely matching the observed prevalence of dual-burden renters (11.8%) in the data, rather than using the default 50% threshold. At this threshold, the model correctly identifies 72.3% of renters who actually experience the dual burden (sensitivity), while correctly identifying 68.0% of renters who do not (specificity). The model achieves an overall accuracy of 68.5% and a balanced accuracy of 70.1%. Overall, the model demonstrates a reasonable ability to identify renters experiencing the dual burden while distinguishing them from those who do not.

<img width="500" alt="nonfamily_glm_roc_curve-1" src="https://github.com/user-attachments/assets/5ca7a8aa-b24f-44ee-96f5-5c86f89179d8" />

<img width="500" alt="nonfamily_glm_weighted_roc_curve-1" src="https://github.com/user-attachments/assets/b0b5b211-970b-43ed-8f37-f792f8366eed" />

The ROC curve shows an AUC of 0.78, indicating that the model has a reasonable ability to distinguish between renters who meet the 30/30 dual-burden threshold and those who do not. The weighted ROC curve, accounting for population weights (PERWT), shows a slightly lower but comparable AUC of 0.77, suggesting that model performance remains consistent when accounting for the broader Los Angeles renter population.

#### Group Two (Family Households)


<img width="410" alt="glm(g2)" src="https://github.com/user-attachments/assets/c17211c9-4dd7-4cd8-894d-f28d7a4663eb" />

To examine the socioeconomic and household characteristics associated with family-based renters experiencing the dual burden (30/30 threshold), a logistic regression model was fitted using upper-income, family households, private auto, and Non-Hispanic White renters as baseline categories. Compared with Group One, this model includes three additional household-level variables: number of dependent children, family size, and number of family workers (earners), reflecting the role of household composition and financial resources in shaping affordability outcomes. Most predictors are statistically significant (p < 0.001), except Other/multi-racial renters (p = 0.064), which does not reach the 0.05 significance level.


**Income Tier**: 
Income tier remains the strongest predictor of dual-burden status in Group Two. Compared with upper-income households (the reference category), middle-income households have 29.2 times the odds of experiencing the dual burden, while low-income households have 136 times the odds. These substantially higher odds ratios highlight the strong association between household income and dual-burden status among family-based renters.


**Household Structure**: 
Unlike Group One, where sharing space was associated with lower odds of dual-burden status, mixed households in Group Two have 64% higher odds (OR = 1.64) of experiencing the dual burden compared with family households (the reference category). This supports the EDA finding that adding a roommate does not necessarily reduce financial strain for family-based households.


**Transit Mode**: 
The transit mode pattern is consistent with Group One. Compared with private auto commuters (the reference category), public transit renters have 2.57 times the odds of experiencing the dual burden, while active transit renters have 77% lower odds (OR = 0.23). This suggests that the association between transit mode and dual-burden status remains consistent across both household groups.


**Age and Weekly Hours**: 
Both age and weekly hours show odds ratios rounded to 1.00, indicating very small associations with dual-burden status among family households. Despite being statistically significant (p < 0.001), these factors have limited practical influence on the model's predicted outcomes.


**Race / Ethnicity**: 
Similar to Group One, most racial and ethnic groups have lower odds of experiencing the dual burden compared with Non-Hispanic White renters (the reference category). The exceptions are Non-Hispanic Native American renters, who have 51% higher odds (OR = 1.51), and Other/multi-racial renters (OR = 1.03), whose result is not statistically significant (p = 0.064).


**Household-Level Variables (New in Group Two)**:
Each additional dependent child is associated with 8% higher odds of experiencing the dual burden (OR = 1.08), while each additional family member is associated with 2% higher odds (OR = 1.02). In contrast, each additional family worker is associated with 29% lower odds (OR = 0.71), highlighting the importance of additional earners in reducing dual-burden risk among family households.



<img width="600" alt="model_performance(g2)" src="https://github.com/user-attachments/assets/42e46c79-b454-44de-94c9-f05a578d18ac" />


The classification threshold was set at 10%, closely matching the actual prevalence of dual-burden family households (10.2%) in the data, rather than using the default 50% threshold. At this threshold, the model correctly identifies 74.5% of family households experiencing the dual burden (sensitivity) and correctly identifies 72.2% of those who do not (specificity). The model achieves an overall accuracy of 72.4% and a balanced accuracy of 73.4%, demonstrating a reasonable ability to identify family households experiencing the dual burden.


<img width="500" alt="family_glm_roc_curve-1" src="https://github.com/user-attachments/assets/9da64081-54af-4253-9687-dce9f5ca9674" />

<img width="500" alt="family_glm_weighted_roc_curve-1" src="https://github.com/user-attachments/assets/32cd6727-975c-4c78-953d-34be47489c5e" />

The ROC curve shows an AUC of 0.80, indicating that the model has a good ability to distinguish between family renters who meet the 30/30 dual-burden threshold and those who do not. The weighted ROC curve, accounting for population weights (PERWT), shows a very similar AUC of 0.79, suggesting that model performance remains consistent when accounting for the broader Los Angeles family renter population. Compared with Group One (AUC: 0.78 unweighted; 0.77 weighted), Group Two demonstrates slightly better predictive performance, potentially reflecting the additional information captured by household-level variables.


## Summary

Overall, this project shows that the classic trade-off between housing affordability and commute time operates differently in Los Angeles County. Rather than renters consistently exchanging lower rent for longer commutes, many stable working renters experience relatively consistent commute times despite the region's traffic conditions. Instead, income and household structure are the primary factors shaping where renters can afford to live and how much of their income is allocated toward housing. This pattern is closely tied to Los Angeles County’s car-dependent urban form, where job centers are spread across the region and private vehicles remain the dominant commuting option. This trade-off may look very different in cities such as Boston or New York, where stronger public transit networks and more walkable urban environments provide more diverse commuting choices and may create a stronger relationship between housing location, commute time, and rent burden.


As this trade-off shifts in Los Angeles County, some renter groups show unexpectedly low rent burden despite limited income, may reflect factors such as housing assistance programs or long-term housing stability. However, these benefits are often limited by strict eligibility requirements, Area Median Income (AMI) thresholds, and changing rental market conditions. As rents continue to rise and neighborhoods experience gentrification, even households receiving assistance may still face significant affordability challenges when the gap between subsidized costs and actual market rents increases. Meanwhile, this project focuses only on stable working renters. Other low-income workers outside this population may experience even greater difficulty balancing housing costs and commuting needs.


Having lived in Los Angeles for a decade, I have personally witnessed the continued increase in housing costs over time. For many renters who want to maintain a reasonable commute, higher rent burden becomes an unavoidable consequence. While Los Angeles has continued investing in public transit improvements, its polycentric urban structure, with employment centers distributed across the county rather than concentrated in a single downtown core, makes it difficult for transit alone to replace car dependency. Therefore, expanding affordable housing, maintaining housing stability, and strengthening assistance programs remain critical strategies for reducing financial pressure among low-income renters in Los Angeles County.


