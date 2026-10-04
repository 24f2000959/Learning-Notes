<div align="center">
    <h1>Appdev- 2 IITM bootcamp</h1>
</div>

## 1 Api 
### 1.1 sending data to client(browser/thunder/chrome) when then hit the url on application server.
```python
from flask import Flask, request
app = Flask(__name__)

@app.route('/login', methods=['GET'])
def login():
    data = {
        "msg" : "this is the success code"
    }
    return data, 200

if __name__ == "__main__":
    app.run(debug=True)
```
<img width="962" height="311" alt="image" src="https://github.com/user-attachments/assets/2d902f26-1c16-44cc-9294-04d603b9d369" />
 
> another way to send data to client .
```python
from flask import Flask, request
app = Flask(__name__)

@app.route('/addition/<int:a>/<int:b>', methods=['GET'])
def addition(a, b):
    data = {
        "msg" : f"addition of two number is {a + b}"
    }
    return data, 200

if __name__ == "__main__":
    app.run(debug=True)
```
<img width="958" height="304" alt="image" src="https://github.com/user-attachments/assets/19843546-fa54-4f54-92a3-e5aea02587ff" />

### 1.2 sending data through client(browser/thunder/chrome) .
```python
from flask import Flask, request
app = Flask(__name__)

@app.route('/addition', methods=['GET'])
def addition():
    r_data = request.get_json()
    print(type(r_data))
    data = {
        "message" : f"{r_data['a'] + r_data['b']}" 
    }
    return "success", 200

if __name__ == "__main__":
    app.run(debug=True)
```
<img width="965" height="309" alt="image" src="https://github.com/user-attachments/assets/1e7148c1-1371-4f4f-86cc-d53f6349aebd" />

terminal:
```
(.env) PS C:\Users\hp\Desktop\mad-2-project> python app.py
 * Serving Flask app 'app'
 * Debug mode: on
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on http://127.0.0.1:5000
Press CTRL+C to quit
 * Restarting with stat
 * Debugger is active!
 * Debugger PIN: 745-506-945
<class 'dict'>
127.0.0.1 - - [04/Oct/2026 16:12:08] "GET /addition HTTP/1.1" 200 -
```

- `request.get_json()` method takes the incoming JSON data from an HTTP request and parses it into a standard Python dictionary or a list (depending on the JSON root structure).
- data variable is a dictionary.
    ```python
     data = {
            "message" : f"{r_data['a'] + r_data['b']}" 
        }
    ```

