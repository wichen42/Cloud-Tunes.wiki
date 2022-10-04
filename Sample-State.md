    { entities: {
        users: {
            1: {
                id: 1,
                username: user_1,
            },
            2: {
                id: 2,
                username: user_2,
            },
            allIds: [1,2]
        },
        tracks: {
            1: {
                id: 1,
                trackName: "User1_First Track",
                trackArtist: "user_1"
                trackDetails: "Track Description"
                likes: [1],
                comments: [1,2]
            },
            2: {
                id: 2,
                trackName: "User2_First Track",
                trackArtist: "user_2",
                trackDetails: "Track Description"
                likes: [2],
                comments: []
            }
            allIds[1,2]
        },
        comments: {
            1: {
                id: 1,
                userId: 1,
                body: "Lorem ipsum dolor sit amet, consectetur adipiscing elit."
            },
            2: {
                id: 2,
                userId: 1,
                body: "Lorem ipsum dolor sit amet, consectetur adipiscing elit."
            },
            allIds: [1,2]
        },
        likes: {
            1: {
                id: 1,
                userId: 1,
                trackId: 1
            },
            2: {
                id: 2,
                userId: 2,
                trackId: 2
            }
            allIds: [1]
        }
    },
    session: {
        currentUser: 1
    }
    ui: {
        modalOpen: true
    }
    errors: {
        userErrors: [],
        sessionErrors: [],
        postErrors: []
    }
}