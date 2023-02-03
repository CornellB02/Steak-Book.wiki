``` JavaScript
{
  entities: {
    courts: {
      1: {
        id: 1,
        name: "Rucker Park",
        location: "Harlem, NY",
        imgUrl: "https://example.com/rucker-park.jpg",
        reviews: [1, 2]
      },
      2: {
        id: 2,
        name: "Prospect Park",
        location: "Brooklyn, NY",
        imgUrl: "https://example.com/prospect-park.jpg",
        reviews: [3, 4]
      }
    },
    users: {
      11: {
        id: 11,
        username: "hoop_lover",
        imgUrl: "https://example.com/hoop_lover.jpg"
      },
      25: {
        id: 25,
        username: "bball_fanatic",
        imgUrl: "https://example.com/bball_fanatic.jpg"
      }
    },
    reviews: {
      1: {
        id: 1,
        body: "Great court, good lighting!",
        authorId: 11,
        courtId: 1
      },
      2: {
        id: 2,
        body: "Not enough space for parking",
        authorId: 25,
        courtId: 1
      },
      3: {
        id: 3,
        body: "Good court, but far from subway",
        authorId: 11,
        courtId: 2
      },
      4: {
        id: 4,
        body: "Loved the scenery around the court!",
        authorId: 25,
        courtId: 2
      }
    },
    reservations: {
      1: {
        id: 1,
        userId: 11,
        courtId: 1,
        date: "2022-02-01",
        time: "10:00 AM"
      },
      2: {
        id: 2,
        userId: 25,
        courtId: 1,
        date: "2022-02-01",
        time: "11:00 AM"
      }
    },
    availability: {
      1: [
        { id: 1, courtId: 1, date: "2022-02-01", time: "10:00 AM", reserved: false },
        { id: 2, courtId: 1, date: "2022-02-01", time: "11:00 AM", reserved: true },
        { id: 3, courtId: 1, date: "2022-02-02", time: "10:00 AM", reserved: false }
      ],
      2: [
        { id: 4, courtId: 2, date: "2022-02-01", time: "10:00 AM", reserved: true },
        { id: 5, courtId: 2, date: "2022-02-01", time: "11:00 AM", reserved: false },
        { id: 6, courtId: 2, date: "2022-02-02", time: "10:00 AM", reserved: true }
      ]
    }
  },
  session: {
    currentUser: 11

```