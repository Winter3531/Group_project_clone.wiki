# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/`

### Logged in:
This page displays a side bar with links to the home page, search page, your library, creating a playlist, your liked songs, and your playlists that you've created. The top displays your user information. The body of the page is music that you have recently listened to. 

### Logged out
This page displays a side bar with a link to the home page, search page, your library, creating a playlist, and liked songs. Upon clicking a link that requires credentials, the user will be prompted to log in. At the top, there is a nav bar with the option to sign up or log in. The body of the page will display recently created playlists. 

* `GET /`


## `/collection/playlists`

This page displays the users playlists

* `POST /playlists`

## `/playlists/:playlistId`

This page displays individual Playlist with associated Likes, as well as a navigation bar with login/signup or logout buttons.  If the logged in user owns the Playlist, this page also displays an update and delete button.  Logged in users can like the Playlist.

* `GET /playlists/:playlistId`
* `POST /playlists/:playlistId/likes`
* `DELETE /playlists/:playlistId/likes`

## `/collection/tracks`

This page displays all the songs a user has produced.

* `GET /songs`

## `/songs/:songId`

A user can add, edit delete and view all of their songs.

* `POST /songs`
* `PUT /songs/:songId`
* `DELETE /songs/:songId`

## `/users/:userId`

On another users page a user will be able to view their playlists and users they are following

* `GET /users/:userId`
* `POST /users/:userId/likes`
* `DELETE /users/:userId/likes`

## `/search`

A user will be able to search for songs, users, albums and playlists.

* `GET /playlists`