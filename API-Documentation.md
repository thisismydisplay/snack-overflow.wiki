# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Answers
A logged in user may delete one of their own answers, removing it from the list of visible answers without causing a refresh/redirect.

* `DELETE /api/answers/:id`

## Votes
A logged in user can upvote or downvote an answer with visible confirmation without causing a refresh/redirect.

* `POST /api/answer/:id/upvote`
* `POST /api/answer/:id/downvote`
* `DELETE /api/answer/:id/upvote`
* `DELETE /api/answer/:id/downvote`