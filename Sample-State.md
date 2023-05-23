``` js

{
  entities: {
    users: {
        1: {
            id: 1,
            username: "iLoveSpidey",
            email: "spideyfan@gmail.com"
        },
        2: {
            id: 2,
            username: "notMichele",
            email: "notMichele@gmail.com"
        }
      },

    businesses: {
      3: {
        id: 3,
        name: "Barn Joo",
        city: "NYC",
        state: "NY"
      },
      4: {
        id: 4,
        name: "Krusty Krab",
        city: "NYC",
        state: "NY"
      }
    
      reviews: {
        5: {
            id: 5,
            body: "This was the best food I've had in my life! I would do anything to relive the 
                  experience of eating a Krabby Patty again!",
            user_id: 2,
            business_id: 4, 
            rating: 5
        }, 
        6: {
            id: 6,
            body: "It was horrible!! The worst experience I've ever had eating out. The food was 
                  inedible and the service was very lacking.",
            user_id: 1,
            business_id: 4, 
            rating: 1
        }
      }
    },

  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"],
  },
  session: { currentUserId: 25 }
} 
```