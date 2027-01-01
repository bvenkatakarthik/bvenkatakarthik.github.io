---
layout: post
title: "CS DS-6 Descriptive Statistics"
author: "Karthik"
categories: journal
tags: [documentation,sample]
---

**Ref**: CodeSignal Data Science Course. Link to the Course: [Link](https://codesignal.com/learn/paths/journey-into-data-science-with-python).

Updated: 1/1/2027 

# Course-2 Data Visualization with Titanic 

# DESCRIPTIVE STATISTICS 

Statistics is a branch of mathematics dealing with data collection, organization, and interpretation. 

In data science, we use statistics to extract meaningful insights and knowledge from data.

Statistics helps us deal with the data's complexity by reducing a complex dataset into a simpler summary. It assists in the presentation and visualization of the data, thereby making our data analysis or machine learning model more precise.

# Descriptive Statistics 

Descriptive statistics summarise and organize the characteristics of a data set. A data set is a collection of responses or observations from a sample or entire population.

In pandas, there's a function called `describe()`, which calculates the basic statistics for all continuous variables, i.e., types of variables that can take on an infinite number of values within a specific range. It provides the count, mean, standard deviation (std), min, quartiles, and max in its output.

First, let's load the dataset. 

```
import seaborn as sns

# Load the dataset
titanic = sns.load_dataset('titanic')

# show the first few rows of data
print(titanic.head())
```

We will now use the `describe()` function. 

Input: 

```
# Generate descriptive statistics
titanic_stats = titanic.describe()
print(titanic_stats)
```

Output: 

```
        survived      pclass         age       sibsp       parch        fare
count  891.000000  891.000000  714.000000  891.000000  891.000000  891.000000
mean     0.383838    2.308642   29.699118    0.523008    0.381594   32.204208
std      0.486592    0.836071   14.526497    1.102743    0.806057   49.693429
min      0.000000    1.000000    0.420000    0.000000    0.000000    0.000000
25%      0.000000    2.000000   20.125000    0.000000    0.000000    7.910400
50%      0.000000    3.000000   28.000000    0.000000    0.000000   14.454200
75%      1.000000    3.000000   38.000000    1.000000    0.000000   31.000000
max      1.000000    3.000000   80.000000    8.000000    6.000000  512.329200
```

# Categorical Data 

Notice how all the categorical columns, like `'sex'` or `'class'`, are missing in the output. By default, `describe()` only includes columns with numerical data.

If you want to include all columns, you need to pass `include='all'` as an argument. Here is how to do it. 

Input: 

```
# Generate descriptive statistics
titanic_stats = titanic.describe(include='all')
print(titanic_stats)
```

Output: 

```
          survived      pclass   sex         age       sibsp       parch  \
count   891.000000  891.000000   891  714.000000  891.000000  891.000000   
unique         NaN         NaN     2         NaN         NaN         NaN   
top            NaN         NaN  male         NaN         NaN         NaN   
freq           NaN         NaN   577         NaN         NaN         NaN   
mean      0.383838    2.308642   NaN   29.699118    0.523008    0.381594   
std       0.486592    0.836071   NaN   14.526497    1.102743    0.806057   
min       0.000000    1.000000   NaN    0.420000    0.000000    0.000000   
25%       0.000000    2.000000   NaN   20.125000    0.000000    0.000000   
50%       0.000000    3.000000   NaN   28.000000    0.000000    0.000000   
75%       1.000000    3.000000   NaN   38.000000    1.000000    0.000000   
max       1.000000    3.000000   NaN   80.000000    8.000000    6.000000   

              fare embarked  class  who adult_male deck  embark_town alive  \
count   891.000000      889    891  891        891  203          889   891   
unique         NaN        3      3    3          2    7            3     2   
top            NaN        S  Third  man       True    C  Southampton    no   
freq           NaN      644    491  537        537   59          644   549   
mean     32.204208      NaN    NaN  NaN        NaN  NaN          NaN   NaN   
std      49.693429      NaN    NaN  NaN        NaN  NaN          NaN   NaN   
min       0.000000      NaN    NaN  NaN        NaN  NaN          NaN   NaN   
25%       7.910400      NaN    NaN  NaN        NaN  NaN          NaN   NaN   
50%      14.454200      NaN    NaN  NaN        NaN  NaN          NaN   NaN   
75%      31.000000      NaN    NaN  NaN        NaN  NaN          NaN   NaN   
max     512.329200      NaN    NaN  NaN        NaN  NaN          NaN   NaN   

       alone  
count    891  
unique     2  
top     True  
freq     537  
mean     NaN  
std      NaN  
min      NaN  
25%      NaN  
50%      NaN  
75%      NaN  
max      NaN
```

Note that for categorical variables, the output has different features – unique, top, and freq. `'unique'` shows the number of distinct objects in the column, `'top'` shows the most frequent object, and `'freq'` shows how many times the top object appears in the column.

# Spread of Data 

Variability, also known as dispersion, is the extent to which data points differ from the center. Two commonly used measures are the **range** and **interquartile range (IQR)**.

The **range** is the difference between a dataset's maximum and minimum values. However, it's sensitive to outliers; extremely high or low values can skew the range.

```
# Calculate the numerical data range
age_range = titanic['age'].max() - titanic['age'].min()
print('Age Range:', age_range) # Age Range: 79.58
```

The **IQR** measures statistical dispersion, or how far apart the data points are. It's the range within which the middle 50% of your data falls. It's a better measure of dispersion than the range because outliers don't affect it.

```
# Calculate the IQR
Q1 = titanic['age'].quantile(0.25)
Q3 = titanic['age'].quantile(0.75)
IQR = Q3 - Q1
print('Age IQR:', IQR) # Age IQR: 17.875
```



