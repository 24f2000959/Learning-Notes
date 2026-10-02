# basic unicode 
```
Vertical line --> │
Middle branch --> ├──
Last branch --> └──
```

# Flask and controller conncetion
# 1 Folder structure Introduction 
```md
folder_name
   │
   ├──app.py
   ├──app
       │
       ├──controler.py
```
## 1.2 flask application setup 
app.py
```python
from flask import Flask
app = Flask(__name__)


if __name__=="__main__" : 
    app.run(debug=True)
```
explanation  :
- How to create most basic flask application and run it ?
```python
from flask import Flask
app = Flask("__main__")
app.run()
```
    - Flask is a class when we write: `from flask import Flask` -> we are importing the Flask class from the Flask library.
    - When Python sees: `Flask("__main__")` -> it essentially says: Use the Flask class to create a new Flask application object.
    - `app.run()` -> it is run method use to run the application or start the Flask development server for this application.

```python
from flask import Flask
app = Flask("not_main_any_string")
app.run()
```
    - this will also create a we application and deploy server but during import this will create difficulty. or impossible to navaigate 

- `python app.py`
    - when we run `python app.py` in terminal.
    - python puts `__name__ = "__main__"`
    - `__name__` is a special built-in variable provided by Python.
```python
# app.py
a = __name__
print("$$$$" + a)

# terminal command
python app.py

# output
$$$$__main__  
```
- `app = Flask(__name__)`
    - It effectively becomes: `app = Flask("__main__")`
    - we donot need `app = Flask("__name__")` to store flask applicaton object in app variable we needed `app = Flask("__main__")` to create flask application
- `if __name__ == "__main__":`
    - it checks if `"__main__" == "__main__"` if it is true then this will execute app.run() .
- `debug=True`
   - Flask detects the code change and automatically restarts/reloads the development serve
   - Detailed error page
   - It is like dark mode/ light mode setting of our phone. 



 ## 1.3 flask application and controler setup
 controller.py
 ```python
from flask import current_app as app

@app.route("/home")
def home():
   return "this is home page"
```
app.py
 ```python
from flask import Flask

app = Flask(__name__)
app.app_context().push()    # this line tells flask that app is the current working application

from app.controller import *
if __name__=="__main__" :
    app.run(debug=True)
```

- `app.app_context().push()`
      - suppose we had 2 app objects
```python
from flask import Flask, current_app

app1 = Flask("application-1") 
app2 = Flask("application-2")
app1.app_context().push() # now app1 is the curent working app

print(current_app.name)


# output : application-1
```
------without app1.app_context().push()-----
```python
from flask import Flask, current_app

app1 = Flask("application-1") 
app2 = Flask("application-2")

print(current_app.name)


# output : error : without context error 
```
------app1.app_context().push() with `__name__`-----

hello_application.py
```python
from flask import Flask, current_app

app1 = Flask(__name__) 
app1.app_context().push()

print(current_app.name)


# output : hello_application
```
- what else can be attribute of current_app
```python
from flask import Flask, current_app

app1 = Flask(__name__) 
app1.app_context().push()


print(current_app.name)
print(current_app.config)
print(current_app.url_map)
print(current_app.static_folder)
print(current_app.template_folder)



# output :
"""
hello1

<Config {'DEBUG': False, 'TESTING': False, 'PROPAGATE_EXCEPTIONS': None, 'SECRET_KEY': None, 'PERMANENT_SESSION_LIFETIME': datetime.timedelta(days=31), 'USE_X_SENDFILE': False, 'SERVER_NAME': None, 'APPLICATION_ROOT': '/', 'SESSION_COOKIE_NAME': 'session', 'SESSION_COOKIE_DOMAIN': None, 'SESSION_COOKIE_PATH': None, 'SESSION_COOKIE_HTTPONLY': True, 'SESSION_COOKIE_SECURE': False, 'SESSION_COOKIE_SAMESITE': None, 'SESSION_REFRESH_EACH_REQUEST': True, 'MAX_CONTENT_LENGTH': None, 'SEND_FILE_MAX_AGE_DEFAULT': None, 'TRAP_BAD_REQUEST_ERRORS': None, 'TRAP_HTTP_EXCEPTIONS': False, 'EXPLAIN_TEMPLATE_LOADING': False, 'PREFERRED_URL_SCHEME': 'http', 'TEMPLATES_AUTO_RELOAD': None, 'MAX_COOKIE_SIZE': 4093}>

Map([<Rule '/static/<filename>' (HEAD, GET, OPTIONS) -> static>])

C:\Users\hp\Desktop\mad-2-project\static

templates
"""
```
# summary
```
flask
│
├── Flask
│      └── app = Flask(__name__)
│
├── render_template()
│      └── HTML pages
│
├── request
│      └── Get data sent by browser
│
├── redirect()
│      └── Send user to another URL
│
├── url_for()
│      └── Generate URL for a route
│
├── session
│      └── Store user-specific session data
│
├── flash()
│      └── Temporary messages
│
├── current_app
│      └── Access currently active Flask application
```
Flask is a file/folder/package that contains classes, object, functions. 


# 2 Database 
# 2.1 Folder structure Introduction 
```md
folder_name
   │
   ├──app.py
   ├──app
       │
       ├──controller.py
       ├──model.py
       ├──database.py
```
## 2.2
model.py
```python
from flask_sqlalchemy import SQLAlchemy
db = SQLAlcemy()
```
database.py
```python
from .model import db

class User(db.Model):
   __tablename__ = 'User'
   id = db.Column(db.Integer(), primary_key=True)
   name = db.Column(db.String(), unique=True, nullable=False)
   user_rl_table = db.relationship("User_Role", cascade="all, delete", backref="user")    #relationship use to link parent to child

class User_Role(db.Model):
   __tablename__ = 'User_Role'
   id = db.Column(db.Integer(), primary_key=True)
   role = db.Column(db.String(), nullable=False)
   user_id = db.Column(db.Integer(), db.ForeignKey('User.id'), nullable = False)      #ForeignKey use to link child to parent


# User -> Parent table
# User_Role -> Child table

```

app.py
 ```python
from flask import Flask
from app.model import db

app = None   

def setup_app()
   app = Flask(__name__)
   app.config["SQLALCHEMY-DATABASE-URI"] = "sqlite:///<name_of_databasefile>.sqlite3"
   db.init_app(app) # linking between db and flask
   app.app_context().push()
   print("application is created")  

setup_app() 

from app.controller import *
if __name__=="__main__" :
    app.run(debug=True)
```
- `app = None`:
      - why we do this ? in `if __name__=="__main__" :` we are calling `app.run()` . so we need to first intensiate app variable globally to access it globally. 

terminal commands :
```
from app import *
# output : application is created
#and this command will create instance folder
"""
folder_name
   │
   ├── instance
   ├──app.py
   ├──app
"""

db.create_all()
# this command will create database file in instance folder  
"""
folder_name
   │
   ├── instance
            ├──<name_of_databasefile>.sqlite3
   ├──app.py
   ├──app
"""
```
