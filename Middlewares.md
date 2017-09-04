Like Ruby on Rails helpers : add methods in middleware dir.

Some middlewares are already here :
- Flash.js : to generate a flash message notification, for errors or confirmation messages
- Format.js : to get HTTP header request, and generate a TXT or JSON file if request is asking for it

If you want to add a new Middleware, create your .js file and import it on app/middlewares/index.js like this :
```
app.use(require('./FILE_NAME'))
```