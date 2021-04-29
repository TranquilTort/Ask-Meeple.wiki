This web app uses the following API routes to dynamically update the page.

# Comments

* Comments can be updated and/or deleted by the comment's owner, if that owner is logged in.  This can be done without causing a refresh/redirect.

  * `POST /api/comments`
  * `PUT /api/comments/:id`
  * `DELETE /api/comments/:id`

# Posts

* Posts can be deleted by the post's owner, if that owner is logged in.  This can be done without causing a refresh/redirect.

  * `DELETE /api/posts/:id`

