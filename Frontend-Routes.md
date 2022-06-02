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

# ```/users/:id/bookshelves```

This page displays a users' bookshelves

Route to page:

* ```GET /users/:id/bookshelves```

Route from page:

* ```GET users/:id/bookshelves/:id```

# ```users/:id/reviews```

This page displays all of a user's reviews

Route to page:

* ```GET /users/:id/reviews```
* ```GET /mangas/:id/reviews```

Routes from page:

* ```GET /users/:id/reviews/:id```
* ```DELETE /users/:id/reviews/:id```
* ```PUT /users/:id/reviews/:id```

# ```/reviews/new```

This page displays a form for creating a new review

Route to page:

* ```GET /reviews/new```

Routes from page:

* ```POST /reviews```


