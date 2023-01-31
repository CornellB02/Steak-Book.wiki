``` JavaScript
{
  entities: {
    courts: {
      1: {
        id: 1,
        name: "Rucker Park",
        location: "Harlem, NY",
        availability: [
          { date: "2022-02-01", time: "10:00 AM", reserved: false },
          { date: "2022-02-01", time: "11:00 AM", reserved: true },
          { date: "2022-02-02", time: "10:00 AM", reserved: false }
        ],
        reviews: [
          { id: 1, body: "Great court, good lighting!", authorId: 11 },
          { id: 2, body: "Not enough space for parking", authorId: 25 }
        ],
        imgUrl: "https://example.com/rucker-park.jpg"
      },
      2: {
        id: 2,
        name: "Prospect Park",
        location: "Brooklyn, NY",
        availability: [
          { date: "2022-02-01", time: "10:00 AM", reserved: true },
          { date: "2022-02-01", time: "11:00 AM", reserved: false },
          { date: "2022-02-02", time: "10:00 AM", reserved: true }
        ],
        reviews: [
          { id: 3, body: "Good court, but far from subway", authorId: 11 },
          { id: 4, body: "Loved the scenery around the court!", authorId: 25 }
        ],
        imgUrl: "https://example.com/prospect-park.jpg"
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
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reservationForm: ["Already reserved at this time"]
  },
  suggestionsDashboard: {
    courts: ["Rucker Park", "Prospect Park"],
    reservations: []
  }
};
```