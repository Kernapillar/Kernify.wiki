## `users`
| **column name**     | **data type** | **details** |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many cart_items`
- `has_many licenses`
- `has_many downloads`

## `products`

| **column name**     | **data type** | **details** |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, indexed, primary key     |
| `product_type`    | string    | not null                  |
| `cost`            | integer   | not null                  |
| `details`         | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

