All of form data (get, post..) are in the user.request.form dictionnary.
To access to a value, just index it.

```python
@site.path("/connect")
def connect(user):
	if "username" in user.request.form:
		return f"Hello {user.request.form['username']}"* 
```

