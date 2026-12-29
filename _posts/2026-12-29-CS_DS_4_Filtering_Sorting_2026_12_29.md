---
layout: post
title: "CS DS-4 Filtering"
author: "Karthik"
categories: journal
tags: [documentation,sample]
---

**Ref**: CodeSignal Data Science Course. Link to the Course: [Link](https://codesignal.com/learn/paths/journey-into-data-science-with-python).

Updated: 29/12/2026 

# Course-1 Numpy and Pandas with Titanic Dataset 

#  FILTERING AND SORTING

We will consider Data Filtering and Sorting with Pandas. 

You'll learn how to narrow down your data to match certain criteria and arrange it in a particular order.

In the real world, data analysis isn't about dealing with entire datasets but concerning yourself with specific slices of it. For instance, in our `Titanic` dataset, you might be interested in passengers who survived or those within a certain age group. How about arranging the data based on `Fare` or `Age`? That's where data filtering and sorting come into play. 

# Fundamental Data Filtering in Pandas 

Data filtering is a powerful tool that allows you to extract a subset of your data that meets certain conditions.

Suppose you're interested in data related to passengers who survived the Titanic disaster. How would you extract this data? With Pandas, you can do this using boolean indexing. Here's how it works:

```
import seaborn as sns
import pandas as pd

# Load dataset
titanic_df = sns.load_dataset('titanic')

# Filter passengers who survived
survivors = titanic_df[titanic_df['survived'] == 1]
print(survivors.head())

"""
   survived  pclass     sex   age  ...  deck  embark_town  alive  alone
1         1       1  female  38.0  ...     C    Cherbourg    yes  False
2         1       3  female  26.0  ...   NaN  Southampton    yes   True
3         1       1  female  35.0  ...     C  Southampton    yes  False
8         1       3  female  27.0  ...   NaN  Southampton    yes  False
9         1       2  female  14.0  ...   NaN    Cherbourg    yes  False

[5 rows x 15 columns]
"""
```

In this code, the `titanic_df['survived'] == 1` creates a boolean mask, a sequence of `True` and `False`, where `True` corresponds to passengers who survived and `False` to those who didn't. When applied to the DataFrame, it returns only the rows where the mask is `True`, that is, the survivors' data.

# Sorting Data with Pandas 

Once we have our filtered data, it's often useful to sort it based on a particular column. For example, we might want to order the survivors' data by age. To do this, we'll use Pandas `sort_values()` method:

```
# Sort survivors by age
sorted_df = survivors.sort_values('age')
print(sorted_df.head())

"""
     survived  pclass     sex   age  ...  deck  embark_town  alive  alone
803         1       3    male  0.42  ...   NaN    Cherbourg    yes  False
755         1       2    male  0.67  ...   NaN  Southampton    yes  False
644         1       3  female  0.75  ...   NaN    Cherbourg    yes  False
469         1       3  female  0.75  ...   NaN    Cherbourg    yes  False
831         1       2    male  0.83  ...   NaN  Southampton    yes  False

[5 rows x 15 columns]
"""
```

The `sort_values()` method arranges the DataFrame in ascending order of the column passed to it as an argument. In our case, it's the `age` column. The `head()` function then displays the first 5 rows of the sorted DataFrame.

(Personal: Why have the ages become decimals?)

(Personal: Ok they seem to be children.) 

# Sorting by Multiple Columns 

Sometimes, sorting by a single column isn't enough. For instance, what if you want to sort by class and then age within each class? That's where multiple-column sorting comes in. Let's sort our DataFrame first by class ('pclass') in descending order, then by age within each class in ascending order.

```
# Sort survivors by class and age
sorted_df = survivors.sort_values(['pclass', 'age'], ascending=[False, True])
print(sorted_df.head())

"""
     survived  pclass     sex   age  ...  deck  embark_town  alive  alone
803         1       3    male  0.42  ...   NaN    Cherbourg    yes  False
469         1       3  female  0.75  ...   NaN    Cherbourg    yes  False
644         1       3  female  0.75  ...   NaN    Cherbourg    yes  False
172         1       3  female  1.00  ...   NaN  Southampton    yes  False
381         1       3  female  1.00  ...   NaN    Cherbourg    yes  False

[5 rows x 15 columns]
"""
```

In this case, we are passing a list of column names to the `sort_values()` function and defining the sort order for each column with `ascending=[False, True]`. This tells pandas to sort by 'pclass' in descending order (from third class to first class) and then sort each class by `age` in ascending order (from youngest to oldest within each class).

# Multiple Conditions in Data Filtering 

Real-world scenarios often require us to filter data using more complex conditions. For instance, you might want data on female passengers who survived. You can achieve this by combining conditions.

```
# Filter female passengers who survived
female_survivors = titanic_df[
    (titanic_df['survived'] == 1) & (titanic_df['sex'] == 'female')
]
print(female_survivors.head())

"""
   survived  pclass     sex   age  ...  deck  embark_town  alive  alone
1         1       1  female  38.0  ...     C    Cherbourg    yes  False
2         1       3  female  26.0  ...   NaN  Southampton    yes   True
3         1       1  female  35.0  ...     C  Southampton    yes  False
8         1       3  female  27.0  ...   NaN  Southampton    yes  False
9         1       2  female  14.0  ...   NaN    Cherbourg    yes  False

[5 rows x 15 columns]
"""
```

In this code snippet, `&` stands for the logical `AND` operator. Thus, the code filters data for passengers who survived (`'survived' == 1`) **and** who are female (`'sex' == 'female'`). The resulting DataFrame, `female_survivors`, contains information only about women who survived the tragedy.

# Examples 

**Eg**: Let's adjust the above code to shift our lens to passengers who were _children_ and _did survive_ the disastrous event. We are only considering passengers aged `10` or less and have _survived_.

**Ans)** Input: 

```
# Importing required libraries
import seaborn as sns
import pandas as pd
  
# Load Titanic dataset
titanic_df = sns.load_dataset('titanic')
  
# Filter down to passengers aged between 20 and 30 who did not survive
filtered_data = titanic_df[
    (titanic_df['age'] <= 10) & (titanic_df['survived'] == 1)
]
  
# Sort the filtered data by fare paid and age
sorted_data = filtered_data.sort_values(['fare', 'age'], ascending=[True, False])
  
# Display the first 10 rows of the sorted DataFrame
print(sorted_data.head(10))
```

Output: 

```
     survived  pclass     sex   age  ...  deck  embark_town  alive  alone
803         1       3    male  0.42  ...   NaN    Cherbourg    yes  False
869         1       3    male  4.00  ...   NaN  Southampton    yes  False
172         1       3  female  1.00  ...   NaN  Southampton    yes  False
479         1       3  female  2.00  ...   NaN  Southampton    yes  False
751         1       3    male  6.00  ...     E  Southampton    yes  False
777         1       3  female  5.00  ...   NaN  Southampton    yes   True
691         1       3  female  4.00  ...   NaN    Cherbourg    yes  False
755         1       2    male  0.67  ...   NaN  Southampton    yes  False
381         1       3  female  1.00  ...   NaN    Cherbourg    yes  False
489         1       3    male  9.00  ...   NaN  Southampton    yes  False

[10 rows x 15 columns]

```






