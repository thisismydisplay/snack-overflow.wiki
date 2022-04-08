
# Ask Questions
## C - As a logged in user, I can create a new question so that I can seek answers from the community regarding specific food questions.
Acceptance Criteria:
* There should be an 'Ask Question' Button in the top right, below the nav bar on every page except the ask question form.
* Clicking the 'Ask Question' button will route the user to a form to create a new Question (/question)
* The Question form will have a submit button and a cancel button.
* The cancel button will not create a new question and will route user to /.
* Submitting the question form will cause the server to validate the form content and if validation checks are successful will route the user to /.
* If form is invalid (e.g., empty), the user will be prompted to fix errors.
 
## R - As a user, I can navigate to a page that displays all of the questions and also search for specific questions so that I can see all recent activity on the site.
Acceptance Criteria:
* / displays a list of the ten most recent questions.
* Clicking a question routes the user to /question/:id, a page showing that specific question and corresponding answers.
* Search displays a list of questions that match the search criteria (see search feature).

## U - As a logged in user, I can edit my own questions so that I can make changes as desired.
Acceptance Criteria:
* As a logged in user, questions I have posted will have an edit button beneath them.
* Clicking the edit button routes the user to /question/:id/edit which has a form to edit the question.
* The edit form will have a cancel and submit button.
* The cancel button will not create a new question and will route user to /question/:id.
* Submitting the edit form will cause the server to validate the form content and if validation checks are successful will update the question in the database and route the user to /question/:id.
* If form is invalid (e.g., empty), the user will be prompted to fix errors.

## D - As a logged in user, I can delete my own questions so that I can remove my embarrassing post history and make myself seem smarter than I am.
Acceptance Criteria:
* As a logged in user, questions I have posted will have an delete button beneath them.
* Clicking the delete button will ask the user to confirm.
* Clicking the delete button will delete the question in the database and route the user to /


# Answer Questions
## C - As a logged in user, I can answer existing questions to share my knowledge with the Snack Overflow community.
Acceptance Criteria:
* Questions will have a 'Post your answer' button beneath them.
* Clicking the 'Post your answer' button will route the user to a form to create a new answer (/question/:id/answer)
* The answer form will have a submit button and a cancel button.
* The cancel button will not create a new answer and will route user to /question/:id.
* Submitting the answer form will cause the server to validate the form content and if validation checks are successful will route the user to /question/:id, which will now show that answer in the answers.
* If form is invalid (e.g., empty), the user will be prompted to fix errors.

## R - I can navigate to a question and see answers that have been posted by other users.
Acceptance Criteria:
* Answers will be listed below a question, along with corresponding upvotes and downvotes.

## U - As a logged in user, I can edit my own answers so that I can make changes as desired.
Acceptance Criteria:
* If logged in, an answer I have posted will have an edit button.
* Clicking the edit button routes the user to /answer/:id/edit which has a form to edit the answer.
* The edit form will have a cancel and submit button.
* The cancel button will not create a new answer and will route user to /question/:id.
* Submitting the edit form will cause the server to validate the form content and if validation checks are successful will update the answer in the database and route the user to /question/:id.
* If form is invalid (e.g., empty), the user will be prompted to fix errors.


## D - As a logged in user, I can delete my own answers so that I can remove my embarrassing post history and make myself seem smarter than I am.
Acceptance Criteria:
* If logged in, an answer I have posted will have an delete button.
* Clicking the delete button will ask the user to confirm.
* If user confirms delete, answer will be removed from the question, without refreshing the page.

# Upvote / Downvote Answer
## C - As a logged in user, I can add an upvote or downvote to an answer to express my valuable, weighty and important opinion of the proposed solution.
Acceptance Criteria:
* When the user clicks an arrow, a database check will be performed to determine if the user already has a stored vote for the clicked resource to determine whether a new vote is created or if an existing one is updated/deleted.

* Clicking an up-arrow will increase the counter by one and create a new answer_vote in the database (isUpvote: true), without refreshing the page.
* Clicking a down arrow will decrease the counter by one and create a new answer_vote in the database (isUpvote: false), without refreshing the page.
* When logged in, if a user has upvoted or downvoted an answer, that arrow will become orange without refreshing the page.


## R - I can see the upvotes and downvotes on answers that have been posted so that I can gauge whether an answer is useful.
Acceptance Criteria:
* The total count of combined upvotes and downvotes will be displayed to the left of an answer with arrows above and below.
 
## U/D - As a logged in user, I can adjust an upvote or downvote I have made if I change my mind.
Acceptance Criteria:
* If logged in, I can click the highlighted arrow next to answer to remove my upvote or downvote.
* When the user clicks an arrow, a database check will be performed to determine if the user already has a stored vote for the clicked resource to determine whether a new vote is created or if an existing one is updated/deleted.
* Upon removal of a vote, the arrow's background color will become grey and the counter will increment/decrement without refreshing the page.

 
# Search for Questions
## C/R - I can search for questions that have been already been posted to see if a similar question already has an answer that is useful to me.
Acceptance Criteria:
* There should be a search-bar in the header of every page that can be used to search for questions.
* A search will route to /result and display a list of semantically similar questions.

