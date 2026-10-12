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
- `JWT_SECRET_KEY = "this-is-a-secret-key"` -> this helps to store user credentials in session . so we can use it further .
#### database.py
```python
from flask_sqlalchmey import SQLAlchmey
db = SQLAlchmey()
```
#### model.py
```python
from .database import db

class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(100), unique=True)
    password = db.Column(db.String(200))
```
#### security.py
```python
from flask_jwt_extended import JWTManager
from application.models import User

jwt = JWTManager()

@jwt.user_identity_loader
def load_user(user):
    return user.username

@jwt.user_lookup_loader
def user_lookup_callback(jwt_header, jwt_data):
    identity = jwt_data["sub"]
    return User.query.filter_by(username=identity).one_or_none()
```
- `from flask_jwt_extended import JWTManager` -> `JWTManager`
    - It gives us tools for things like:
        - creating JWTs
        - verifying JWTs
        - reading JWT data
        - connecting JWTs to users
- `@jwt.user_identity_loader` ->  as telling Flask-JWT-Extended: "Hey, I'm defining a function that tells you how to convert my User object into an identity that can be stored in the JWT."
    ```python
    @jwt.user_identity_loader
    def load_user(user):
        return user.username
    ```

#### routes.py
```python
from flask import current_app as app, jsonify, request, abort
from .models import User
from flask_jwt_extended import create_access_token, current_user, jwt_required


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
    db.session.add(User(username="batman", email="batman@admin.com", password="123456", role="admin"))
    db.session.add(User(username="panther", email="panthern@user.com" password="123456", role="user"))
    db.session.commit()

app.run()
```

# What is JWT?
- JWT = JSON Web Token.
- A JWT is basically a digital token that a server gives to a user after successful login.
    ```
    Login
      ↓
    Server gives you JWT
      ↓
    You send JWT with future requests
      ↓
    Server verifies JWT
      ↓
    Server knows which identity the token represents
    ```
- A JWT usually looks like a long string: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJyYWh1bCJ9.abc123xyz
