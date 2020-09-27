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
                    media_type: "url"
            },
            2: {
                id: 2,
                    title: "Sample text",
                    body: "This is the beginning of the end",
                    authorId: 25,
                    likerIds: [],
                    likeCount: 0,
                    media_type: "text"
            },
            3: {
                id: 3,
                    title: "Check out this picture!",
                    body: "tumbleweed is just rolling by, image goes here",
                    authorId: 21,
                    likerIds: [25],
                    likeCount: 1,
                    media_type: "photo",
                    photo_url: "activeStorage/sample_image.jpg"
            }
        },
        users: {
            19: {
                id: 19,
                    username: "Freddy",
                    email: "chasing_pavements@19.com",
                    followIds: []       
            },
            21: {
                id: 21,
                    username: "Bey",
                    email: "rolling_in_the_deep@21.com",
                    followIds: [19, 25]
            },
            25: {
                id: 25,
                    username: "Rejoice",
                    email: "hello@25.com",
                    followIds: [19] 
            }
        },
    },
    ui: {
        modalOpen: true,
        following: follow / unfollow,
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