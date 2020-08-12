```javascript
{
    entities: {
        blogs: {
            1: {
                id: 1,
                    body: "This is a video url",
                    authorId: 19,
                    likerIds: [21, 25],
                    likeCount: 2,
            },
            2: {
                id: 2,
                    body: "This is the beginning of the end",
                    authorId: 25,
                    likerIds: [],
                    likeCount: 0,
            },
            3: {
                id: 3,
                    body: "tumbleweed is just rolling by",
                    authorId: 21,
                    likerIds: [25],
                    likeCount: 1,
            }
        },
        users: {
            19: {
                id: 19,
                    email: "chasing_pavements@19.com",
                    authoredBlogIds: [1],
                    likedBlogIds: [],
                    followIds: []       
            },
            21: {
                id: 21,
                    email: "rolling_in_the_deep@21.com",
                    authoredBlogIds: [3],
                    likedBlogIds: [1],
                    followIds: [19, 25]
            },
            25: {
                id: 25,
                    email: "hello@25.com",
                    authoredBlogIds: [2],
                    likedBlogIds: [1, 3],
                    followIds: [19] 
            }
        },
    },
    ui: {
        modalOpen: true
        loading: true / false
        following: follow / unfollow
    },
    errors: {
        login: ["Incorrect username/password combination"],
        blogForm: ["blog body cannot be blank"],
    },
    session: { currentUserId: 25 }
}
```