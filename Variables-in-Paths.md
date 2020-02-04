You can get arguments in the path. Exemple, you can get the username of the user in " /profile/'username' ".

Use the var format in the path, and get in the function

```python
@site.path("/profile/{var}")
def index(var):
	return f"Profile of {var}"
```