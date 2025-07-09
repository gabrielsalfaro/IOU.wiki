## Expenses

### Viewing Expenses
- As a logged in user, I want to be able to view all expenses I’m involved in (both created by me and shared with me).
- When I'm on the `/api/expenses` page:
- I can view a list of all my pending and settled expenses, including who is involved and how much each person owes.
- So that I can stay on top of what I owe and what others owe me.

### Creating Expenses
- As a logged in user, I want to be able to create a new expense and split the amount with other users.
- When I'm on the `/api/expenses` page:
- I can enter a description, amount, select users to split with, and define each person’s share.
- So that I can fairly track shared expenses with friends or groups.

### Updating Expenses
- As a logged in user who created an expense, I want to be able to edit it if no one has paid yet.
- When I'm on the `/api/expenses/:expenseId` page:
- I can update the description, participants, and how the expense is split — but only if no one has made a payment yet.
- So that I can fix mistakes or adjust the expense before it gets settled.

### Deleting Expenses
- As a logged in user who created an expense, I want to be able to delete it — but only if it hasn’t been paid or settled.
- When I'm on the `/api/expenses` page or `/api/expenses/:expenseId` page:
- I can click a "Delete" button next to the expense, and if it’s not yet settled, remove it entirely.
- So that I can get rid of outdated or incorrect expenses.


## Comments

### Viewing Comments

* As a logged in user who is part of an expense, I want to be able to view all comments associated with that expense.
  * When I'm on the `/expenses/:id` page:
    * I can see a list of all comments made on the expense by any involved users.
      * So that I can stay informed about context, questions, or updates related to the expense.

### Creating Comments

* As a logged in user who is part of an expense, I want to be able to add a new comment to that expense.
  * When I'm on the `/expenses/:id` page:
    * I can enter text into a comment field and submit it.
      * So that I can communicate with other users about the details of the expense.

### Editing Comments
* As a logged in user, I want to be able to edit my own comments on an expense.
  * When I'm on the `/expenses/:id` page and viewing a comment I wrote:
    * I can click an "Edit" button next to my comment, make changes, and save them.
      * So that I can correct mistakes or clarify what I said.

### Deleting Comments
* As a logged in user, I want to be able to delete my own comments from an expense.
  * When I'm on the `/expenses/:id` page and viewing a comment I wrote:
    * I can click a "Delete" button to permanently remove my comment.
      * So that I can clean up old or unnecessary messages.


## PAYMENTS 

### Viewing Payment History
* As a logged-in user, I want to view a detailed history of all payments I’ve made or received across all expenses.
  * When I'm on the `/payments/history` page:
    * I can see a chronological list of payments, including the amount, date, associated expense, and the users involved.
      * So that I can track my financial activity and stay informed about what has been paid.

### Viewing Payments (Per Expense)
* As a logged-in user who is part of an expense, I want to be able to view the status of all payments related to that expense.
  * When I'm on the `/expenses/:id` page:
    * I can see a list showing who has paid, who still owes, and the amount for each person.
      * So that I can clearly understand what has been settled and what is still pending.

### Making a Payment (via Modal)
* As a logged-in user who owes part of an expense, I want to be able to pay my share directly from the expense page via a secure modal.
  * When I click the “Pay Now” button on the `/expenses/:id` page:
    * A payment modal opens showing:
    * My owed amount
    * The total expense
    * A credit card form to enter my card details (standard format)
    * After I click "Pay",
    * I see a confirmation popup: “Payment info saved”
      * So that I can settle what I owe quickly and securely.

### Marking as Paid (Manual Option)
* As a logged-in user who owes part of an expense, I want to manually mark my portion as paid if I paid offline (e.g., cash or another app).
  * When I'm on the `/expenses/:id` page:
    * I can click a “Mark as Paid” button next to my name if I haven’t paid yet.
      * So that I can reflect that my share has been settled.

### Updating Payment Status
* As a logged-in user who created the expense, I want to be able to update a user’s payment status (paid/unpaid) manually. 
  * When I'm on the `/expenses/:id` page:
    * I can mark someone’s portion as paid or unpaid
    * Only for users involved in that expense
      * So that I can manage payment records accurately.

### Deleting a Payment Record
* As a logged-in user who created the expense, I want to be able to delete an incorrect or duplicate payment record. 
  * When I'm on the `/expenses/:id` page:
    * I can delete a payment entry, but only if it hasn't been finalized (e.g., processed or confirmed)
      * So that I can correct errors in the payment history.


## Friends

### View Friends
* As a logged-in user, I want to be able to view all my current friends.
  * When I’m on the `/friends` page:
    * I can see a list of all users I’ve added as friends and who have accepted the request.
    * Each friend in the list should display relevant user info (e.g., username, profile image).
      * So that I can easily keep track of the people I’m connected with on the platform.

### Add a Friend
* As a logged-in user, I want to be able to send a friend request to another user.
  * When I’m on a user’s profile page (e.g., `/users/:id`):
    * I can click an “Add Friend” button to send a request.
    * The backend should create a new row in the friends table with a pending status.
    * The UI should reflect the pending state (e.g., "Friend Request Sent").
      * So that I can connect with others on the platform and interact with them.

### Accept a Friend Request
* As a logged-in user, I want to be able to accept a friend request sent to me.
  * When I’m on the `/friends` page:
    * I can view incoming friend requests.
    * I can accept a request by clicking “Accept.”
    * This updates the friends table row status to accepted.
      * So that I can approve new friendships and build my friend list.

### Remove a Friend
* As a logged-in user, I want to be able to remove a friend.
  * When I’m on the `/friends` page viewing my friends list:
    * I can click a “Remove Friend” button next to a user.
    * This deletes the associated row in the friends table.
    * The UI updates to remove the friend from my list.
      * So that I can control who I stay connected with.