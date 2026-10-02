<h1 align="center">Python-OOP</h1>

<div>
  <img src="image/concepts.png">
</div>

# 1 Class :
## 1.1 class basic code
- all class variable should be present in a function `def __init__(self):`
- `def __init__(self):` it is constructor .
    - constructor is a function that executes automatically when-ever class object is created .
```python
#hello1.py
class Car:
   def __init__(self):
         self.color="blue"   #data
         self.type="sports"   #data

         self.tell_car_features()

   def tell_car_features(self):
         print(f"""
                the color of the car is {self.color} and type of the car is {self.type}.  
             """)
```
```
-----------------terminal command :-------------
python   #to open python shell in terminal
from hello import *
car1 = Car()


-----------------output :-------------
the color of the car is blue and type of the car is sports. 
```
## 1.2 Magic/special/dunder methods in python
<div>
  <img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/494af2fd-e1d5-4db6-ab21-f0ea3bd6d714" />
</div>

- `__init__` -> it is also a special method .
- special method are buitin we cannot make it ourself .
- special mehtod is thoes method which are called automatical on specific condition. Like when a object is created constructor is called automatically.

## 1.3 some points that should be remembered during making of class
- class name should be in pascal case. And data, method name should be in snake case.
```
pascal case - DogCatAnimal
camel case - Dogcatanimal
snake casse - dog_cat_animal
```
- function vs methods -> methods are functions which is written inside the class.
```
function vs method calling :
len(L)   # normal function calling
L.append(1) # method calling
```
## 1.4 How class data is stored in memory. 
<div>
  <img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/93d778f4-5a1c-41ea-85ea-9c7e9791429e" />
</div>

# 2 Object :
> object is instance of class.
## 2.1 object basic code 
```python
obj1 = Car()
```
- why we are able to create object of list like L = [  ] ?
    - because of Object literal which is only available for builtin classes.
 

 # Practical implemetation 
