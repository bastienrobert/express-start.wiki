It's a simple MVC architecture, I love Ruby on Rails architecture so I do the same here :

- Statics assets : /app/assets
- Models/Views/Controllers : /app
- Middlewares : /app
- Configurations files and routes : /config
- Migrations and database schema : /db 

In /lib directory : some middlewares or routes for global running.

In /public directory : error pages, and all the public data & dynamic assets (like users images, blog images...)

In /specs : tests specifications.