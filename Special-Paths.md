The framework has some specials paths :

"error" : call this path if we have a 404 error.

"bad request" : call this path if the original path has the decorator @method, and it is not validated.

"bad cookie" : call this path if the original path has the decorator @need_cookies, and it is not validated.

```python
@site.path("error")
def error():
	return "Error"

@site.path("bad request")
def bad_request():
	return "Bad Request !"

@site.path("bad cookie")
def bad_cookie():
	return "Bad Cookie !"
```