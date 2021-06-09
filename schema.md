# Postgres Database Schema

## users

| column          | data type | details                    |
|-----------------|-----------|----------------------------|
| `id`              | integer   | not null, primary key      |
| `email`           | string    | not, null, indexed, unique |
| `password_digest` | string    | not null                   |
| `session_token`   | string    | not null, indexed, unique  |
| `created_at`      | datetime  | not null                   |
| `updated_at`      | datetime  | not null                   |

* index on `email, unique: true`
* index on `session_token, unique: true`


## parks

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `name`        | string    | not null, indexed, unique |
| `description` | string    | not null                  |
| `map_url`     | string    | not null                  |

* index on `name, unique: true`

## reviews

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `rating`      | integer   | not null              |
| `body`        | string    |                       |
| `user_id`     | integer   | not null, indexed, foreign key   |
| `trail_id`    | integer   | not null, indexed, foreign key     |

* `user_id` references `users`
* `trail_id` references `trails`
* index on `user_id`
* index on `trail_id`

## photos

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |
| `date`        | string    | not null              |
| `trail_id`    | integer   | not null, indexed, foreign key    |
| `author_id`   | integer   | not null, indexed, foreign key     |
| `park_id`     | integer   | not null, indexed     |

* `trail_id` references `trails`
* `park_id` references `parks`
* index on `trail_id`
* index on `author_id`
* index on `park_id`

## trails

| column name            | data type | details               |
|------------------------|-----------|-----------------------|
| `id`                     | integer   | not null, primary key |
| `name`                   | string    | not null              |
| `date`                   | string    | not null              |
| `park_id`                | integer   | not null, indexed     |
| `length_in_miles`        | integer   | not null              |
| `elevation_gain_in_feet` | integer   | not null              |
| `description`            | string    | not null              |
| `tags`                   | array     |                       |
| `start_coords`           | array     | not null              |
| `created_at`             | datetime  | not null              |
| `updated_at`             | datetime  | not null              |
| `route_type`          | string    |                       |

* `author_id` references `users`
* `park_id` references `parks`
* index on `author_id`
* index on `park_id`
