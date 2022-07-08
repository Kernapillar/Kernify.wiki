* `/` 
    * `Home`
* `/login`
    * `SessionForm`
* `/signup` 
    * `UserForm`
* `/playlists` (a user's playlists index page)
* `/playlists/:id` (a playlist show page)
    * `PlaylistItem` 
* `/playlists/new`
    * `PlaylistForm`
* `/search`
    * `SearchForm`
    * `SearchIndex`
        * `SearchItem`
* `/library`
    * `LibraryIndex`
        * `LibraryItem` (can be playlists, albums or artists)
* `/artists/:id` (artist's home page)
    * `ArtistIndex` 
        * `ArtistItem` (artist's albums)