# Navbar
A navbar is displayed across all pages of the app, and contains links to:
* `GET /login`
* `GET /signup`
* `GET /logout`
* `GET /result`

# User-facing routes

## /login
**Log in page**

This page displays a log in form

Route to page:
* `GET /login`

Route from page:
* `POST /login`

## /signup
This page displays a signup form.

Route to page:
* `GET /signup`

Route from page:
* `POST /signup`

## /logout

Route from page (redirects to '/'):
* `POST /logout`

## /
This page displays the ten most recent questions and their votes, as well as a navigation bar with login/signup and/or logout buttons. This page displays a `Ask question` button on the top right below the navbar.

Route to page:
* `GET /`

## /question
Route to page (form to submit question):
* `GET /question`

Route from page (submit question, redirect to /question/:id):
* `POST /question`

## /question/:id

Route to page:
* `GET /question/:id`

Routes from page:
* `POST /question/:id/upvote`
* `POST /question/:id/downvote`
* `POST /question/:id/delete`
* `POST /question/:id/edit`

## /question/:id/answer
Route to page (form to submit answer):
* `GET /question/:id/answer`

Route from page (submit answer, redirect to /question/:id):
* `POST /question/:id/answer`


## /answer/:id

Route to page:
* `GET /answer/:id`

Routes from page:
* `POST /answer/:id/upvote`
* `POST /answer/:id/downvote`
* `DELETE /api/answers/:id`
* `POST /answer/:id/edit`

## /result
Route to page:
* `GET /result/search?={encoded_search_term}`


