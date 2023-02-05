``` JavaScript
{
  entities: {
    steakhouses: {
      1: {
        id: 1,
        name: "Peter Luger Steakhouse",
        location: "Brooklyn, NY",
        imgUrl: "https://example.com/peter-luger.jpg",
        reviews: [1, 2]
      },
      2: {
        id: 2,
        name: "Keens Steakhouse",
        location: "Manhattan, NY",
        imgUrl: "https://example.com/keens.jpg",
        reviews: [3, 4]
      }
    },
    users: {
      11: {
        id: 11,
        email: "steaklover@email.com",
        imgUrl: "https://example.com/steaklover.jpg"
      },
      25: {
        id: 25,
        email: "steakfanatic@email.com",
        imgUrl: "https://example.com/steakfanatic.jpg"
      }
    },
    reviews: {
      1: {
        id: 1,
        body: "Great steaks, excellent service!",
        authorId: 11,
        steakhouseId: 1
      },
      2: {
        id: 2,
        body: "Expensive, but worth it!",
        authorId: 25,
        steakhouseId: 1
      },
      3: {
        id: 3,
        body: "Tasty steaks, but small portions",
        authorId: 11,
        steakhouseId: 2
      },
      4: {
        id: 4,
        body: "Loved the atmosphere and the drinks!",
        authorId: 25,
        steakhouseId: 2
      }
    },
    reservations: {
      1: {
        id: 1,
        userId: 11,
        steakhouseId: 1,
        date: "2022-02-01",
        time: "7:00 PM"
      },
      2: {
        id: 2,
        userId: 25,
        steakhouseId: 1,
        date: "2022-02-01",
        time: "8:00 PM"
      }
    }
  },
  session: {
    currentUser: 11
  }
}

```