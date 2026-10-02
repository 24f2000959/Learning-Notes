# Basic unicode characters : 
```text
Vertical line --> │ 
Middle branch --> ├──
Last branch --> └──
```

# How to make an virtual enviornment folder
```
python -m venv .env
```
- `venv` is a package/library/folder of python. This package is use to create virutal enviornment folder.
- `-m` use to run a python package.
- `.env` is name of folder in which we want to create virtual enviornment.

# How to activate virtual enviornment folder
```
.env/Scripts/Activate
```
or more accurate
```
.env/Scripts/Activate.ps1
```
### .env folder structure
```
.env
   ├──Include
   ├──Lib
   ├──Scripts
         ├──activate
         ├──activate.bat
         └──Activate.ps1
         .
         .
         . 
   └── pyvenv.cfg
```
# How to deactivate virtual enviornment folder
```
deactivate
```

# Other commands which will we helpfull in vertual enviornment
```
1. pip install -r requirements.txt
2. pip freeze
      |
      └── list all the utilities which were installed in my .env folder in requirements.txt file formate
```
