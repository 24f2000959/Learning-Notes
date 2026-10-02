# 1. First 7 questions to ask 
```python
import pandas as pd
df = pd.read_csv("put_url_here")
```
### 1.1 How big is the data
```python
df.shape()
```
### 1.2 How does the data look like
```python
df.head(5)
```
### 1.3 what is datatypes of columns
```python
df.info
```
### 1.4 are there any missing value 
```python
df.isnull().sum()
```
### 1.5 How does the columns looks mathematically
```python
df.describe()
```
### 1.6 duplicate rows 
```python
df.duplicated().sum()
```
### 1.7 correlation between columns and target vatiable  
```python
df.corr()['TargetColumn']
```
**Range : -1 to 1**

**-1** = highly uncorrelated 

**1** = highly correlated 

<br>

---

<br>

# 2. EDA(exploaritary data analysis)
## 2.1 Univariate analysis (single variable analysis)
1 variable = 1 column

2 variable = 2 column

