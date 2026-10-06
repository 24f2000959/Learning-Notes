<div align="center">
  <h1>Supervised learning</h1>
</div>

```
Vertical line --> │
Middle branch --> ├──
Last branch --> └──
wide brach --> ──────────────
┌──        ──┐
│            │
└──        ──┘
↑
↓
```
## 1 Linear regression 
### 1.1 simple linear regression
> 1 input and 1 output column.

eg.
```
| CGPA  | Package |
|-------|---------|
| 6.66  | 3.01    |
| 7.4   | 4.5     |
| 9.0   | 8       |
└──────┘└─────────┘
input    output
```
graphical representation : 

<img width="339" height="207" alt="image" src="https://github.com/user-attachments/assets/0b2fe2cd-c0ab-4476-80fd-4dfb72c8b630" />

#### How Simple linear regression learns ?
<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/ab21bf50-e4e9-4c27-adb9-9ec5936d1f50" />

red line is the learning curve of the model. bcz it is the best fit line. 

<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/3e03914d-614b-470d-be1c-5ddbcf6bbbed" />

red line equation : y = mx + b
x = cgpa
y = package

### 1.1.1 How to get m and b value using sklearn ?
```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import Linear_Regression

X_train, X_test, y_train, y_test = train_test_split(X,y,test_size=0.2,random_state=2)

lr = Linear_Regression()
lr.fit(X_train,y_train)

m = lr.coef_
b = lr.intercept_
```
```
we can also predict one by one using equation
y = mx + b . bzc we now know the value of m and b.
```
#### How to check all prediction one by one ?
```python
y_test.iloc[0].values.reshape(1,1)

# this will print the first value of the column X_test
"""eg : y_test
         3.99
         4.58
         2.77
         ...
X_test.iloc[0].values.reshape(1,1) --> 3.99
"""
```
```python
lr.predict(X_test.iloc[0].values.reshape(1,1))
# now compare the actual value and predicted value.
```
#### How to check all prediction?
```python
lr.predict(X_test)
```
#### checking graphical presentation of line formed or learning curve of linear regression model?
```python
plt.scatter(df['cgpa'], df['package'])
plt.plot(X_train, lr.predict(X_train), color='red')
plt.xlabel('CGPA')
plt.ylabel('Package(in lpa)')
```
<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/895a70f6-5e9a-47ef-a47e-124f3ec2bd36" />

### 1.1.2 Mathamatical intution.
```
y = mx + b
package = m*cgpa + b


m : weight
if m↑ -> then cgpa column has highest weighttage among all the vaiables
if m↓ -> then cgpa column has lowest weighttage among all the vaiables

b : offset
if there is no b then equation be y = mx.
if X become 0 then there is no learning so we add some offset so we get some learning.
```

### 1.1.3 How to get m and b value using mathematical intution.

<img width="579" height="267" alt="image" src="https://github.com/user-attachments/assets/9d018af6-4fd6-4850-9245-a6d2684cc088" />

> gradient decent is very useful when we had n-dimensional data if dimensions is less then ols is better.
```
Linear Regression -> oLS  .
SGDRegressor -> Gradient descent .
SGDRegressor and LinearRegression dono hi linear regression ha
but LinearRegression ko implement krne ke 2 alag alag tarike ha OLS and Gradient descent sklearn library me 
```
<img width="1500" height="700" alt="image" src="https://github.com/user-attachments/assets/a49c8e34-a528-43ec-968f-f856cd3724a1" />


<img width="333" height="408" alt="image" src="https://github.com/user-attachments/assets/7efc3ab0-1b77-4e4a-b94a-4232c9a5b55e" />

<img width="941" height="514" alt="image" src="https://github.com/user-attachments/assets/dd959d58-4104-4d6d-aa4b-eb15a9d3964a" />

All 3 error, m and b at same 3d graph

<img width="522" height="298" alt="image" src="https://github.com/user-attachments/assets/505629e6-25b7-4229-853f-fe302b0a2593" />

error = j()
after partial derivation of error function we get direct formula of m and b .

### 1.1.4 lets write simple linear regression from scratch
```python
class MeraLR:

    def __init__(self):
        self.m = None
        self.b = None

    def fit(self, X_train, y_train):
        num = 0
        den = 0
    
        for i in range(X_train.shape[0]):
              num = num + ((X_train[i] - X_train.mean()) * (y_train[i] - y_train.mean()))
              den = den + ((X_train[i] - X_train.mean()) * (X_train[i] - X_train.mean()))

        self.m = num / den
        self.b = y_train.mean() - (self.m * X_train.mean())
        print(self.m)
        print(self.b)

    def predict(self, X_test):
        y = self.m * X_test + self.b
        return y
```
 
### 1.2 Multiple linear regression
> n-no. of input and 1 output column.

eg.
```
| CGPA | Gender | 12 Months | Start | Package |
|------|--------|-----------|-------|---------|
| 6.66 |   M    |   12      |  july | 3.01    |
| 7.4  |   M    |   6       |  jan  | 4.5     |
| 9.0  |   M    |   36      |  sep  | 8       |
└───────────────────────────────────┘└─────────┘
            input                       output
```
