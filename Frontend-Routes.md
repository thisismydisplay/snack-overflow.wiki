# User-facing routes
## /login
**Log in page**

This page displays a log in form

* `GET /login`
* `POST /login`

## /signup
This page displays a signup form.

### Sign up page
* `GET /signup`
* `POST /signup`

## /
This page displays the ten most recent questions and their votes, as well as a navigation bar with login/signup and/or logout buttons. This page displays a `Ask question` button on the top right below the navbar.

* GET /

## /answer/:id
This page displays a specific answer

* `GET /answer/:id`
* `POST /answer/new`

## /question/:id
This page displays a specific question 

* `GET /question/:id`
* `POST /question/:id/new`
* `POST /question/new`
* `POST /question/:id/upvote`
* `POST /question/:id/downvote`

## /result/search?={encoded_search_term}
This page displays all questions with the search term

