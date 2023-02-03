# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints


### `Users`
+ `GET - /api/users/:id` - Returns a single user with the specified id
+ `POST - /api/users - Creates a new user`

### `Session`
+ `GET - /api/session` - Restore session
+ `POST - /api/session` - Log in
+ `DELETE - /api/session` - Log out

### `Courts`
+ `GET - /api/courts` - Retrieve a list of all courts.
+ `GET - /api/courts/:id` - Retrieve a single court with the specified id.


### `Reservations`
+ `GET - /api/reservations` - Retrieve a list of all reservations.
+ `GET - /api/reservations/:id` - Retrieve a single reservation with the specified id.
+ `POST - /api/reservations` - Create a new reservation.
+ `PUT - /api/reservations/:id` - Update an existing reservation with the specified id.
+ `DELETE - /api/reservations/:id` - Delete an existing reservation with the specified id.

### `Reviews/Ratings`
+ `GET - /api/reviews` - Retrieve a list of all reviews/ratings.
+ `GET - /api/reviews/:id` - Retrieve a single review/rating with the specified id.
+ `POST - /api/reviews` - Create a new review/rating.
+ `PATCH - /api/reviews/:id` - Update an existing review/rating with the specified id.
+ `DELETE - /api/reviews/:id` - Delete an existing review/rating with the specified id.


