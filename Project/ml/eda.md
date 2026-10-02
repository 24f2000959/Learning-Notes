<h1 align="center">EDA<h1>

## Imports
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import warnings
warnings.filterwarnings('ignore')
```
### Basic things to do in EDA:
```
1. The shape or dimension of my data
2. The info of the data
3. The descriptive statistics (numerical columns)
4. Correlation
5. Missing values
6. Duplicates
7. data-types
```

#### 1. load dataset
```python
df = sns.load_dataset('titanic')
```

- `df.head()`
- `df.shape`
- `df.info`
- sepearting categorical and numerical columns
```python
cat_cols = df.select_dtypes(include='object').columns
num_cols = df.select_dtypes(include='number').columns
```
- `df.describe().T`
- `df.duplicated().sum()`
- `df.isnull().sum()`
- `df['columnsname'].unique()`
- `df['columnsname'].nunique()`
- `df['columnsname'].value_counts()`
- heatmap
```python
sns.heatmap(df[num_cols].corr(),annot=True)

# annot=Ture --> andar no. likhe ayenge 
```
- bar chart
```python
plt.bar(df["age"], height=20)
```
- histogram
```python
plt.hist(df['age'])
```
- pie chart
```python
plt.pie(df['age'])
```

#### Bivariate EDA -> exploring 2 columns at a time.
- Box plot (to check outliers)
```python
sns.boxplot(x='embark_town', y='fare', data=df)
```

#### outlier
```python
IQR = df['fare'].quantile(0.75) - df['fare'].quantile(0.25)

lower_limit = df['fare'].quantile(0.25) - (IQR * 1.5)
upper_limit = df['fare'].quantile(0.75) + (IQR * 1.5)

outliers = df[(df['fare'] < lower_limit) | (df['fare'] > upper_limit)]
```

- `df.groupby('sex')['survived'].mean()`
