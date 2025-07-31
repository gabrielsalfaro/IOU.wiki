# Example Redux State

```javascript
{
  session: {
    user: {
      id,
      username,
      email,
      ...
    }
  },
  posts: {
    [postId]: {
      id,
      userId,
      imageUrl,
      caption,
      ...
    }
  },
  comments: {
    [commentId]: {
      id,
      postId,
      userId,
      content
    }
  },
  likes: {
    [likeId]: {
      id,
      postId,
      userId
    }
  },
  friends: {
    [friendId]: {
      id,
      user1Id,
      user2Id,
      status
    }
  },
  friendRequests: {
    [requestId]: {
      id,
      senderId,
      receiverId,
      status
    }
  },
  notifications: {
    [notificationId]: {
      id,
      senderId,
      receiverId,
      type,
      message,
      is_read,
      created_at
    }
  }
}

```