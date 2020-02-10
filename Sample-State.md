`{
  entities: {
    users: {
      1: {
        id: 1,
        username: luomel,
        email: luol@indiana.edu,
        authoredPosts: [1,2],
        likedPosts: [2],
        rebloggedPosts: [3]
        
      }
      2: {
        id: 2,
        username: lan,
        email: lan@indiana.edu,
        authoredPosts: [5],
        likedPosts: [3],
        rebloggedPosts: [4]
      }
      3: {
        id: 3,
        username: hello ,
        email: hello,
        authoredPosts: [3],
        likedPosts: [4],
        rebloggedPosts: [1]
      }
      posts: {
        1: {
          id: 1,
          title: helloworld,
          body: 
        }, 
        2: {
          id: 2,
          title: filler,
          body: filler
        },
        3: {
          id: 3,
          title: filler,
          body: filler
        },
        4: {
          id: 4,
          title: filler,
          body: filler
          
        },
        5: {
          id: 5,
          title: filler,
          body: filler
        }
      }
      comments: {
        1: {
          id: 1,
          comment: hihihih,
          commenterId: 2,
          postId: 1
        }
        2: {
          id: 2,
          comment: lolol,
          commenterId: 3,
          postId: 2
        }
        
      }
      reblogs: {
        1: {
          rebloggerId: 1,
          postId: 2
          
        },
        2: {
          rebloggerId: 3,
          postId: 3
        }
      }
      tags: {
        1: {
          id: 1,
          text: sldfjlasidfj,
          postId: 2
        },
        2: { 
          id: 2,
          text: lkjlijgsdg,
          postId: 1
          
        },
        3: {
          id: 3,
          text: sdglskdg,
          postId: 4
        
        }
        
      }
      likes: {
        1: {
          likerId: 2,
          postId: 2
        }
        2: {
          likerId: 3,
          postId: 5
        }
        3: {
          likerId: 1,
          postId: 6
        }
      }
    }
  ui: {
    loading: true/false
  },
  errors: {
    login:['Incorrect username/password combination']
    postForm: ['Post body cannot be blank']
  },
  session: { currentUser: 1 }
  }
}`