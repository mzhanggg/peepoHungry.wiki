# `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `fname`           | string    | not null, indexed, unique |
| `lname`           | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `zipcode`         | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has many reviews`

# `businesses`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `name`            | string    | not null                  |
| `address`         | string    | not null                  |
| `city`            | string    | not null                  |
| `state`           | string    | not null                  |
| `zip_code`        | string    | not null                  |
| `category`        | string    | not null                  |
| `phone_number`    | string    | not null                  |
| `long`            | decimal   | not null                  |
| `lat`             | decimal   | not null                  |
| `price_range`     | float     | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- `has many reviews`

# `reviews`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | not null, primary key          |
| `body`            | text      | not null                       |
| `rating`          | integer   | not null                       |
| `user_id`         | integer   | not null, foreign key, indexed |
| `business_id`     | integer   | not null, foreign key, indexed |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

- `user_id` references `users`
- `business_id` references `businesses`
- index on `[user_id, business_id], unique: true` 
- `belongs to user`
- `belongs to business`