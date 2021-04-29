# User-facing routes

## `/`

This page is the homepage, it displays posts, sorted by most recent.  

For logged-in users, the user can see update/delete buttons for posts belonging to that user.

* `GET /`
* `PUT /posts/:id`
* `DELETE /posts/:id`

## Navigation bar
The navigation bar is present on all pages.  The navigation bar has a sign-in button, and a register button, and the search bar.  For logged-in users, the navigation bar also has a 'Create Post' button.

* `GET /sign-in`
* `GET /register`
* `GET /posts`
* `POST /search/:search-term`

## Search results

* `GET /search/:search-term`
* `DELETE /posts/:id`

## `/sign-in`
This page displays a form for signing into an account.

* `GET /sign-in`
* `POST /sign-in`

## `/register`
This page displays a form for registering a new user.

* `GET /register`
* `POST /register`

## `/posts`
This page displays a form for a new post.

* `GET /posts`
* `POST /posts`

## `/posts/:id`
This page displays a particular post's body, as well as its comments.  New comments for a given post are entered here.

* `GET /posts/:id`
* `POST /posts/:id/comments`
* `DELETE /posts/:id/comments`
* `PUT /posts/:id/comments`

## `/posts/:id/edit`
This page displays a form for editing an existing post.

* `GET /posts/:id/edit`
* `POST /posts/:id/edit`