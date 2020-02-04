Show just a text response is not amazing, you need to use html and css files on your site.

Create a folder "templates", and place your html file in there.

After that, you can use "template" function to return the file.

```html
<!DOCTYPE html>
<html>
	<head>
		<title>MyPage</title>
	</head>
	<body>
		<h2>Hello world !</h2>
		<p>Welcome on my website</p>
	</body>
</html>
```

```python
from SAPAS import *
site = Server("0.0.0.0",80)

@site.path("/")
def index():
	return template("index.html")

site.start()
```

