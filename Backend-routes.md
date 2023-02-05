# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints


### `Users`
+ `POST - /api/users - Creates a new user`
+ `GET - /api/users/:id` - Returns a single user
+ `PATCH - /api/users/:id` - Users to update their information

### `Session`
+ `GET - /api/session` - Restore session
+ `POST - /api/session` - Log in
+ `DELETE - /api/session` - Log out

### `Restaurants `
+ `GET - /api/courts` - Retrieve a list of all restaurants.
+ `GET - /api/courts/:id` - Retrieve a single restaurant with the specified id.


### `Reservations`
+ `POST - /api/reservations` - Create a new reservation.
+ `PUT - /api/reservations/:id` - Update an existing reservation with the specified id.
+ `DELETE - /api/reservations/:id` - Delete an existing reservation with the specified id.

### `Reviews/Ratings`
+ `GET - /api/reviews` - Retrieve a list of all reviews/ratings.
+ `GET - /api/reviews/:id` - Retrieve a single review/rating with the specified id.
+ `POST - /api/reviews` - Create a new review/rating.
+ `PATCH - /api/reviews/:id` - Update an existing review/rating with the specified id.
+ `DELETE - /api/reviews/:id` - Delete an existing review/rating with the specified id.


