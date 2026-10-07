# Loading the dataset
```python
from sklearn.datasets import fetch_california_housing
```
In order to analyze the dataset, let's load it as a dataframe.
```python
california_housing = fetch_california_housing(as_frame=True)
type(california_housing)
```
```
output : type(california_housing)
```
The bunch object is a dictionary like object with the following attributes:
* `data`, which is a pandas object (since `as_frame=True`). Each row corresponds to 8 feature values.  
* `target` value contains average house value in units of 100,000. This is also a pandas object (since `as_frame=True`)
* `feature_names` is an array of ordered feature names used in the dataset.
* `DESCR` contains description of the dataset.
* `frame` contains dataframe with data and target.

Each of these attributes can be accessed as `<bunch_object>.key`. In our case, we can access these features as follows:  
* `california_housing.data` gives us access to contents of `data` key.
* `california_housing.target` gives us access to contents of `target` key.
* `california_housing.feature_names` gives us access to contents of `feature_names` key.
* `california_housing.DESCR` gives us access to contents of `DESCR` key.
* `california_housing.frame` gives us access to contents of `frame` key.

# Dataset exploration
## STEP 1. Dataset description

Let's look at the description of the dataset
```python
print(california_housing.DESCR)
```
```output
.. _california_housing_dataset:

California Housing dataset
--------------------------

**Data Set Characteristics:**

    :Number of Instances: 20640

    :Number of Attributes: 8 numeric, predictive attributes and the target

    :Attribute Information:
        - MedInc        median income in block group
        - HouseAge      median house age in block group
        - AveRooms      average number of rooms per household
        - AveBedrms     average number of bedrooms per household
        - Population    block group population
        - AveOccup      average number of household members
        - Latitude      block group latitude
        - Longitude     block group longitude

    :Missing Attribute Values: None

This dataset was obtained from the StatLib repository.
https://www.dcc.fc.up.pt/~ltorgo/Regression/cal_housing.html
...

    - Pace, R. Kelley and Ronald Barry, Sparse Spatial Autoregressions,
      Statistics and Probability Letters, 33 (1997) 291-297

Output is truncated. View as a scrollable element or open in a text editor. Adjust cell output settings...
```
Note down key statistics from this description such as number of examples (or sample or instances) from the description.  
* There are  **20640 examples** in the dataset.
* There are **8 numerical attributes** per example.
* The target label is median house value.
* There are **no missing values** in this dataset.

## STEP 2. Examine shape of feature matrix.

Number of examples and features can be obtained via `shape` of `california_housing.data`.
```python
california_housing.data.shape
```
```
output : (20640, 8)
```
```python
type(california_housing.data)
```
```
output : pandas.core.frame.DataFrame
```
## STEP 3. Examine shape of label  
Let's looks at the shape of the label vector.

```python
california_housing.target.shape
```
```
output : (20640,)
```
Target contains 20640 labels - one for each example.
```python
type(california_housing.target)
```
```
output : pandas.core.series.Series
```
## STEP 4. Feature names  
Let's find out names of the attributes.
```python
california_housing.feature_names
```
```
['MedInc',
 'HouseAge',
 'AveRooms',
 'AveBedrms',
 'Population',
 'AveOccup',
 'Latitude',
 'Longitude']
```
Note the attributes and their description, which is a key step in understanding the data.

* MedInc - median income in block
* HouseAge - median house age in block
* AveRooms - average number of rooms
* AveBedrms - average number of bedrooms
* Population - block population
* AveOccupancy - average house occupancy
* Latitude - house block latitude
* Longitude - house block longitude

## STEP 5. Examine sample training examples
Let's look at a few training examples along with labels.

```python
california_housing.frame.head()
```
<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>MedInc</th>
      <th>HouseAge</th>
      <th>AveRooms</th>
      <th>AveBedrms</th>
      <th>Population</th>
      <th>AveOccup</th>
      <th>Latitude</th>
      <th>Longitude</th>
      <th>MedHouseVal</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>8.3252</td>
      <td>41.0</td>
      <td>6.984127</td>
      <td>1.023810</td>
      <td>322.0</td>
      <td>2.555556</td>
      <td>37.88</td>
      <td>-122.23</td>
      <td>4.526</td>
    </tr>
    <tr>
      <th>1</th>
      <td>8.3014</td>
      <td>21.0</td>
      <td>6.238137</td>
      <td>0.971880</td>
      <td>2401.0</td>
      <td>2.109842</td>
      <td>37.86</td>
      <td>-122.22</td>
      <td>3.585</td>
    </tr>
    <tr>
      <th>2</th>
      <td>7.2574</td>
      <td>52.0</td>
      <td>8.288136</td>
      <td>1.073446</td>
      <td>496.0</td>
      <td>2.802260</td>
      <td>37.85</td>
      <td>-122.24</td>
      <td>3.521</td>
    </tr>
    <tr>
      <th>3</th>
      <td>5.6431</td>
      <td>52.0</td>
      <td>5.817352</td>
      <td>1.073059</td>
      <td>558.0</td>
      <td>2.547945</td>
      <td>37.85</td>
      <td>-122.25</td>
      <td>3.413</td>
    </tr>
    <tr>
      <th>4</th>
      <td>3.8462</td>
      <td>52.0</td>
      <td>6.281853</td>
      <td>1.081081</td>
      <td>565.0</td>
      <td>2.181467</td>
      <td>37.85</td>
      <td>-122.25</td>
      <td>3.422</td>
    </tr>
  </tbody>
