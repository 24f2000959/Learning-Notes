# how to connect folder to github
First, check whether Git is already initialized:
```python
git status
```

If Git is not initialized, run:
```python
git init
```

#### Now connect your folder to your GitHub repository using its HTTPS URL:
```python
git remote add origin https://github.com/USERNAME/Trekking_Management.git
```

Verify the connection:
```python
git remote -v
```
> You should see your GitHub URL listed for origin.

# how to remove connection
```
git remote -v
```
```python
git remote remove origin
```
```
git remote -v
```


# How to commit file 
```python
git add .
git commit -m "Milestone-1 TMA"
git push
```

how to which files or folder is under staging
```python
git status
```

how to remove from staging 
```python
git rm -r --cached fileorfoldefname
```


