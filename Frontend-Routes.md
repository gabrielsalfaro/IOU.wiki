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
* `POST /api/expenses/:id/`

## `/api/expenses`

### All expenses

The /expenses page shows a list of all expenses the current user is involved in (created or shared). Each expense includes a breakdown of who owes what, the status (pending, settled), and when it was created.
If the logged-in user is the owner of an expense, they will see Edit and Delete buttons.
The page also includes a navigation bar with login/signup or logout buttons.

* `GET /api/expenses`
* `POST /api/expenses/:id/`

## `/api/expenses/:expenseId`
### Expense detail page
This page displays detailed information about a specific expense, including all comments made by users involved in that expense. Logged in users who are part of the expense can post new comments, and edit or delete their own comments. A navigation bar with login/signup or logout buttons is also displayed.

* `GET /api/expenses/:expenseId`

* `POST /api/expenses/:expenseId/comments`

* `PUT /api/expenses/:expenseId/comments/:commentId`

* `DELETE /api/expenses/:expenseId/comments/:commentId`


