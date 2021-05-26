```{{
    entities: {
        parks: {
            1: {
                id: 1,
                title: "Yosemite"
            }
            2: {
                id:2,
                title: "Sunol"
            }
        }
        trails: {
            1: {
                id: 1,
                title: "Upper Yosemite Falls Trail",
                date: "06/15/21",
                author_id: 2,
                park_id: 1,
            }
            2: {
                id: 2,
                title: "Vernal Falls",
                author_id: "1",
                park_id: "1"

            }
        }

        users: {
            1: {
                id: 1,
                username: "treeguy472"
                
            }
            2: {
                id: 2,
                username: "notbigfoot"
            }
            3: {
                id: 3,
                username: "rivergal92"
                
            }
        }
        photos: {
            1: {
                id: 1,
                title: "Falls",
                author_id: 3,
                trail_id: 1
            }
            2: {
                id: 2,
                title: "cliffside",
                author_id: 1,
                trail_id: 2
            }
        }

        reviews: {
            1: {
                id: 1,
                rating: 5,
                body: "Such a beautiful place to visit! Can't wait to go again",
                author_id: 1,
                park_id: 1
            }
        }

        ui: {
            loading: true/false,
            modal: true/false
        }

        errors: {
            login" ["Incorrect username/password combination],
            reviewForm: ["Review form cannot be blank"],
            signUpForm: ["user name is taken"]
        },

        session: { currentUserId: 2}


    }
}