## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/session
  * Body: none

* Successful Response when there is a logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

* Successful Response when there is no logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": null
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith",
        "token": ""
      }
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": [
        "Email or username is required",
        "Password is required"
      ]
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith",
        "token": ""
      }
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": [
        "User with that email already exists"
      ]
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": [
        "User with that username already exists"
      ]
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": [
        "Invalid email",
        "Username is required",
        "First Name is required",
        "Last Name is required"
      ]
    }
    ```
## Playlists

### Get all Current User's Playlists

Returns all the playlist of the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/session/playlists
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Playlist": [
        {
          "id": 1,
          "ownerId": 1,
          "name": "Playlist Name",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```

### Get details of a Playlist from an id

Returns the details of a playlist specified by its id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/playlists/:playlistId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Playlist": [
        {
          "id": 1,
          "ownerId": 1,
          "name": "Playlist Name",
          "song_num": 5, 
          "playlist_len": "10 min 14 sec",
          "likes": 3,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "Songs": [{
                     "Id": 1, 
                     "song_name": "Whatever",
                     "song_length": "3 min 2 sec",
                     "artist_id": 1,
                     "album_id": 1,
            }],
          "owner": {
                    "id": 1, 
                    "name": "Dean" 
             }
        }
      ]
    }
    ```

* Error response: Couldn't find a Playlist with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Playlist couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Playlist

Creates and returns a new Playlist.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/playlists
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Playlist Name Goes Here"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "ownerId": 1,
      "name": "Playlist Name",
      "song_num": 0, 
      "playlist_len": "0 mins",
      "likes": 3,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Playlist name is required",
      ]
    }
    ```

### Delete a Playlist

Deletes an existing Playlist.

* Require Authentication: true
* Require proper authorization: Playlist must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/playlists/:playlistId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Playlist with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Playlist couldn't be found",
      "statusCode": 404
    }
    ```
### Edit a Playlist

Updates and returns an existing Playlist.

* Require Authentication: true
* Require proper authorization: Playlist must belong to the current user
* Request
  * Method: PUT
  * URL: /api/playlists/:playlistId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "name": "Name of playlist"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "ownerId": 1,
      "name": "Name of playlist",
      "song_num": 0, 
      "playlist_len": "0 mins",
      "likes": 3,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Playlist Name is required",
      ]
    }
    ```

* Error response: Couldn't find a Playlist with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Playlist couldn't be found",
      "statusCode": 404
    }
    ```

## Likes

### Add a like for playlists.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/playlists/:playlistId/likes
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "type": "Playlist",
      "like_id": 1
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "likes": {
        "id": 1,
        "type": "Playlist",
        "like_id": 1
      }
    }
    ```

  ### Remove a playlist like.
 

* Require Authentication: true
* Require proper authorization: Like must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/playlists/:playlistId/likes
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

   ```json
  {
    "message": "Successfully deleted",
    "statusCode": 200
  }
  ```

* Error response: Couldn't find a like with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ``` json
    {
      "message": "Playlist like couldn't be found",
      "statusCode": 404
    }
    ```

### Follow a user.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/users/:userId/likes
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "type": "user",,
      "like_id": 1
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "likes": {
        "id": 1,
        "type": "user",
        "like_Id": 1
      }
    }
    ```

  ### Unfollow a user.
 

* Require Authentication: true
* Require proper authorization: Follow must belong to the current user.
* Request
  * Method: DELETE
  * URL: /api/users/:userId/likes
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

   ```json
  {
    "message": "Successfully deleted",
    "statusCode": 200
  }
  ```

* Error response: Couldn't find a follow with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ``` json
    {
      "message": "User follow couldn't be found",
      "statusCode": 404
    }
    ```

### Add a like for Songs.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/songs/:songId/likes
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "type": "song",
      "like_id": 1
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "likes": {
        "id": 1,
        "type": "song",
        "like_id": 1
      }
    }
    ```

  ### Remove a song like.
 

* Require Authentication: true
* Require proper authorization: Like must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/songs/:songId/likes
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

   ```json
  {
    "message": "Successfully deleted",
    "statusCode": 200
  }
  ```

* Error response: Couldn't find a like with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ``` json
    {
      "message": "Song like couldn't be found",
      "statusCode": 404
    }
    ```

### Add a like for Album.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/albums/:albumId/likes
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "type": "album",
      "like_id": 1
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "likes": {
        "id": 1,
        "type": "album",
        "like_id": 1
      }
    }
    ```

  ### Remove an album like.
 

