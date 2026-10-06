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

<img width="439" height="307" alt="image" src="https://github.com/user-attachments/assets/0b2fe2cd-c0ab-4476-80fd-4dfb72c8b630" />

#### How Simple linear regression learns ?
<img width="549" height="332" alt="image" src="https://github.com/user-attachments/assets/ab21bf50-e4e9-4c27-adb9-9ec5936d1f50" />

red line is the learning curve of the model. bcz it is the best fit line. 

<img width="539" height="334" alt="image" src="https://github.com/user-attachments/assets/3e03914d-614b-470d-be1c-5ddbcf6bbbed" />

red line equation : y = mx + b

#### How to get m and b value using sklearn ?
```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import Linear_Regression

X_train, X_test, y_train, y_test = train_test_split(X,y,test_size=0.2,random_state=2)

lr = Linear_Regression()
lr.fit(X_train,y_train)

m = lr.coef_
b = lr.intercept_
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
