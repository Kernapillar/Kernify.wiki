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
- `has_many liked_songs`
- `has_many followed_artists`
- `has_many playlists`

## `playlists`

| **column name**     | **data type** | **details** |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, indexed, primary key   |
| `title`            | string    | not null, indexed   |
| `description`    | text    |                        |
| `picture_url`     | string    |                        |
| `user_id`            | integer   | not null, foreign key   |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
- index on `id, unique: true`
- index on `title, unique: true`
- `has_many songs`
- `belongs_to user`


## `albums`

| **column name**     | **data type** | **details** |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, indexed, primary key   |
| `title`            | string    | not null, indexed   |
| `year`          | integer    |    not null                |
| `picture_url`     | string    |  not null                   |
| `artist_id`      | integer    | not null, foreign key         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
- index on `id, unique: true`
- index on `title, unique: true`
- `belongs_to artist`
- `has_many songs`
- `belongs_to artist`

## `artists`

| **column name**     | **data type** | **details** |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, indexed, primary key   |
| `name`            | string    | not null, indexed   |
| `bio`          | text    |                        |
| `picture_url`     | string    |   not null                     |
| `artist_id`      | integer    |  foreign key         |
| `user_id`         | integer   | not null, foreign key   |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
- index on `id, unique: true`
- index on `title, unique: true`
- `has_many songs through albums`
- `has_many albums`
- `has_many followers`



## `songs`
| **column name**     | **data type** | **details** |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, indexed, primary key     |
| `name`      | string    | not null, indexed               |
| `audio_url`         | string    | not null              |
| `album_id`         | integer    | not null, foreign key              |
| `artist_id`         | integer    | not null, foreign key              |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- `belongs_to album`
- `belongs_to artist`
- `has_many likes`

## `likes`
| **column name**     | **data type** | **details** |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, indexed, primary key     |
| `song_id`      | integer    | not null, foreign key        |
| `user_id`         | integer    | not null, foreign key              |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- `belongs_to song`
- `belongs_to user`

## `follows`
| **column name**     | **data type** | **details** |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, indexed, primary key     |
| `artist_id`      | integer    | not null, foreign key        |
| `user_id`         | integer    | not null, foreign key              |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- `belongs_to artist`
- `belongs_to user`

