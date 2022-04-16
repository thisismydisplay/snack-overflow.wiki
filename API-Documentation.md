# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Answers
A logged in user may delete or edit one of their own answers, changing or removing it from the list of visible answers and modifying the database, without causing a refresh/redirect.
* `PUT /answers/:id`
* `DELETE /answers/:id`

## Votes
A logged in user can upvote or downvote an answer or question with visible confirmation without causing a refresh/redirect.  A logged in user can remove upvotes or downvotes on an answer or question with visible confirmation without causing a refresh/redirect.  These changes are reflected in the database.  On load, a logged in user's existing votes will display on the page.

* `GET /questions/:id/vote`
* `POST /questions/:id/vote`

* `GET /answers/:id/vote`
* `POST /answers/:id/vote`
