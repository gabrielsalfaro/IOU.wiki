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
              "settled": false,
              "created_at": "2024-07-03T12:00:00",
              "updated_at": "2024-07-03T12:00:00"
            },
            {
              "id": 2,
              "expense_id": 1,
              "user_id": 3,
              "amount_owed": 50.00,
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
      "expense_owner": 1,
      "status": "pending",
      "created_at": "2024-07-03T12:00:00",
      "updated_at": "2024-07-03T12:00:00",
      "expense_members": [
        {
          "id": 1,
          "expense_id": 2,
          "user_id": 2,
          "amount_owed": 30.00,
          "settled": false,
          "created_at": "2024-07-03T12:00:00",
          "updated_at": "2024-07-03T12:00:00"
        },
        {
          "id": 2,
          "expense_id": 2,
          "user_id": 3,
          "amount_owed": 30.00,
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
          "settled": false,
          "created_at": "2024-07-03T12:00:00",
          "updated_at": "2024-07-03T12:00:00"
        },
        {
          "id": 2,
          "expense_id": 1,
          "user_id": 3,
          "amount_owed": 50.00,
          "settled": false,
          "created_at": "2024-07-03T12:00:00",
          "updated_at": "2024-07-03T12:00:00"
        },
        {
          "id": 3,
          "expense_id": 1,
          "user_id": 4,
          "amount_owed": 50.00,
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
### Get All Comments for an Expense

Returns all comments for the specified expense.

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
### Create a Comment for an Expense

Creates a comment on the specified expense.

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
        "message": "Validation error", 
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

Updates an existing comment owned by the current user.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user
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
        "message": "Validation error", 
        "errors": {
            "comment": "Comment text is required"
        }
    }
    ```

* Error Response: Comment Not Found or Unauthorized
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Expense couldn't be found or does not belong to the current user"
    }
    ```

---
### Delete a Comment

Deletes a comment owned by the current user.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user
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

* Error Response: Comment Not Found or Unauthorized
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found or does not belong to the current user"
    }
    ```


## PAYMENTS
### Create a Payment
 
### Creates a new payment from the current user (payer) toward the appropriate payee(s) derived from the expense.

* Require Authentication: true

* Request

* Method: POST

* Route path: /api/payments

* Headers:

* Content-Type: application/json

* Body:

 ```json
{
  "expense_id": 4,
  "amount": 25.00,
  "note": "Thanks for dinner"
}
```
* Successful Response

* Status Code: 201

* Headers:

* Content-Type: application/json

* Body:

 ```json
{
  "payment": {
    "id": 2,
    "expense_id": 4,
    "payer_id": 1,
    "amount": 25.00,
    "status": "completed",
    "note": "Thanks for dinner",
    "created_at": "2024-07-03T12:00:00",
    "updated_at": "2024-07-03T12:00:00"
  }
}
```
### Get All Payments for Current User
Returns all payments where the current user is the payer. Used for the Payment History Page.

* Require Authentication: true

* Request

* Method: GET

* Route path: /api/payments/current

* Successful Response

Status Code: 200

* Headers:

* Content-Type: application/json

* Body:
 ```json

{
  "payments": [
    {
      "id": 2,
      "expense_id": 4,
      "payer_id": 1,
      "amount": 25.00,
      "status": "completed",
      "note": "Thanks for dinner",
      "created_at": "2024-07-03T12:00:00"
    }
  ]
}
```
### Get All Payments for an Expense
Returns all payment records tied to a specific expense. Used to show who has paid on the Expense Details Page.

* Require Authentication: true

* Request

* Method: GET

* Route path: /api/payments/expense/:expenseId

* Successful Response

* Status Code: 200

* Headers:

* Content-Type: application/json

* Body:

 ```json
{
  "payments": [
    {
      "id": 2,
      "expense_id": 4,
      "payer_id": 1,
      "amount": 25.00,
      "status": "completed",
      "note": "Thanks for dinner",
      "created_at": "2024-07-03T12:00:00"
    }
  ]
}
```
### Update a Payment
Marks an existing payment as paid or updates its data

* Require Authentication: true

* Request

* Method: PUT

* Route path: /api/payments/:paymentId

* Headers:

* Content-Type: application/json

* Body:
 ```json

{
  "status": "completed"
}
```
* Successful Response

* Status Code: 200

* Headers:

* Content-Type: application/json

* Body:
 ```json

{
  "payment": {
    "id": 2,
    "status": "completed",
    "updated_at": "2024-07-03T13:00:00"
  }
}
```


## FRIENDS

---
### Get all Friends for the Current User

Returns a list of all accepted friends for the current user.

* Require Authentication: true
* Request
  * Method: `GET`
  * Route path: `/api/friends`
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "friends": [
        {
          "id": 12,
          "userId": 5,
          "friendId": 3,
          "status": "accepted",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-20 10:06:40"
        }
      ]
    }


    ```

---
### Add a Friend

Send a friend request to another user.

* Require Authentication: true
* Request
  * Method: `POST`
  * Route path: `/api/friends/add`
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    {
      "friendId": 3
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "friend": {
        "id": 12,
        "userId": 5,
        "friendId": 3,
        "status": "pending",
        "createdAt": "2021-11-19 20:39:36",
        "updatedAt": "2021-11-20 10:06:40"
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
        "message": "Validation error",
        "errors": {
            "comment": "friendId is required"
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
      "message": "User with the given ID does not exist"
    }
    ```

* Error Response: Comment from the current user already exists for the Expense
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Friend request already exists or users are already friends"
    }
    ```

---
### Delete a Friend

Remove an existing friend from the active user's account.

* Require Authentication: true
* Request
  * Method: `DELETE`
  * Route path: `/api/friends/remove`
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

* Error Response: Friend relationship couldn't be found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Friend relationship couldn't be found"
    }
    ```

---
### Get all Pending Friend Requests

Returns a list of all pending friend requests for the current user.

* Require Authentication: true
* Request
  * Method: `GET`
  * Route path: `/api/friends/pending`
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "friends": [
        {
          "id": 12,
          "userId": 5,
          "friendId": 3,
          "status": "pending",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-20 10:06:40"
        }
      ]
    }

    ```



---
### Accept a Pending Friend Request

Updates the status of a pending friend request to "friend".

* Require Authentication: true
* Request
  * Method: `PUT`
  * Route path: `/api/friends/accept/:friendId`
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Friend request accepted.",
      "friend": {
        "id": 12,
        "userId": 5,
        "friendId": 3,
        "status": "friend", // or accepted?
        "createdAt": "2021-11-19 20:39:36",
        "updatedAt": "2021-11-20 10:10:00"
      }
    }

    ```

---
### Decline a Pending Friend Request

Removes a pending friend request from the database.

* Require Authentication: true
* Request
  * Method: `DELETE`
  * Route path: `/api/friends/decline/:friendId`
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Friend request declined and removed."
    }

    ```



## USERS

---
### Get All Users

Returns a list of all registered users.

* Require Authentication: true
* Request
  * Method: `GET`
  * Route path: `/api/users`
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "users": [
        {
          "id": 1,
          "username": "demo",
          "email": "demo@aa.io",
          "firstname": "Demo",
          "lastname": "User",
          "profileImage": "https://example.com/image1.jpg"
        },
        {
          "id": 2,
          "username": "jdoe",
          "email": "jdoe@email.com",
          "firstname": "John",
          "lastname": "Doe",
          "profileImage": "https://example.com/image2.jpg"
        }
      ]
    }
    ```


---
### Edit Current User

Update the currently logged-in user's profile information.

* Require Authentication: true
* Request
  * Method: `PUT`
  * Route path: `/api/users/current`

  * Body: 
    ```json
    {
      "username": "newDemo",
      "firstname": "New",
      "lastname": "Name",
      "email": "newdemo@aa.io",
      "profileImage": "https://example.com/updatedimage.jpg"
    }

    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "user": {
        "id": 1,
        "username": "newDemo",
        "email": "newdemo@aa.io",
        "firstname": "New",
        "lastname": "Name",
        "profileImage": "https://example.com/updatedimage.jpg"
      }
    }

    ```

* Successful Response
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Validation error",
      "errors": {
        "email": "Email must be valid",
        "username": "Username is required"
      }
    }

    ```