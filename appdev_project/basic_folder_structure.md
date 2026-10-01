# basic unicode 
```
Vertical line --> │
Middle branch --> ├──
Last branch --> └──
```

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

from controller import *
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
