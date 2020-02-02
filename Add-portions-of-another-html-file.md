If you have a lot of repetitive code in all (or many) of your pages, you can create an html file just for that, and include in the other files.
Use "&&&filename&&&"

index.html :
```html
<!DOCTYPE html>
<html>
	<head>
		<title>Index</title>
	</head>
	<body>
		&&&menu.html&&&
		<h2>Hello on my Site !</h2>
	</body>
</html>
```

menu.html :
```html
<div class="menu">
	<a href="/login">Login</a>
	<a href="/">Index</a>
	<a href="/forum">Forum</a>
</div>
```