</table>
</div>

The dataset contains aggregated data about each district in California.

## STEP 6. Examine features
Let's look at the features.
```python
california_housing.data.head()
```
<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>MedInc</th>
      <th>HouseAge</th>
      <th>AveRooms</th>
      <th>AveBedrms</th>
      <th>Population</th>
      <th>AveOccup</th>
      <th>Latitude</th>
      <th>Longitude</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>8.3252</td>
      <td>41.0</td>
      <td>6.984127</td>
      <td>1.023810</td>
      <td>322.0</td>
      <td>2.555556</td>
      <td>37.88</td>
      <td>-122.23</td>
    </tr>
    <tr>
      <th>1</th>
      <td>8.3014</td>
      <td>21.0</td>
      <td>6.238137</td>
      <td>0.971880</td>
      <td>2401.0</td>
      <td>2.109842</td>
      <td>37.86</td>
      <td>-122.22</td>
    </tr>
    <tr>
      <th>2</th>
      <td>7.2574</td>
      <td>52.0</td>
      <td>8.288136</td>
      <td>1.073446</td>
      <td>496.0</td>
      <td>2.802260</td>
      <td>37.85</td>
      <td>-122.24</td>
    </tr>
    <tr>
      <th>3</th>
      <td>5.6431</td>
      <td>52.0</td>
      <td>5.817352</td>
      <td>1.073059</td>
      <td>558.0</td>
      <td>2.547945</td>
      <td>37.85</td>
      <td>-122.25</td>
    </tr>
    <tr>
      <th>4</th>
      <td>3.8462</td>
      <td>52.0</td>
      <td>6.281853</td>
      <td>1.081081</td>
      <td>565.0</td>
      <td>2.181467</td>
      <td>37.85</td>
      <td>-122.25</td>
    </tr>
  </tbody>
</table>
</div>

