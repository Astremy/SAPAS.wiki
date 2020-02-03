To customize a web page, you need to pass arguments in the template.
The template format the page with your arguments.

```python
@site.path("/profile_of_astremy")
def profile_of_astremy():
	return template("profile.html",name="Astremy")

@site.path("/profile_of_anyone")
def profile_of_anyone():
	return template("profile.html",name="Anyone")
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