## Read
As a user, I can navigate to a page that displays all of the questions and also search for specific questions
so that I can see all recent activity on the site

## Acceptance Criteria:
* There should be a nav link to the /questions page
* There should be a search-bar to search for questions
* A search should produce a list of semantically similar questions
* The list of questions should be easy to read and tell apart from one another
* Each question should include a link to that question's single resource page (/questions/:id)

## Create
As a logged in user, I can create a new question so that I can seek answers from the community regarding specific food questions 

As a logged in user, i can answer existing questions to share my knowledge with the Snack Overflow community.

As a logged in user, I can make comments on questions and answers to make my valuable, weighty and important opinion known.

## Acceptance Criteria:

* There should be a button in the header to take me to a form for creating a new question
* The form should clearly indicate what information is necessary
* If the form is submitted with invalid data, the form should re-render with error messages
* If the form is submitted correctly, I should be redirected to the questions page

## Update
As a logged in user, I can edit my own questions, answers and comments
so that I can make changes to my questions, answers and comments as desired

## Acceptance Criteria:

* As a logged-in user, there should be a button under questions, answers and comments body that allows me to edit the post.
* Edit button should reveal a form pre-populated with post info and a submit and cancel button
* Form should contain valid data, if not errors should be displayed for user
* Fetch new post data on successful submission
* If submitted without error, form should close/hide and post should be updated with new data

## Delete
As a logged in user, I can delete my own posts
so that I can remove my own content if I decide I'd like to

Acceptance Criteria:

* Each post should have a delete button if I created the post
* Perform a check to ensure the user is deleting their own post
* After clicking delete, prompt user to confirm or cancel
* Upon successful submission of request, remove post from page (without refreshing)