# Navbar
A navbar is displayed across all pages of the app, and contains links to:
* `GET /login`
* `GET /register`
* `GET /logout`


# User-facing routes

## /login
**Log in page**

This page displays a log in form

Route to page:
* `GET /login`

Route from page:
* `POST /login`

## /register
This page displays a signup form.

Route to page:
* `GET /register`

Route from page:
* `POST /register`

## /logout

Route from page (redirects to '/'):
* `POST /logout`

## /
This page displays a list of existing questions as well as a navigation bar with login/register/demo-user and/or logout buttons. This page displays a `Ask question` button on the top right below the navbar.

Route to page:
* `GET /`

## /questions
Same as /. This page displays a list of existing questions as well as a navigation bar with login/register/demo-user and/or logout buttons. This page displays a `Ask question` button on the top right below the navbar.

Route to page:
* `GET /questions`

## /questions/add
Route to page (form to submit question):
* `GET /questions/add`

Route from page (submit question, redirect to /question/:id):
* `POST /questions/add`

## /question/:id

This page displays an existing question and it's corresponding answers

Route to page:
* `GET /questions/:id`

Routes from page:
* `POST /questions/:id/delete`
* `POST /questions/:id/edit`
* `POST /questions/:id/vote` (API)

## /questions/:id/answer/add

Route to page (form to submit answer):
* `GET /questions/:id/answer/add`

Route from page (submit answer, redirect to /question/:id):
* `POST /questions/:id/answer/add`


## /answers/:id

Routes from page:

* `PUT /answers/:id` (API)
* `DELETE /answers/:id` (API)
* `POST /answers/:id/vote` (API)



