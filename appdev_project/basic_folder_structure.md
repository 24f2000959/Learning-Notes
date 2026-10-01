# basic unicode 
```
Vertical line --> │
Middle branch --> ├──
Last branch --> └──
```

# 1 Folder structure Introduction 
## 1.2 flask application setup 
```md
folder_name
   │
   ├──app.py
   ├──app
       │
       ├──controler.py
```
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
app.app_context().push()

from controller import *
if __name__=="__main__" :
    app.run(debug=True)
```
