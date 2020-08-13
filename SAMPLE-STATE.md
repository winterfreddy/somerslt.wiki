```javascript
{
    entities: {
        blogs: {
            1: {
                id: 1,
                    title: "This is a cool video",
                    body: "This is a video url, link goes here",
                    authorId: 19,
                    likerIds: [21, 25],
                    likeCount: 2,
            },
            2: {
                id: 2,
                    title: "Sample text",
                    body: "This is the beginning of the end",
                    authorId: 25,
                    likerIds: [],
                    likeCount: 0,
            },
            3: {
                id: 3,
                    title: "Check out this picture!",
                    body: "tumbleweed is just rolling by, image goes here",
                    authorId: 21,
                    likerIds: [25],
                    likeCount: 1,
            }
        },
        users: {
            19: {
                id: 19,
                    username: "Freddy",
                    email: "chasing_pavements@19.com",
                    authoredBlogIds: [1],
                    likedBlogIds: [],
                    followIds: []       
            },
            21: {
                id: 21,
                    username: "Bey",
                    email: "rolling_in_the_deep@21.com",
                    authoredBlogIds: [3],
                    likedBlogIds: [1],
                    followIds: [19, 25]
            },
            25: {
                id: 25,
                    username: "Rejoice",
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
        like: like / unlike
    },
    errors: {
        login: ["Incorrect email/password combination"],
        signup: ["Username/Email/Password cannot be blank", "Invalid username/email", "Password too short"],
        blogForm: ["blog title and/or body cannot be blank"],
    },
    session: { currentUserId: 25 }
}
```