# Postgres Database Schema

## users

| column          | data type | details                    |
|-----------------|-----------|----------------------------|
| id              | integer   | not null, primary key      |
| username        | string    | not null, indexed, unique  |
| email           | string    | not, null, indexed, unique |
| password_digest | string    | not null                   |
| session_token   | string    | not null, indexed, unique  |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true


## parks

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, indexed, unique |

## reviews

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| rating      | integer   | not null              |
| body        | string    |                       |
| user_id     | integer   | not null, indexed,    |
| trail_id    | integer   | not null, indexed     |

## photos

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| date        | string    | not null              |
| trail_id    | integer   | not null, indexed     |
| author_id   | integer   | not null, indexed     |
| park_id     | integer   | not null, indexed     |

## trails

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| date        | string    | not null              |
| trail_id    | integer   | not null, indexed     |
| author_id   | integer   | not null, indexed     |
| park_id     | integer   | not null, indexed     |


