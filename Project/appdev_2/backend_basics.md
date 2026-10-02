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
#### app.py
```python
from flask import Flask
from application.config import LocalDevelopmentConfig
from application.database import db
from application.models import User
from application.security import jwt

app = None

def create_app():
    app = Flask(__name__)
    app.config.from_object(LocalDevelopmentConfig)
    db.init_app(app)
    jwt.init_app(app)
    app.app_context().push()
    return app

app = create_app()

# from application.routes import *

if __name__ == "__main__":
    db.create_all()
    db.session.add(User(username="batman", password="Bruce Wayne"))
    db.session.add(User(username="panther", password="Andr Wakanda"))
    db.session.add(User(username="little_sapphire", password="Jester Lavore"))
    db.session.commit()

app.run()
```
