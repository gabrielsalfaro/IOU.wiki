# Example Redux State

```javascript

{
  session: {
    user: {
      id: 1,
      username: "DemoUser",
      email: "demo@aa.io"
    }
  },

  users: {
    1: {
      id: 1,
      username: "DemoUser",
      email: "demo@aa.io",
      firstname: "Demo",
      lastname: "User",
      profile_image: "https://example.com/demo.png"
    },
    2: {
      id: 2,
      username: "Alice123",
      email: "alice@email.com",
      firstname: "Alice",
      lastname: "Wong",
      profile_image: null
    }
  },

  expenses: {
    1: {
      id: 1,
      description: "Dinner",
      expense_owner: 1,
      status: "pending",
      created_at: "2025-07-08 12:00:00",
      updated_at: "2025-07-08 12:10:00",
      expense_member_ids: [1, 2],
      comment_ids: [1],
      payment_ids: [1]
    }
  },

  expenseMembers: {
    1: {
      id: 1,
      expense_id: 1,
      user_id: 1,
      amount_owed: 40.00,
      settled: true,
      created_at: "2025-07-08 12:00:00",
      updated_at: "2025-07-08 12:10:00"
    },
    2: {
      id: 2,
      expense_id: 1,
      user_id: 2,
      amount_owed: 60.00,
      settled: false,
      created_at: "2025-07-08 12:00:00",
      updated_at: "2025-07-08 12:10:00"
    }
  },

  comments: {
    1: {
      id: 1,
      expense_id: 1,
      user_id: 1,
      content: "I paid the bill",
      created_at: "2025-07-08 12:00:00",
      updated_at: "2025-07-08 12:10:00"
    }
  },

  payments: {
    1: {
      id: 1,
      payer_id: 2,
      amount: 60.00,
      expense_id: 1,
      status: "completed",
      created_at: "2025-07-08 12:00:00",
      updated_at: "2025-07-08 12:10:00"
    }
  },

  friends: {
    2: {
      id: 2,
      user_id: 1,
      friend_id: 2,
      status: "accepted",
      created_at: "2025-07-08 12:00:00",
      updated_at: "2025-07-08 12:10:00"
    },
    3: {
      id: 3,
      user_id: 1,
      friend_id: 3,
      status: "pending",
      created_at: "2025-07-08 12:00:00",
      updated_at: "2025-07-08 12:10:00"
    }
  },
}


```