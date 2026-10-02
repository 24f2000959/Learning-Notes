<h1 align="center">Python-OOP</h1>

<div>
  <img src="image/concepts.png">
</div>

# 1 Class :
## 1.1 class basic code
```python
class Car:
   color="blue"   #data
   type="sports"   #data

   def calculate_avg_speed(km, time):
      #some code
```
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
## 1.2 class basic hirearchy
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