We have information about
* Demography of each district(income, population, house occupancy),
* Location of the districts (latitude and longitude) and
* Characteristics of houses in the district (#rooms, #bedrooms, age of house)

Since the information is aggregated at the district levels, the features corresponds to averages or median.

## STEP 7. Examine target

Let's look at the target to be predicted.
```python
california_housing.target.head()
```
```
0    4.526
1    3.585
2    3.521
3    3.413
4    3.422
Name: MedHouseVal, dtype: float64
```
The target contains median of the house value for each district.  You can see that the target is a real number and hence this is a regression problem.

## STEP 8. Examine details of features and labels

Let's look at the details of features and target labels.
```python
california_housing.frame.info()
```
```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 20640 entries, 0 to 20639
Data columns (total 9 columns):
 #   Column       Non-Null Count  Dtype  
---  ------       --------------  -----  
 0   MedInc       20640 non-null  float64
 1   HouseAge     20640 non-null  float64
 2   AveRooms     20640 non-null  float64
 3   AveBedrms    20640 non-null  float64
 4   Population   20640 non-null  float64
 5   AveOccup     20640 non-null  float64
 6   Latitude     20640 non-null  float64
 7   Longitude    20640 non-null  float64
 8   MedHouseVal  20640 non-null  float64
dtypes: float64(9)
memory usage: 1.4 MB
```
We observe that
* The dataset contains 20640 examples with 8 features.
* All features are numerical features encoded as floating point numbers.
* There are no missing values in any features - the `Non-Null` is equal to the number of examples in the training set.

## STEP 9. Feature and target histograms

Let's look at the distribution of these features and target by plotting their histograms.
```python
import seaborn as sns
import matplotlib.pyplot as plt

california_housing.frame.hist(figsize=(12, 10), bins=30, edgecolor="black")
plt.subplots_adjust(hspace=0.7, wspace=0.4)
```
<Figure size 864x720 with 9 Axes><img width="722" height="590" alt="image" src="https://github.com/user-attachments/assets/42b050d2-a7d5-42fa-9788-0305d055c0d5" />

Let's observe these histogram and note down our findings:
* **MedInc** has a long tail distribution - salary of people is more or less normally distributed with a few folks getting a high salary.
* **HouseAge** has more or less a uniform distribution.
* The range for features, **AveRooms**, **AveBedrms**, **AveOccups**, **Population**, is large and it contains a small number of large values (as there are unnoticable bins on the right in the histogram plots of these features). That would mean that there could be certain outlier values present in these features.
* **Latitude** and **Longitude** carry geographical information.  Their combination helps us decide price of the house.
* **MedHouseVal** also has a long tail distribution.  It spikes towards the end.  The reason is that the houses with price more than 5 are given value of 5.

## STEP 10. Feature and target statistics

Let's look at statistics of these features and target.
```python
california_housing.frame.describe()
```
<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>MedInc</th>
      <th>HouseAge</th>
      <th>AveRooms</th>
      <th>AveBedrms</th>
      <th>Population</th>
      <th>AveOccup</th>
      <th>Latitude</th>
      <th>Longitude</th>
      <th>MedHouseVal</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>count</th>
      <td>20640.000000</td>
      <td>20640.000000</td>
      <td>20640.000000</td>
      <td>20640.000000</td>
      <td>20640.000000</td>
      <td>20640.000000</td>
      <td>20640.000000</td>
      <td>20640.000000</td>
      <td>20640.000000</td>
    </tr>
    <tr>
      <th>mean</th>
      <td>3.870671</td>
      <td>28.639486</td>
      <td>5.429000</td>
      <td>1.096675</td>
      <td>1425.476744</td>
      <td>3.070655</td>
      <td>35.631861</td>
      <td>-119.569704</td>
      <td>2.068558</td>
    </tr>
    <tr>
      <th>std</th>
      <td>1.899822</td>
      <td>12.585558</td>
      <td>2.474173</td>
      <td>0.473911</td>
      <td>1132.462122</td>
      <td>10.386050</td>
      <td>2.135952</td>
      <td>2.003532</td>
      <td>1.153956</td>
    </tr>
    <tr>
      <th>min</th>
      <td>0.499900</td>
      <td>1.000000</td>
      <td>0.846154</td>
      <td>0.333333</td>
      <td>3.000000</td>
      <td>0.692308</td>
      <td>32.540000</td>
      <td>-124.350000</td>
      <td>0.149990</td>
    </tr>
    <tr>
      <th>25%</th>
      <td>2.563400</td>
      <td>18.000000</td>
      <td>4.440716</td>
      <td>1.006079</td>
      <td>787.000000</td>
      <td>2.429741</td>
      <td>33.930000</td>
      <td>-121.800000</td>
      <td>1.196000</td>
    </tr>
    <tr>
      <th>50%</th>
      <td>3.534800</td>
      <td>29.000000</td>
      <td>5.229129</td>
      <td>1.048780</td>
      <td>1166.000000</td>
      <td>2.818116</td>
      <td>34.260000</td>
      <td>-118.490000</td>
      <td>1.797000</td>
    </tr>
    <tr>
      <th>75%</th>
      <td>4.743250</td>
      <td>37.000000</td>
      <td>6.052381</td>
      <td>1.099526</td>
      <td>1725.000000</td>
      <td>3.282261</td>
      <td>37.710000</td>
      <td>-118.010000</td>
      <td>2.647250</td>
    </tr>
    <tr>
      <th>max</th>
      <td>15.000100</td>
      <td>52.000000</td>
      <td>141.909091</td>
      <td>34.066667</td>
      <td>35682.000000</td>
      <td>1243.333333</td>
      <td>41.950000</td>
      <td>-114.310000</td>
      <td>5.000010</td>
    </tr>
  </tbody>
</table>
</div>
We can observe that there is a large difference between `75%` and `max` values of `AveRooms`, `AveBedrms`, `Population` and `AveOccup` 
- which confirms our intuition about presence of outliers or extreme values in these features.

## STEP 11. Pairplot
```python
_ = sns.pairplot(data=california_housing.frame, hue="MedHouseVal", palette="viridis")
```
<Figure size 1515.5x1440 with 72 Axes><img width="1504" height="1415" alt="image" src="https://github.com/user-attachments/assets/842ceebc-54e1-4c43-9bcb-37bc16cda78d" />

A few observations based on pairplot:
* `MedIncome` seems to be useful in distinguishing between low and high valued houses.
* A few features have extreme values.
* Latitude and longitude together seem to distinguish between low and high valued houses.

# Summary

* Explored california housing dataset that would be used for demonstrating implementation of linear regression models.
* Examined various statistics of the dataset - #samples, #labels.
* Examined distribution of features through histogram and pairplots.
