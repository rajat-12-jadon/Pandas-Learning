# 🐼 Pandas Notes

## What is Pandas?

Pandas is an open-source Python library used for:

* Data Analysis
* Data Cleaning
* Data Manipulation
* Data Transformation
* Data Exploration

It provides two main data structures:

1. Series (1-Dimensional)
2. DataFrame (2-Dimensional)

---

# Importing Pandas

```python
import pandas as pd
```

---

# 1. Pandas Series

A Series is a one-dimensional labeled array capable of holding any data type.

### Creating a Series from List

```python
import pandas as pd

data = [10,20,30,40]

s = pd.Series(data)

print(s)
```

Output:

```text
0    10
1    20
2    30
3    40
dtype: int64
```

---

### Creating Series with Custom Index

```python
s = pd.Series(
    [10,20,30],
    index=['a','b','c']
)
```

---

### Creating Series from Dictionary

```python
data = {
    "India": 140,
    "China": 141,
    "USA": 34
}

s = pd.Series(data)
```

---

### Series Attributes

```python
s.index
s.values
s.shape
s.size
s.dtype
```

---

### Indexing

```python
s[0]
```

---

### Slicing

```python
s[0:3]
```

---

# 2. DataFrames

A DataFrame is a 2-dimensional table consisting of rows and columns.

---

### Creating DataFrame

```python
data = {
    "Name":["Rajat","Priya"],
    "Age":[23,22]
}

df = pd.DataFrame(data)
```

---

### Viewing Data

```python
df.head()
df.tail()
```

---

### Information About Dataset

```python
df.info()
```

Provides:

* Columns
* Data Types
* Null Values

---

### Statistical Summary

```python
df.describe()
```

Provides:

* Mean
* Median
* Standard Deviation
* Min
* Max
* Quartiles

---

### Shape

```python
df.shape
```

Returns:

```text
(rows, columns)
```

---

### Columns

```python
df.columns
```

---

# 3. Selecting Data

---

### Single Column

```python
df['Name']
```

---

### Multiple Columns

```python
df[['Name','Age']]
```

---

### Row Selection

```python
df.loc[0]
```

---

# loc[] vs iloc[]

## loc[]

Label Based Selection

```python
df.loc[0,'Name']
```

---

## iloc[]

Position Based Selection

```python
df.iloc[0,0]
```

---

### Difference

```python
loc   → labels
iloc  → positions
```

---

# 4. Filtering Data

### Example

```python
df[df['Age'] > 18]
```

---

### Multiple Conditions

```python
df[
    (df['Age'] > 18)
    &
    (df['Marks'] > 80)
]
```

---

# 5. Sorting Data

### Ascending

```python
df.sort_values(
    by='Age'
)
```

---

### Descending

```python
df.sort_values(
    by='Age',
    ascending=False
)
```

---

# 6. Missing Data Handling

Missing values are represented as:

```python
NaN
```

---

### Check Missing Values

```python
df.isnull()
```

---

### Count Missing Values

```python
df.isnull().sum()
```

---

### Remove Missing Values

```python
df.dropna()
```

---

### Fill Missing Values

```python
df.fillna(0)
```

---

### Fill With Mean

```python
df['Age'].fillna(
    df['Age'].mean()
)
```

---

# 7. GroupBy

Used to group data based on categories.

Example:

```python
df.groupby('Department')
```

---

### Aggregation

```python
df.groupby(
    'Department'
)['Salary'].mean()
```

---

### Multiple Aggregations

```python
df['Salary'].agg(
    [
        'sum',
        'mean',
        'min',
        'max',
        'count',
        'median'
    ]
)
```

---

# 8. Pivot Tables

Used for summarizing data.

---

### Syntax

```python
pd.pivot_table(
    data=df,
    values='Sales',
    index='Region',
    aggfunc='sum'
)
```

---

### Common Aggregations

```python
sum
mean
count
max
min
```

---

# 9. Merging DataFrames

Similar to SQL JOIN.

---

### Inner Join

```python
pd.merge(
    df1,
    df2,
    on='ID'
)
```

---

### Left Join

```python
pd.merge(
    df1,
    df2,
    how='left'
)
```

---

### Right Join

```python
pd.merge(
    df1,
    df2,
    how='right'
)
```

---

### Outer Join

```python
pd.merge(
    df1,
    df2,
    how='outer'
)
```

---

# 10. Concatenation

Combine DataFrames vertically or horizontally.

```python
pd.concat([df1,df2])
```

---

# 11. Operations

---

### Apply Function

```python
df['Age'].apply(
    lambda x:x+5
)
```

---

### Unique Values

```python
df['Country'].unique()
```

---

### Count Unique

```python
df['Country'].nunique()
```

---

### Value Counts

```python
df['Country'].value_counts()
```

---

# 12. Feature Engineering

Creating new useful features from existing data.

---

### Example

```python
df['FullName'] = (
    df['FirstName']
    + " "
    + df['LastName']
)
```

---

### Extract Year

```python
df['Year'] = pd.to_datetime(
    df['Date']
).dt.year
```

---

### Extract Month

```python
df['Month'] = pd.to_datetime(
    df['Date']
).dt.month
```

---

# 13. Exploratory Data Analysis (EDA)

EDA is used to understand data before building models.

---

### Common Questions

```python
df.shape
df.info()
df.describe()
df.isnull().sum()
df.columns
```

---

### Examples from Countries Dataset

* Highest population country
* Lowest population country
* Top 5 democracy scores
* Region-wise analysis
* Political leader analysis
* Missing value analysis
* Republic count analysis

---

# Commonly Used Functions

```python
pd.Series()
pd.DataFrame()

head()
tail()

shape
columns

info()
describe()

loc[]
iloc[]

isnull()
fillna()
dropna()

groupby()
agg()

pivot_table()

merge()
concat()

sort_values()

value_counts()
unique()
nunique()

apply()
```

---

# Learning Outcome

After completing Pandas fundamentals, you should be able to:

✅ Work with Series and DataFrames

✅ Clean real-world datasets

✅ Handle missing values

✅ Filter and sort data

✅ Group and aggregate information

✅ Merge multiple datasets

✅ Create Pivot Tables

✅ Perform Feature Engineering

✅ Conduct Exploratory Data Analysis (EDA)

✅ Prepare data for Visualization and Machine Learning

---

# Pandas Roadmap Position

```text
Python
   ↓
NumPy
   ↓
Pandas ✅
   ↓
Matplotlib
   ↓
Seaborn
   ↓
Scikit-Learn
   ↓
Machine Learning
```
