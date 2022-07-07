# Backend Routes

## HTML 
+ `GET /` - `StaticPagesController#root`

## API Endpoints(Backend)
### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `playlists`
+ `GET /api/playlists` - returns a user's playlists, also used in search
+ `GET /api/playlists/:id` - single playlist show page
+ `POST /api/playlists` - creates a new playlist
+ `PATCH /api/playlists/:id` - updates an existing playlist
+ `DELETE /api/playlists/:id` - removes a user's playlist

### `playlist_items`
+ `POST /api/playlist_items` - adds a track to a playlist
+ `DELETE /api/playlist_items` - removes a track from a playlist

### `artists`
+ `GET /api/artists` - returns all artists for search use
+ `GET /api/artists/:id` - single artist's show page


### `albums`
+ `GET /api/albums` - returns all albums for search use
+ `GET /api/albums/:id` - single album show page

### `tracks`
+ `GET /api/tracks` - returns all tracks for search use

### `likes`
+ `POST /api/likes` - adds a like to a track
+ `DELETE /api/likes` - removes a like from a track

### `follows`
+ `POST /api/follows` - follows an artist
+ `DELETE /api/follows` - unfollows an artist

Note: likes, follows and tracks do not have their own `GET` route because they will be rendered via their associations. 