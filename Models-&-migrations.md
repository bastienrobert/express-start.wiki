# Deprecated
## We are currently thinking about a new models & migrations management system

For the moment, Express-start uses sequelize to generate migrations & models.
Database configuration (depends on ENV) is located @ config/sequelize.json.

It's recommend to use sqlite3 in dev & pgsql in production (because for Heroku deployment).

To generate a model and his own migration :
```
sequelize model:create --name User --attributes title:string,content:text,created_at:datetime
```
It will create a model named user.js in app/models, and a migration in db/migrations.

You can generate too a sample migration, with :
```
sequelize migration:create
```

You can see all the doc about sequelize here : http://docs.sequelizejs.com/manual/installation/getting-started.html or with the following command :
```
sequelize
sequelize help:model:create
```