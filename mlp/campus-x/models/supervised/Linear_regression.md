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
<img width="539" height="334" alt="image" src="https://github.com/user-attachments/assets/3e03914d-614b-470d-be1c-5ddbcf6bbbed" />

red line is the learning curve of the model. 

red line equation : y = mx + b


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
