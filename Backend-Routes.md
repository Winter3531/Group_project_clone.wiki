# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Song

* A logged in user may add or remove a song from their Playlist, removing or adding it to the list of the Playlist without causing a refresh/redirect.

  * `PUT /api/playlist/:id`
  * `DELETE /api/playlist/:id`


## Likes

* A logged in user can Like or Unlike (follow/unfollow) a Playlist, Song, Artist or Albums with visible confirmation without causing a refresh/redirect.
  
  * `POST /api/playlist/:id/likes`
  * `POST /api/artist/:id/follow`
  * `POST /api/song/:id/likes`
  * `POST /api/album/:id/likes`
  * `DELETE /api/playlist/:id/likes`
  * `DELETE /api/artist/:id/follow`
  * `DELETE /api/song/:id/likes`
  * `DELETE /api/album/:id/likes`