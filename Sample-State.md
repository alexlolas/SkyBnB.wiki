```js
{
  entities: {
    listings: {
      1: {
        id: 1,
        title: "House for a medium sized group",
        body: "4 bedroom house that houses up to 8 people",
        location: "San Francisco",
        authorId: 5,
      },
      2: {
        id: 2,
        title: "House for a large sized group",
        body: "6 bedroom house that houses up to 12 people",
        location: "San Jose",
        authorId: 10,
      },
      3: {
        id: 3,
        title: "House for a small sized group",
        body: "2 bedroom house that houses up to 4 people",
        location: "Oakland",
        authorId: 10,
      }
    },
    users: {
      5: {
        id: 5,
        username: "johngreen32",
        email: "johngreen@yahoo.com"    
     },
     10: {
        id: 10,
        username: "manyhouses",
        email: "manyhouses@yahoo.com"    
     }
    },
    comments: {
      1: {
         id: 1, 
         userId: 5,
         body: "This house is nice",
         commentId: 1,
         listingId: 1
      },
      2: {
         id: 2, 
         userId: 10,
         body: "House is a little small",
         commentId: 2,
         listingId: 3
      }
    },
    ratings: {
      1: {
         id: 1, 
         rating: 5,
         userId: 5,
         listingId: 1,
      }
    },
    likes: {
      1: {
         id: 1, 
         userId: 10,
         commentId: 1,
      }
    },
    ui: {
      loading: true/false,
      modal: true/false
    },
    errors: {
      login: ["Incorrect username/password combination"],
      commentsForm: ["Comments body cannot be blank"],
      ratingValue: ["Ratings value cannot be empty"],
      listingsForm: ["Listings title/body cannot be blank"]
    },
    session: { currentUserId: 10 }
}
