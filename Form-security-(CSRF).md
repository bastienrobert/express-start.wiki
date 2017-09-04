We improve security introducing CSRF tokens in our forms.
A form submit is now invalid if there is no CSRF token, or if it's wrong.

To setup a form, you have to add this line in your form :
```
<input type="hidden" name="_csrf" value="<%= csrf %>">
```

And this line in your controller :
```
csrf: req.csrfToken()
```
in your locals variables.


Controller-side example :
```
index(req, res) {
  res.render('application/home', {
    csrf: req.csrfToken()
  }
}
```