# Sleep, Health and Lifestyle Analysis
## Project Overview

Sleep is a fundamental component of overall health and well-being. Understanding the factors that influence sleep duration, sleep quality, and sleep disorders can provide valuable insights into how lifestyle and demographic characteristics affect sleep.

This project explores how variables such as gender, age, occupation, stress level, physical activity, heart rate, and daily steps influence sleep outcomes. Using statistical analysis, data visualization, and clustering techniques in R, the project identifies patterns and relationships that help explain differences in sleep health across individuals.

The analysis combines exploratory data analysis, statistical modeling, and clustering methods to uncover meaningful insights about sleep behavior and lifestyle factors.

## Dataset Description

The dataset used in this project contains information about individuals’ sleep habits, lifestyle behaviors, and health indicators.

### Key variables include:

|**Variable**	|**Description**|
| --------|--------------|
|Age	              | Age of the individual|
|Gender	| Male or Female|
|Occupation	| Job category|
|Sleep Duration	| Average hours of sleep per night|
|Quality of Sleep	| Self-reported sleep quality score|
|Stress Level	| Stress score reported by individuals|
|Physical Activity Level	| Level of daily physical activity|
|Heart Rate	| Average heart rate|
|Daily Steps	| Average number of steps per day|
|Sleep Disorder	| Sleep condition (None, Insomnia, Sleep Apnea)|

This dataset enables analysis of both behavioral patterns and physiological indicators related to sleep health.


## Tools and Technologies
**Programming Language**

- R

**Development Environment**

- RStudio

**Libraries**

- **dplyr:** data cleaning and manipulation

- **ggplot2:** data visualization

- **corrplot:** correlation visualization

- **cluster:** clustering algorithms

- **clValid:** cluster validation

- **factoextra:** clustering visualization

These tools allow efficient data analysis, visualization, and statistical modeling.

## Key Analysis Questions

This project explores several important questions related to sleep health.

**1. How do sleep duration, sleep quality, and sleep disorders vary across demographic groups?**

The analysis examines differences in sleep patterns across:

- Gender

- Age groups

- Occupations

This helps identify whether specific demographic groups experience different sleep behaviors.

**2. Is there a relationship between stress, physical activity, and sleep health?**

Correlation and regression models are used to analyze how:

- Stress level

- Physical activity level

affect:

- Sleep duration

- Quality of sleep

**3. Can individuals be grouped into meaningful lifestyle clusters?**

Clustering techniques are applied to identify groups of individuals with similar characteristics such as:

- Stress level

- Physical activity

- Sleep patterns

- Heart rate

- Daily steps

- Statistical Analysis

- Correlation Analysis

A correlation matrix was used to examine relationships between key variables.

## Important findings include:

- Strong negative relationship between stress and sleep quality

- Strong negative relationship between stress and sleep duration

- Strong positive relationship between sleep duration and sleep quality

This suggests that individuals experiencing higher stress tend to have poorer sleep outcomes.

## Regression Analysis

Two regression models were created.

### Model 1: Sleep Duration

Predictors:

- Physical activity level

- Stress level

Findings:

- Stress significantly reduces sleep duration

- Physical activity slightly improves sleep duration

### Model 2: Quality of Sleep

Predictors:

- Physical activity level

- Stress level

Findings:

- Stress strongly reduces sleep quality

- Physical activity has a positive but smaller effect

The model explains a large portion of the variation in sleep quality.

## Clustering Analysis

Clustering methods were used to identify groups of individuals with similar health and lifestyle profiles.

Methods tested:

- Hierarchical clustering

- K-Means clustering

- PAM clustering

Cluster validation techniques were used to determine the most meaningful cluster structure.

The clustering results reveal distinct lifestyle groups based on activity levels and health indicators.

# Visual Highlights

### Sleep Duration by Gender
Females show slightly higher average sleep duration than males, with a somewhat higher median and broader distribution across observations.

![Sleep Duration by Gender](Graphs/sleep-duration-gender.png)

### Quality of Sleep by Gender
The distribution of sleep quality scores suggests that females generally report better sleep quality than males.

![Quality of Sleep by Gender](Graphs/quality-of-sleep-gender.png)

### Sleep Duration by Age Group
Sleep duration tends to increase across age groups, with older individuals showing higher median sleep duration in the dataset.

![Sleep Duration by Age Group](Graphs/sleep-duration-age-group.png)

### Sleep Disorder Prevalence by Occupation
Sleep disorder prevalence varies considerably across occupations, with some roles showing higher levels of insomnia or sleep apnea than others.

![Sleep Disorder Prevalence by Occupation](Graphs/sleep-disorder-occupation.png)

### Correlation Matrix
The correlation matrix highlights that stress level is strongly negatively associated with both sleep duration and sleep quality, while sleep duration and sleep quality are strongly positively related.

![Correlation Matrix](Graphs/correlation-matrix.png)

### Cluster Dendrogram
Hierarchical clustering reveals two broad groups of individuals based on scaled health and lifestyle variables, suggesting distinct behavioral profiles in the dataset.

![Cluster Dendrogram](Graphs/cluster-dendogram.png)

### Clustering Based on Heart Rate and Daily Steps
The clustering plot shows how individuals can be segmented into groups with different combinations of heart rate and daily activity, revealing distinct lifestyle and fitness-related profiles.

![Heart Rate and Daily Steps Clustering](Graphs/heart-rate-daily-steps-clustering.png)

## Key Insights

The analysis produced several important findings:

- Stress level is the strongest predictor of poor sleep health

- Higher stress is associated with shorter sleep duration and lower sleep quality

- Physical activity has a positive relationship with sleep outcomes

- Sleep duration and sleep quality are strongly correlated

- Demographic factors such as age and occupation influence sleep patterns

- Distinct lifestyle clusters exist based on activity levels and health indicators

## Conclusion

This project demonstrates how data analysis techniques can be applied to explore complex relationships between lifestyle behaviors and sleep health. The findings highlight the importance of stress management and physical activity in maintaining healthy sleep patterns.

By combining exploratory analysis, statistical modeling, and clustering techniques, the project provides a comprehensive view of how demographic and behavioral factors interact to shape sleep outcomes.
