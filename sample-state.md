```
{
    entities:{
        users: {
            1: {
                id: 1,
                username: 'walnut_creme'
            },
            2: {
                id: 2,
                username: 'crotchety_supreme'
            }
        },
        posts: {
            1: {
                id: 1,
                posterId: 1,
                description: 'New leather for crafting'
            },
            2: {
                id: 2,
                posterId: 1,
                description: 'Heritage hen's speckled egg'
            }
            3: {
                id: 3,
                posterId: 2,
                description: 'A very long line at the cinema'
            }
        },
        pictures: {
            1: {
                id: 1,
                postId: 2
            },
            2: {
                id: 2,
                postId: 3
            }
            3: {
                id: 3,
                postId: 1
            }
        },
        likes: {
            1: {
                id: 1,
                postId: 3,
                likerId: 2
            }
            2: {
                id: 2,
                postId: 3,
                likerId: 1
            }
        },
        comments: {
            1: {
                id: 1,
                postId: 2,
                commenterId: 2,
                body: "What a lovely color for an egg!"
            }
            2: {
                id: 2,
                postId: 3,
                commenterId: 1,
                body: "How rare- a good old-fashioned cinema"
            }
        }
    },
    ui:{
        loading: true/false,
        modal: true/false
    },
    errors:{
        login: ["Incorrect username/password combination"],
        postForm: ["Post just contain pictures"],
        postForm: ["Must be signed in to edit post"],
        post: ["Must be signed in to comment"]
    },
    session:{
        currentUser: {
            id: 1,
            username: 'walnut_creme'
        }
    },
}
```