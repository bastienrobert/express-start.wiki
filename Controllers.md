# Deprecated
## Models are deprecated so methods between controllers & models are deprecated too

First, import controller let in routes :
```let controllers = require(global.controllers)```

Then, create a route :
```app.get('/test', controllers.test.index())```

This route will return to your controller named test_controller.js in app/controller.
It will call the method index you defined, like it :

```
index(req, res) {
  models.Test.findAll().then(function(DB_REQ_VALUE) {
    res.render('test/index', {
      tests: DB_REQ_VALUE
    })
  })
}
```

And then, it will render your view in app/views/test/index.ejs, and the var ```tests``` will contain the DB request.