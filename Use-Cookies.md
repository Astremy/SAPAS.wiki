#### ⚠️ Cookies are not a secure storage! Don't store values there if you don't want users to change them !

You can stock infos in the user's cookies.
To add/modify a cookie, use user.set_cookie(nameofcookie,value).

The user's cookies is in the dict "user.cookies"

To delete a cookie, user user.delete_cookie(name)

```python
@site.path("/add_cookie")
def add_cookie(user):
	user.set_cookie("username","Astremy")
	return redirect(user,"/cookie")

@site.path("/cookie")
def cookie(user):
	if "username" in user.cookies:
		return f"Hello {user.cookies['username']} !"
	return "Bip Bip !"

@site.path("/delete_cookie")
def delete_cookie(user):
	user.delete_cookie("username")
	return redirect(user,"/cookie")
```

To not check if the user has the cookie, you can use the decorateur need_cookies()

```python
@site.path("/cookie")
@need_cookies("username")
def cookie(user):
	return f"Hello {user.cookies['username']} !"
```