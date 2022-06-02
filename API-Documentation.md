# API-Routes 
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Reviews

* A logged in user may delete their own review without causing a redirect or refresh

  * DELETE /posts/:id/reviews/:id

* A logged in user may edit their own review without causing a redirect or refresh

  * PUT /posts/:id/reviews/:id