* Require Authentication: true
* Require proper authorization: Like must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/albums/:albumId/likes
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

   ```json
  {
    "message": "Successfully deleted",
    "statusCode": 200
  }
  ```

* Error response: Couldn't find a like with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ``` json
    {
      "message": "Album like couldn't be found",
      "statusCode": 404
    }
    ```


## Album

### Get all Current User's Albums.

Returns all the albums of the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/session/albums
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Albums": [
        {
          "id": 1,
          "name": "Album Name",
          "year_recorded": 2017,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```

### Get details of a Album from an id.

Returns the details of an album specified by its id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/albums/:albumId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Album": [
        {
          "id": 1,
          "artist_name": {
                          "id": 1,
                          "artist_name": "Dean"
                         }
          "album_name": "Album Name",
          "year_recorded": 2017,
          "album_len": "10 min 14 sec",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "Songs": [{
                     "Id": 1, 
                     "song_name": "Whatever",
                     "song_length": "3 min 2 sec",
                     "artist_id": 1,
                     "album_id": 1,
            }],
        }
      ]
    }
    ```

* Error response: Couldn't find an album with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Album couldn't be found",
      "statusCode": 404
    }
    ```

### Create an Album

Creates and returns a new Album.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/albums
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Album Name Goes Here"
      "year_recorded": 2017
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    
    ```json
    {
      "Album": [
        {
          "id": 1,
          "artist_name": {
                          "id": 1,
                          "artist_name": "Dean"
                         }
          "album_name": "Album Name",
          "year_recorded": 2017,
          "album_len": "10 min 14 sec",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "Songs": [{
                     "Id": 1, 
                     "song_name": "Whatever",
                     "song_length": "3 min 2 sec",
                     "artist_id": 1,
                     "album_id": 1,
            }],
        }
      ]
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Album name is required",
        "Year recorded is required"
      ]
    }
    ```

### Delete an Album

Deletes an existing Album.

* Require Authentication: true
* Require proper authorization: Album must belong to the current user.
* Request
  * Method: DELETE
  * URL: /api/album/:albumId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find an album with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Album couldn't be found",
      "statusCode": 404
    }
    ```

### Edit an Album

Updates and returns an existing Ablum.

* Require Authentication: true
* Require proper authorization: Album must belong to the current user
* Request
  * Method: PUT
  * URL: /api/albums/:albumsId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "name": "Name of album"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Album": [
        {
          "id": 1,
          "artist_name": {
                          "id": 1,
                          "artist_name": "Dean"
                         }
          "album_name": "Album Name",
          "year_recorded": 2017,
          "album_len": "10 min 14 sec",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "Songs": [{
                     "Id": 1, 
                     "song_name": "Whatever",
                     "song_length": "3 min 2 sec",
                     "artist_id": 1,
                     "album_id": 1,
            }],
        }
      ]
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Album Name is required",
      ]
    }
    ```

* Error response: Couldn't find an Album with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Album couldn't be found",
      "statusCode": 404
    }
    ```

## Songs

### Remove a song from an album

* Require Authentication: true
* Require proper authorization: Song must belong to the current user.
* Request
  * Method: DELETE
  * URL: /api/songs/:songId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a song with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Song couldn't be found",
      "statusCode": 404
    }
    ```

## Add Query Filters to Get All Albums

Return albums filtered by query parameters.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/albums

  * Query Parameters
    * page: integer, minimum: 0, maximum: 10, default: 0
    * size: integer, minimum: 0, maximum: 20, default: 20
    * minLength: decimal, optional
    * maxLength: decimal, optional
    * yearRecorded: integer, optional, minimum: 0
    * albumName: string, optional, minimum: 0
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Albums":[
        {
          "id": 1,
          "name": "Album Name",
          "year_recorded": 2017,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ],
      "page": 2,
      "size": 25
    }
    ```

* Error Response: Query parameter validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Page must be greater than or equal to 0",
        "Size must be greater than or equal to 0",
        "Maximum length is invalid",
        "Minimum length is invalid",
        "Year Recorded must be greater than or equal to 0",
        "Album Name length must be greater than or equal to 0"
      ]
    }
    ```