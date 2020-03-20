```
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "Matthew@gmail.com",
        username: "MatthewMichael",
        following: [2, 3],
        followers: [2]
      },
      2: {
        id: 2,
        email: "patpat@gmail.com",
        username: "PatBack",
        following: [2, 3],
        followers: [2, 3]

      },
      3: {
        id: 3,
        email: "Luke@gmail.com",
        username: "LuketheDuke",
        following: [2],
        followers: [2]
      },
    }
    posts: {
      1: {
        id: 1,
        title: Glorious Gold,
        body: "Where the sun shines bright and warm.",
        userId: 1
      },
      2: {
        id: 2,
        title: Black and yellow,
        body: "Save the bees!",
        userId: 3
    }
    likes: {
      10: {
        id: 10,
        postId: 2,
        userId: 2
      },
      11: {
        id: 11,
        postId: 1,
        userId: 2
      },
    }
  errors: {
    session: ["Incorrect username or password."],
    posts: ["Posts can't be blank."]
  },
  session: { currentUserId: 1 }
 },
}
```