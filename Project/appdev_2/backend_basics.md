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
- `class Config:` -> it is just a container . we cannot able to create object because this class doesnot have any constructor.
- `DEBUG = True`
        - detailed error messages
        - automatic reloading when code changes
        - easier debugging
    - we put `DEBUG = False` when we host our application.

- `class LocalDevelopmentConfig(Config):` class inheritance
```
Config
    |
    ├── DEBUG = False
    └── SQLALCHEMY_TRACK_MODIFICATIONS

LocalDevelopmentConfig
        |
        ├── DEBUG = True
        ├── SQLALCHEMY_TRACK_MODIFICATIONS
        ├── SQLALCHEMY_DATABASE_URI
        └── JWT_SECRET_KEY
```

#### database.py
```python
from flask_sqlalchmey import SQLAlchmey
db = SQLAlchmey()
```
#### model.py
```python
from .database import db
db = SQLAlchmey()
```
