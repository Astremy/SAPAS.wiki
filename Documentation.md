# Documentation 
***

## Not Finished

### Redirect

Redirect is a function you can use to automatically redirect the user to another page (Is basically a script JS to redirect)

```python
@site.path("/disconnect")
def disconnect():
	return redirect("/")
```

### Template

Template is an important function of the framework : It is used to include a template file (html)
The function go to take the file in "templates" directory.

It needs the filename, and he can take some arguments to format the file

```python
@site.path("/profile/{var}")
def profile(var):
	return template("profile.html",username=var)
```

```html
...
<h2>Profile of {username}</h2>
...
```
