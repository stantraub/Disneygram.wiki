```javascript
{
    entities: {
        pics: {
            1: {
                id: 1,
                    body: "Vacation in Europe!",
                        authorId: 11
      }
        },
        comments: {
            1: {
                id: 1,
                    body: "Nice pic bro!!",
                        authorId: 11,
      },
            2: {
                id: 2,
                    body: "Where was this!!?",
                        authorId: 25,
      },
            3: {
                id: 3,
                    body: "LOL",
                        authorId: 11,
      }
        },
        users: {
            11: {
                id: 11,
                    username: "1337Hacker",
                        authoredIds: [1, 3],        
      },
            25: {
                id: 25,
                    username: "CodeLover",
                        authoredIds: [2]
            }
        },
        PicLikes: {
            10: {
                likerId: 11,
                    PicId: 1,
      },
            11: {
                likerId: 25,
                    PicId: 1,
      },
            12: {
                likerId: 25,
                    PicId: 3,
      },
        }
    },
    ui: {
        loading: true / false
    },
    errors: {
        login: ["Incorrect username/password combination"],
            PicForm: ["Picture can't be empty"],
  },
    session: { currentUserId: 25 }
}
```