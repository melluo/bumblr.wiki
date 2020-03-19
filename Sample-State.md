```
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "host1@gmail.com",
        firstName: "Bob",
        lastName: "Cargo",
        imageUrl: "/path/profiles/host1.jpg"
      },
      2: {
        id: 2,
        email: "guest1@gmail.com",
        firstName: "Tom",
        lastName: "Bingo",
        imageUrl: "/path/profiles/guest1.jpg",
        reviewId: 20
      },
      3: {
        id: 3,
        email: "guest2@gmail.com",
        firstName: "Sam",
        lastName: "Fango",
        imageUrl: "/path/profiles/guest2.jpg",
        reviewId: 30
      },
    }
    listings: {
      1: {
        id: 1,
        name: beachChair,
        description: "Where the sun shines bright and warm.",
        hostId: 1,
        address: "90 5th AveNew York, NY 10011",
        lat: 41.40338,
        long:  2.17403,
        price: 1000000.00        
      },
      2: {
        id: 2,
        name: beachChair,
        description: "Where the sun shines bright and warm.",
        hostId: 1,
        address: "90 5th AveNew York, NY 10011",
        lat: 41.40338,
        long:  2.17403,
        price: 1000000.00           
      },
    }
    bookings: {
      10: {
        id: 10,
        listingId: 1,
        guestId: 2,
        startDate: "2020-01-10",
        endDate: "2020-01-13"
      },
      11: {
        id: 11,
        listingId: 2,
        guestId: 3
        startDate: "2020-01-15",
        endDate: "2020-01-16"
      },
    }
    reviews: {
      1: {
        id: 1,
        hostId: 1,
        guestId:  2,
        listingId: 1,
        rating: 5,
        review: "Bob's was chair was great. Would definitely come back!"
      },
      2: {
        id: 1,
        hostId: 1,
        guestId:  2,
        listingId: 1,
        rating: 5,
        review: "Tom was a lovely guest. Would have him back anytime."
      },
      3: {
        id: 3,
        hostId: 1,
        guestId:  3,
        listingId: 2,
        rating: 1,
        review: "Worst chair ever!!!! What a waste of money!!!"
      },
      4: {
        id: 4,
        hostId: 1,
        guestId:  3,
        listingId: 2,
        rating: 3,
        review: "Sam has some trouble adjusting to the chair. Did the best I could to accommodate. Sorry Sam."
      },
    },
  errors: {
    session: ["Incorrect username or password."],
    booking: ["Booking is unavailable at this time."]
  },
  session: { currentUserId: 1 }
 },
}
```