{
  entities: {
    users: {
        1: {
            id: 1,
            email: "candy@skull.com",
            name: "First Last",
        },
        2: {
            id: 1,
            email: "candy2@skull2.com",
            name: "First2 Last2",
        }
        },
    cart: {
        1: {
            userId: 1,
            productId: 1,
            amount: 2
        },
        2:{
            userId: 1,
            productId: 2,
            amount: 3
        },
    },
    product: {
        1: {
            id: 1, 
            name: "street-fighter-ply",
            price: "149.99",
            details: "A blast from the past"
        },
        2: {
            id: 2, 
            name: "indy-anc-wireless-earbuds"
            price: "129.99"
            details: "Loaded with top tech." 
        }
    },
    category:{
        1:{
            id:1,
            name: "True Wireless",
            productId: 1
        }
        2:{
            id:2,
            name: "True Wireless",
            productId: 3
        }
    }
    reviews: {
        1: {
            id: 1,
            review: 'ENJOY LISTENING TO PODCASTS AND MUSIC WITH GOOD BASS LEVELS',
            rating: 5,
            userId: 1,
            productId: 2
            }
    },
    session: { currentUserId: 1},
    errors: {
        login: ["Incorrect username/password combination"],
        Review: ["reivew cannot be blank"],
    },
    ui: {
        loading: true/false,
        modal: true/false
      }
}