---
layout: post
title: "CS DS-3 Descriptive Statistics"
author: "Karthik"
categories: journal
tags: [documentation,sample]
---

**Ref**: CodeSignal Data Science Course. Link to the Course: [Link](https://codesignal.com/learn/paths/journey-into-data-science-with-python).

Updated: 29/12/2026 

# Course-1 Numpy and Pandas with Titanic Dataset 

#  DESCRIPTIVE STATISTICS 

We will see how to use Numpy and Pandas to perform descriptive statistical analysis on a dataset.

By the end of this lesson, you will have gained the ability to calculate measures of central tendencies such as mean, median, and mode and understand how to interpret measures of variability, quartiles, and percentiles.

Why should we care about learning descriptive statistics? Descriptive statistics provide powerful, informative summaries of our data, allowing us to understand the nature and distribution of our data even before embarking on any form of machine learning or data prediction. Armed with this understanding, we are better equipped to carry out accurate analyses and produce meaningful insights from our data.

# Descriptive Statistics 

# Measures of Central Tendency

Descriptive statistics are appropriately named, as they provide insights into the main features of our data. Let's start with the `Titanic dataset` and calculate some basic statistics for the age of passengers: the mean, median, and mode.

```
import numpy as np
import pandas as pd
import seaborn as sns

# Load Titanic dataset
titanic_df = sns.load_dataset('titanic')

mean_age = titanic_df['age'].mean()
median_age = titanic_df['age'].median()
mode_age = titanic_df['age'].mode()[0]

print(f"Mean age: {mean_age}") # Mean age: 29.69911764705882
print(f"Median age: {median_age}") # Median age: 28.0
print(f"Mode age: {mode_age}") # Mode age: 24.0
```

The code calculates and displays the mean (average), median (middle value), and mode (most frequently occurring value) of the `age` column. These are measures of central tendency, and they give us a general picture of the age distribution of passengers aboard the Titanic.

# Measures of Variability: Standard Deviation

Apart from measures of central tendency, there is another important style of measurement in statistics - measures of dispersion (variability). 

One of the common ways to gauge the variability in a dataset is via the standard deviation, which measures how much the values in a dataset vary around the mean. A super low standard deviation indicates a dataset with values clustered around the mean, while a higher standard deviation represents a wider spread around the mean. 

For our Titanic dataset, we can calculate the standard deviation of age as follows:

```
# Standard deviation
std_dev_age = np.std(titanic_df['age'])

print(f"Standard deviation of age: {std_dev_age}") # Standard deviation of age: 14.516321150817316
```

# Quartiles and Percentiles 

Let's dig deeper and start looking at the division of data into segments with quartiles and percentiles. Quartiles and percentiles are in essence, a way to cut our data into equal segments. The 25th percentile, for example, is equivalent to the first quartile, and the 75th percentile is the third quartile.

```
# Quartiles and percentiles
# Using Numpy
Q1_age_np = np.percentile(titanic_df['age'].dropna(), 25) # dropna is being used to drop NA values (missing values)
Q3_age_np = np.percentile(titanic_df['age'].dropna(), 75)

print(f"First quartile of age (Numpy): {Q1_age_np}")
print(f"Third quartile of age (Numpy): {Q3_age_np}")

# Output:
# First quartile of age (Numpy): 20.125
# Third quartile of age (Numpy): 38.0

# Using Pandas
Q1_age_pd = titanic_df['age'].quantile(0.25)
Q3_age_pd = titanic_df['age'].quantile(0.75)

print(f"First quartile of age (Pandas): {Q1_age_pd}")
print(f"Third quartile of age (Pandas): {Q3_age_pd}")

# Output:
# First quartile of age (Pandas): 20.125
# Third quartile of age (Pandas): 38.0
```

The executed Python code first calculates and prints the first and third quartiles for the `age` column of our Titanic dataset using NumPy. It then repeats the calculation using Pandas, giving the same results. 

We used `np.percentile()` function and `.quantile()` method on the age column, and got the same results. 

With these quartiles, we can immediately understand more about the age distribution of passengers on board the Titanic. For instance, we now know that 50% of passengers were between the ages of `Q1_age_np` (around 20 years old) and `Q3_age_np` (approximately 38 years old).

# Examples 

**Eg**: Consider the descriptive statistics of the fares in Titanic dataset. 

**Ans)** Input: 

```
import pandas as pd
import numpy as np
import seaborn as sns
  
# Load Titanic data
titanic_df = sns.load_dataset('titanic')
  
# Measure of central tendency
mean_fare = titanic_df['fare'].mean()
median_fare = titanic_df['fare'].median()
mode_fare = titanic_df['fare'].mode()[0]
  
# Display the Measures of the central tendency
print("The Mean fare was: ", mean_fare)
print("The Median fare was: ", median_fare)
print("The Mode fare was: ", mode_fare)
  
# Measure of dispersion
std_dev_fare = np.std(titanic_df['fare'])
  
# Display the measure of dispersion
print("The Standard Deviation of fare was: ", std_dev_fare)
  
# Quartiles
Q1_fare = titanic_df['fare'].quantile(0.25)
Q3_fare = titanic_df['fare'].quantile(0.75)
  
# Display Quartiles
print("The First Quartile of fare was: ", Q1_fare)
print("The Third Quartile of fare was: ", Q3_fare)
```

Output: 

```
The Mean fare was:  32.204207968574636
The Median fare was:  14.4542
The Mode fare was:  8.05
The Standard Deviation of fare was:  49.6655344447741
The First Quartile of fare was:  7.9104
The Third Quartile of fare was:  31.0
```

**Eg**: Consider the descriptive statistics of both age and fare in the Titanic dataset. 

**Ans)** Input: 

```
import numpy as np
import pandas as pd
import seaborn as sns
  
# Load Titanic dataset
titanic_df = sns.load_dataset('titanic')
  
# Calculate the mean, median, and mode for the age and fare columns
mean_age_fare = titanic_df[['age', 'fare']].mean()
median_age_fare = titanic_df[['age', 'fare']].median()
mode_age_fare = titanic_df[['age', 'fare']].mode().iloc[0]
  
print(f"Mean of age and fare: \n{mean_age_fare}\n")
print(f"Median of age and fare: \n{median_age_fare}\n")
print(f"Mode of age and fare: \n{mode_age_fare}\n")
```

Output: 

```
Mean of age and fare: 
age     29.699118
fare    32.204208
dtype: float64

Median of age and fare: 
age     28.0000
fare    14.4542
dtype: float64

Mode of age and fare: 
age     24.00
fare     8.05
Name: 0, dtype: float64

```