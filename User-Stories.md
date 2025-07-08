## Expenses

### Viewing Expenses
- As a logged in user, I want to be able to view all expenses I’m involved in (both created by me and shared with me).
- When I'm on the /api/expenses page:
- I can view a list of all my pending and settled expenses, including who is involved and how much each person owes.
- So that I can stay on top of what I owe and what others owe me.

### Creating Expenses
- As a logged in user, I want to be able to create a new expense and split the amount with other users.
- When I'm on the /api//expenses page:
- I can enter a description, amount, select users to split with, and define each person’s share.
- So that I can fairly track shared expenses with friends or groups.

### Updating Expenses
- As a logged in user who created an expense, I want to be able to edit it if no one has paid yet.
- When I'm on the /api/expenses/:expenseId page:
- I can update the description, participants, and how the expense is split — but only if no one has made a payment yet.
- So that I can fix mistakes or adjust the expense before it gets settled.

### Deleting Expenses
- As a logged in user who created an expense, I want to be able to delete it — but only if it hasn’t been paid or settled.
- When I'm on the /api/expenses page or /api/expenses/:expenseId page:
- I can click a "Delete" button next to the expense, and if it’s not yet settled, remove it entirely.
- So that I can get rid of outdated or incorrect expenses.

## Comments

### Viewing Comments

* As a logged in user who is part of an expense, I want to be able to view all comments associated with that expense.
  * When I'm on the ```/expenses/:id``` page:
    * I can see a list of all comments made on the expense by any involved users.
      * So that I can stay informed about context, questions, or updates related to the expense.

### Creating Comments

* As a logged in user who is part of an expense, I want to be able to add a new comment to that expense.
  * When I'm on the ```/expenses/:id``` page:
    * I can enter text into a comment field and submit it.
      * So that I can communicate with other users about the details of the expense.

### Editing Comments
* As a logged in user, I want to be able to edit my own comments on an expense.
  * When I'm on the ```/expenses/:id``` page and viewing a comment I wrote:
    * I can click an "Edit" button next to my comment, make changes, and save them.
      * So that I can correct mistakes or clarify what I said.

### Deleting Comments
* As a logged in user, I want to be able to delete my own comments from an expense.
  * When I'm on the ```/expenses/:id``` page and viewing a comment I wrote:
    * I can click a "Delete" button to permanently remove my comment.
      * So that I can clean up old or unnecessary messages.

## Payments

## Friends