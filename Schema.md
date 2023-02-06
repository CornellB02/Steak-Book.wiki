## `Users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `F-name`          | string    | not null                  |
| `L-name`          | string    | not null                  |
| `phone_number`    | string    | not null,                 |
| `address`         | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `display_name`    | string    | not null, default: ""     |
| `dietary_pref`    | string    | not null, default: ""     |
| `special_reqs`    | string    | not null, default: ""     |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many reservations`
+ `has_many reviews`
+ `has_many notifications`

## `Restaurants`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `longitude`          | decimal   | not null                       |
| `latitude`           | decimal   | not null                       |
| `phone_number`       | string    | not null                       |
| `description`        | string    | not null                       |
| `open_time`          | string    | not null                       |
| `close_time`         | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `name`
+ `has many reservations`
+ `has many reviews`

## `Reservations`
| column name       | data type | details                     |
|:------------------|:---------:|:----------------------------|
| `id`              | bigint    | not null, primary key       |
| `user`            | references| not null, foreign_key: true |
| `court`           | references| not null, foreign_key: true |
| `start_time`      | datetime  | not null,                   |
| `end_time`        | datetime  | not null,                   |
| `created_at`      | datetime  | not null                    |
| `updated_at`      | datetime  | not null                    |
+ index on `user_id`
+ index on `court_id`
+ `belongs_to a user`
+ `belongs_to a court`

## `Reviews`
| column name       | data type | details                     |
|:------------------|:---------:|:----------------------------|
| `id`              | bigint    | not null, primary key       |
| `user`            | references| not null, foreign_key: true |
| `court`           | references| not null, foreign_key: true |
| `rating`          | integer   | not null                    |
| `review_content`  | text      | not null                    |
| `created_at`      | datetime  | not null                    |
| `updated_at`      | datetime  | not null                    |
+ index on `user_id`
+ index on `court_id`
+ `belongs_to a user`
+ `belongs_to a court`

## `Notifications`
| column name       | data type | details                     |
|:------------------|:---------:|:----------------------------|
| `id`              | bigint    | not null, primary key       |
| `user`            | references| not null, foreign_key: true |
| `reservation`     | references| not null, foreign_key: true |
| `created_at`      | datetime  | not null                    |
| `updated_at`      | datetime  | not null                    |
+ index on `user_id`
+ index on `reservation_id`
+ `belongs_to a user`
+ `belongs_to a reservation`