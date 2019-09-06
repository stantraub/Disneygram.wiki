```javascript
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "Vacation in Europe!",
        location: "Croatia",
        authorId: 11,
        userHasLiked: 0,
        numLikes: 12,
      },
      2: {
        id: 2,
        body: "I can't wait for summer!",
        location: "San Francisco",
        authorId: 25,
        userHasLiked: 1,
        numLikes: 0,
      },
      3: {
        id: 3,
        body: "Newly Renovated Death Star!!",
        location: "Death Star",
        authorId: 11,
        userHasLiked: 1,
        numLikes: 4,
      }
    },
    comments: {
      1: {
        id: 1,
        body: "Nice pic bro!!",
        authorId: 11,
        postId: 2,
      },
      2: {
        id: 2,
        body: "Where was this!!?",
        authorId: 25,
        postId: 12,
      },
      3: {
        id: 3,
        body: "LOL",
        authorId: 11,
        postId: 5,
      }
    },
    users: {
      11: {
        id: 11,
        username: "Olaf",
      },
      25: {
        id: 25,
        username: "Moana",
      }
    },
    postLikes: {
      10: {
        likerId: 11,
        postId: 1,
      },
      11: {
        likerId: 25,
        postId: 1,
      },
      12: {
        likerId: 25,
        postId: 3,
      },
    }
  },
  ui: {
    loading: true / false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    PostForm: ["Post body cannot be blank"],
    CommentForm: ["Comment cannot be blank"]
  },
  session: { currentUserId: 25 }
}
```