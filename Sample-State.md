``` javascript
{
  entities: {
    reviews: {
      1: {
        id: 1,
        body: "The view was beautiful. However, the trail was dirty and muddy",
        userId: 5,
        trailId: 1,
      },
      2: {
        id: 2,
        body: "This trail was terrible. Very crowded and not a clear path to walk",
        userId: 25,
        trailId: 1,
      },
      3: {
        id: 3,
        body: "Love this trail a bit difficult for beginners, but a whole lot of fun",
        userId: 6, 
        trailId: 1,
      }
    },
    users: {
      5: {
        id: 5,
        username: "hiking",  
        email: "Nothing_but_hikes@aa.io"
      },
      6: {
        id: 6,
        username: "adventure",
        email: "adventure@aa.io"
      }
    },
    ratings: {
        1: {
           id: 1, 
           userId: 5,
           reviewId: 1,
           trailId: 1,
           rating: 3
        }
    }, 
  trails: {
        1: {
           id: 1,
           name: "Hempstead Loop", 
           description: "Casual hike with a water front view", 
           difficulty: "easy",
           length: "3.2",
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signup: ["Username already in use"],
    signup: ["Password already in use"],
    signup: ["Email is not in correct format"],
    signup: ["Email is in use"],
    signup: ["Password does not meet minimum security level"],
    reviewsForm: ["Reviews body cannot be blank"]
  },
  session: { currentUserId: 5 }
}
```