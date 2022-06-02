# User-facing routes 

# Navbar

A navbar is displayed across all pages of the app, and contains the links to:

* ```GET /users/signup```
* ```GET /users/login```
* ```GET /users/logout```
* ```GET /users/my-manga```

# ```/users/login```

This page displays a log in form

Route to page:

* ```GET /users/login```

Routes from page: 

* ```POST /users/login```

# ```/users/signup```

This page displays a sign up form

Route to page:

* ```GET /users/signup```

Routes from page:

* ```POST /users/signup```

# ```/users```

This page displays a table of all users

Route to page:

* ```GET /users```

Routes from page:

* ```GET /users/:id```

# ```/reviews```

This page displays all posts

Route to page:

* ```GET /users/:id/reviews```
* ```GET /mangas/:id/reviews```

Routes from page:

* ```GET /users/:id/reviews/:id```
* ```DELETE /users/:id/reviews/:id```
* ```PUT /users/:id/reviews/:id```

# ```/reviews/new```

This page displays a form for creating a new post

Route to page:

* ```GET /reviews/new```

Routes from page:

* ```POST /reviews```
