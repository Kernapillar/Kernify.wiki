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
- `has_many orders`
- `has_many licenses through order`
- `has_many order`

## `products`

| **column name**     | **data type** | **details** |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, indexed, primary key     |
| `name`            | string    | not null                  |
| `category`    | string    | not null                  |
| `cost`            | integer   | not null                  |
| `details`         | string    | not null                  |
| `license`         | string    | not null                  |
| `audio_url`         | string    |  not null                 |
| `picture_url`         | string    |     not null              |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- `has_many users through order`

## `orders`
| **column name**     | **data type** | **details** |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, indexed, primary key     |
| `product_id`      | integer    | not null, indexed, foreign key                  |
| `user_id`         | integer    | not null, indexed, foreign key               |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- `belongs_to products`
- `belongs_to users`

