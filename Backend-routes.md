# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints


### `Users`
+ `GET - /api/users/:id` - Returns a single user with the specified id
+ POST /api/users - Creates a new user

### `Sessions`
+ GET /api/sessions - Restore session
+ POST /api/sessions - Log in
+ DELETE /api/sessions - Log out

### `Courts`
+ GET /api/courts - Retrieve a list of all courts.
+ GET /api/courts/:id - Retrieve a single court with the specified id.
+ PUT /api/courts/:id - Update an existing court with the specified id.

### `Reservations`
+ GET /api/reservations - Retrieve a list of all reservations.
+ GET /api/reservations/:id - Retrieve a single reservation with the specified id.
+ POST /api/reservations - Create a new reservation.
+ PUT /api/reservations/:id - Update an existing reservation with the specified id.
+ DELETE /api/reservations/:id - Delete an existing reservation with the specified id.

### `Reviews/Ratings`
+ GET /api/reviews - Retrieve a list of all reviews/ratings.
+ GET /api/reviews/:id - Retrieve a single review/rating with the specified id.
+ POST /api/reviews - Create a new review/rating.
+ PUT /api/reviews/:id - Update an existing review/rating with the specified id.
+ DELETE /api/reviews/:id - Delete an existing review/rating with the specified id.


