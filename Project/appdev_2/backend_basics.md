# basic unicode 
```
Vertical line --> │
Middle branch --> ├──
Last branch --> └──
```

# Folder structure
```
tma_application
    │
    ├──application
            │
            ├──model.py
            ├──database.py
            ├──config.py
            ├──routes.py
            └──security.py
    └──app.py
```
#### app.py
```python

```
#### config.py
```python
class Config:
    DEBUG = False
    SQLALCHEMY_TRACK_MODIFICATIONS = False


class LocalDevelopmentConfig(Config):
    DEBUG = True
    SQLALCHEMY_DATABASE_URI = "sqlite:///./ecardDb.sqlite3"
    JWT_SECRET_KEY = "this-is-a-secret-key"
```
#### database.py
```python
from flask_sqlalchmey import SQLAlchmey
```
