# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/`

### Home page

This page displays different content based on the user's authentication status. If the user is not logged in, they see the landing page along with a navigation bar that includes Log In and Sign Up buttons. If the user is logged in, they are shown the dashboard, which includes a navigation bar with a Log Out button. The dashboard provides an overview of the user’s balances, showing which friends they owe money to, which friends owe them, and the respective amounts. 

* `GET /`
* `POST /expenses/:id/`

## `/expenses`

### All expenses

This page displays a list of all expenses for the current user, as well as a navigation bar with login/signup or logout buttons.

* `GET /expenses`
* `POST /expenses`

## `/expenses/:id`
### Expense detail page
This page displays detailed information about a specific expense, including all comments made by users involved in that expense. Logged in users who are part of the expense can post new comments, and edit or delete their own comments. A navigation bar with login/signup or logout buttons is also displayed.

* `GET /expenses/:id`

* `POST /expenses/:id/comments`

* `PUT /expenses/:id/comments/:commentId`

* `DELETE /expenses/:id/comments/:commentId`


