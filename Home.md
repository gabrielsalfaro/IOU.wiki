# Budgetwise



## Planning Docs:

[Features List](#features-list)<br>
[DB Schema](#db-schema)<br>
[Backend API Routes](#backend-api-routes)<br>
[User Stories](#user-stories)<br>
[Frontend Routes](#frontend-routes)<br>
[Wireframes](#wireframes)<br>
[Redux State Shape](#redux-state-shape)<br>
[Kanban / Scrum Board](#kanban--scrum-board)<br>

# Features List
## Expenses
Users should be able to view all of their pending and settled expenses.<br>
Users should be able to create a new expense and split it with other users.<br>
Users should be able to update expenses they created.<br>
Users should be able to delete expenses if they have not been settled.<br>
## Comments
Users should be able to view all comments on expenses they are a part of.<br>
Users should be able to create new comments on expenses they are a part of.<br>
Users should be able to update their comments on an expense.<br>
Users should be able to delete their comments from an expense.<br>
## Payments
Users should be able to view all prior and pending payments.<br>
Users should be able to settle their pending expenses.<br>
## Friends
Users should be able to view all of their friends.<br>
Users should be able to add new friends.<br>
Users should be able to remove friends.<br>
## Bonus: Groups
Users should be able to view all groups they are a part of.<br>
Users should be able to create reoccurring expenses for groups.<br>
Users should be able to update reoccurring expenses for groups.<br>
Users should be able to delete reoccurring expenses for groups.<br>
Users should be able to add and remove friends from groups.<br>

# DB Schema

![Screen Shot 2025-07-04 at 11 48 05 PM](https://github.com/user-attachments/assets/e291b77a-b153-480a-ad72-28cd1ca0a017)

Expenses Status Codes:
- pending
- partially_paid
- complete

Payment Status Codes:
- pending
- complete

Friend Request Status:
- pending
- declined
- accepted

# Backend API Routes

## EXPENSES

---
### Get all Expenses for Current User

Returns all pending and settled expenses for the current user.

* Require Authentication: true
* Request
  * Method: `GET`
  * Route path: `/api/expenses`
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "expenses": [
        {
          "id": 1,
          "description": "Dinner",
          "amount": 100.00,
          "expense_owner": 2,
          "status": "pending",
          "created_at": "2024-07-03T12:00:00",
          "updated_at": "2024-07-03T12:00:00",
          "expense_members": [
            {
              "id": 1,
              "expense_id": 1,
              "user_id": 2,
              "amount_owed": 50.00,
              "amount_paid": 0.00,
              "settled": false,
              "created_at": "2024-07-03T12:00:00",
              "updated_at": "2024-07-03T12:00:00"
            },
            {
              "id": 2,
              "expense_id": 1,
              "user_id": 3,
              "amount_owed": 50.00,
              "amount_paid": 0.00,
              "settled": false,
              "created_at": "2024-07-03T12:00:00",
              "updated_at": "2024-07-03T12:00:00"
            }
          ]
        }
      ]
    }
    ```

### Create a New Expense

Creates a new expense and splits it with other users.

* Require Authentication: true
* Request
  * Method: `POST`
  * Route path: `/api/expenses`
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "description": "Lunch",
      "amount": 60.00,
      "members": [2, 3],
      "splits": [30.00, 30.00]
    }
    ```
* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    "expense": {
      "id": 2,
      "description": "Lunch",
      "amount": 60.00,
      "expense_owner": 1,
      "status": "pending",
      "created_at": "2024-07-03T12:00:00",
      "updated_at": "2024-07-03T12:00:00",
      "expense_members": [ //show associated members part of expense (from expense_members table)
        {
          "id": 1,
          "expense_id": 2,
          "user_id": 2,
          "amount_owed": 30.00,
          "amount_paid": 0.00,
          "settled": false,
          "created_at": "2024-07-03T12:00:00",
          "updated_at": "2024-07-03T12:00:00"
        },
        {
          "id": 2,
          "expense_id": 2,
          "user_id": 3,
          "amount_owed": 30.00,
          "amount_paid": 0.00,
          "settled": false,
          "created_at": "2024-07-03T12:00:00",
          "updated_at": "2024-07-03T12:00:00"
        }
      ]
    }
    ```
* Error Response: Validation
  * Status Code: 400 - Bad Request
  * Body:
    ```json
    {
      "message": "Validation error",
      "errors": {
        "amount": "Amount must be positive",
        "members": "At least one member required"
      }
    }
    ```
### Update an Expense

Updates an expense for the current user.
**Should be disallowed if status for expense is ```partially_paid```**
* Require Authentication: true
* Request
  * Method: `PUT`
  * Route path: `/api/expenses/:expenseId`
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "description": "Dinner - Updated",
      "amount": 150.00,
      "members": [2, 3, 4],
      "splits": [50.00, 50.00, 50.00]
    }
    ```
* Successful Response
  * Status Code: 200
  * Body:
    ```json
    "expense": {
      "id": 1,
      "description": "Dinner - Updated",
      "amount": 150.00,
      "expense_owner": 1,
      "status": "pending",
      "created_at": "2024-07-03T12:00:00",
      "updated_at": "2024-07-03T12:00:00",
      "expense_members": [
        {
          "id": 1,
          "expense_id": 1,
          "user_id": 2,
          "amount_owed": 50.00,
          "amount_paid": 0.00,
          "settled": false,
          "created_at": "2024-07-03T12:00:00",
          "updated_at": "2024-07-03T12:00:00"
        },
        {
          "id": 2,
          "expense_id": 1,
          "user_id": 3,
          "amount_owed": 50.00,
          "amount_paid": 0.00,
          "settled": false,
          "created_at": "2024-07-03T12:00:00",
          "updated_at": "2024-07-03T12:00:00"
        },
        {
          "id": 3,
          "expense_id": 1,
          "user_id": 4,
          "amount_owed": 50.00,
          "amount_paid": 0.00,
          "settled": false,
          "created_at": "2024-07-03T12:00:00",
          "updated_at": "2024-07-03T12:00:00"
        }
      ]
    }
    ```
* Error Response: Not Owner
  * Status Code: 403 - Forbidden
  * Body:
    ```json
    {
      "message": "Forbidden: Only the expense owner can update this expense"
    }
    ```
* Error Response: Expense Not Found
  * Status Code: 404 - Not found
  * Body:
    ```json
    {
      "message": "Expense not found"
    }
    ```
* Error Response: Already Settled expense
  * Status Code: 400 - Bad Request
  * Body:
    ```json
    {
      "message": "Cannot update a settled expense"
    }
    ```
* Error Response: Already partially paid expense
  * Status Code: 400 - Bad Request
  * Body:
    ```json
    {
      "message": "Cannot update a partially paid expense"
    }
    ```

### Delete an Expense

Deletes an expense if it has not been settled.

* Require Authentication: true
* Request
  * Method: `DELETE`
  * Route path: `/api/expenses/:expenseId`
* Successful Response
  * Status Code: 200
  * Body:
    ```json
    {
      "message": "Expense deleted successfully"
    }
    ```
* Error Response: Already Settled Expense
  * Status Code: 400 - Bad Request
  * Body:
    ```json
    {
      "message": "Cannot delete a settled expense"
    }
    ```
* Error Response: Not Owner
  * Status Code: 403 - Forbidden
  * Body:
    ```json
    {
      "message": "Forbidden: Only the expense owner can delete this expense"
    }
    ```
* Error Response: Expense Not Found
  * Status Code: 404 - Not found
  * Body:
    ```json
    {
      "message": "Expense not found"
    }
    ```

## COMMENTS

---
### Get all Comments by an Expense's id

Returns all the comments that belong to an expense specified by id.

* Require Authentication: true
* Request
  * Method: `GET`
  * Route path: `/api/expense/:expenseId/comments`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
    "comments": [
        {
        "id": 12,
        "expenseId": 3,
        "userId": 5,
        "comment": "even split.",
        "createdAt": "2021-11-19 20:39:36",
        "updatedAt": "2021-11-20 10:06:40",
        "user": {
            "id": 5,
            "username": "Alice"
        }
        },
        {
        "id": 13,
        "expenseId": 3,
        "userId": 2,
        "comment": "[thumbs-up]",
        "createdAt": "2021-11-19 20:39:36",
        "updatedAt": "2021-11-20 10:06:40",
        "user": {
            "id": 2,
            "username": "Bob"
        }
        }
    ]
    }

    ```

* Error Response: Couldn't find an Expense with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Expense couldn't be found"
    }
    ```


---
### Create a Comment by an Expense's id

Create and return a new comment for an expense specified by id.

* Require Authentication: true
* Request
  * Method: `POST`
  * Route path: `/api/expense/:expenseId/comments`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Good coffee break!"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
    "comments": 
        {
        "id": 12,
        "expenseId": 3,
        "userId": 5,
        "comment": "Good coffee break!",
        "createdAt": "2021-11-19 20:39:36",
        "updatedAt": "2021-11-20 10:06:40",
        "user": {
            "id": 5,
            "username": "Alice"
        }

    }
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "message": "Bad Request", // (or "Validation error" if generated by Flask),
        "errors": {
            "comment": "Comment text is required"
        }
    }
    ```

* Error Response: Couldn't find an Expense with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Expense couldn't be found"
    }
    ```

* Error Response: Comment from the current user already exists for the Expense
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already has a comment for this expense"
    }
    ```


---
### Update a Comment

Update and return an existing comment.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: `PUT`
  * Route path: `/api/comments/:commentsId`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "great restaurant pick!"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
    "comments": {
        "id": 12,
        "expenseId": 3,
        "userId": 5,
        "comment": "great restaurant pick!",
        "createdAt": "2021-11-19 20:39:36",
        "updatedAt": "2021-11-20 10:06:40",
        "user": {
            "id": 5,
            "username": "Alice"
        }
      }
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "message": "Bad Request", // (or "Validation error" if generated by Flask),
        "errors": {
            "comment": "Comment text is required"
        }
    }
    ```

* Error Response: Couldn't find an Expense with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Expense couldn't be found"
    }
    ```

---
### Delete a Comment

Delete an existing comment.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: `DELETE`
  * Route path: `/api/comments/:commentId`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }

    ```

* Error Response: Couldn't find a Comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found"
    }
    ```

## PAYMENTS
### Create a Payment

Creates a new payment from the **current user (payer)** toward the **appropriate payee(s) derived from the expense**.

* **Require Authentication:** true  
* **Request**
  * **Method:** `POST`  
  * **Route path:** `/api/payments`  
  * **Headers:**  
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "expense_id": 4,
      "amount": 25.00,
      "note": "Thanks for dinner"
    }
    ```

* **Successful Response**
  * **Status Code:** 201  
  * **Headers:**  
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "payment": {
        "id": 2,
        "expense_id": 4,
        "payer_id": 1,       // current user
        "amount": 25.00,
        "status": "completed",
        "note": "Thanks for dinner",
        "created_at": "2024-07-03T12:00:00",
        "updated_at": "2024-07-03T12:00:00"
      }
    }
    ```

---

#### Error Responses

| **Invalid payment details** — amount ≤ 0 | 400 | ```json {"message":"Invalid payment details","errors":{"amount":"Amount must be greater than 0"}}``` |
| **User not part of expense**     | 403 | ```json {"message":"You are not part of this expense"}``` |
| **Expense not found**            | 404 | ```json {"message":"Expense not found"}``` |
| **Expense already fully settled**| 400 | ```json {"message":"Expense already settled"}``` |

## FRIENDS


# User Stories

# Frontend Routes

# Wireframes

# Redux State Shape

# Kanban / Scrum Board
