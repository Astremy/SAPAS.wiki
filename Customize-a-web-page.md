To customize a web page, you need to pass arguments in the template.
The template format the page with your arguments.

```python
@site.path("/profile_of_astremy")
def index():
	return template("profile.html",name="Astremy")
```

```html
<!DOCTYPE html>
<html>
	<head>
		<title>{name}'s profile</title>
	</head>
	<body>
		<h2>Hello on {name}'s profile !</h2>
	</body>
</html>
```