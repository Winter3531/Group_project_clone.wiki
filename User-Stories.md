# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Playlists

### Create a Playlist

* As a logged in user, I want to be able to create a new playlist.
  * When I'm on the `/playlist` page:
    * I can create a new playlist.
      * So that I can share my playlist and favorite songs with my friends.

### Viewing Playlists

* As a logged-in user, I want to be able to view my collection of playlists.
  * When I'm on the `/collection/playlists` page:
    * I can view all the playlists I own.

* As a logged in user, I want to be able to view a specific playlist and its associated songs and likes.
  * When I'm on the `/playlists/:playlistId` page:
    * I can view the details of the playlist, as well as the associated songs and likes.
      

### Updating Playlists

* As a logged in user, I want to be able to edit my playlist by clicking an Edit button associated with the playlist.
  * When I'm on the `/playlists/:playlistId` pages:
    * I can click "Edit" to make changes to a playlist I own.
      * So that I can add and remove songs or change the playlist's name.

### Deleting Playlists

* As a logged in user, I want to be able to delete my playlist by clicking a Delete button associated with the playlist.
  * When I'm on the `/playlists/:playlistId` pages:
    * I can click "Delete" to permanently delete a playlist I own.
      
## Albums

### Create an Album

* As a logged-in user, I want to be able to create a new album.
  * When I'm on the `/albums` page:
    * I can create a new album.
      * So that I can share my songs with my friends/fans.

### Viewing albums

* As a logged-in user, I want to be able to view my collection of albums.
  * When I'm on the `/collection/albums` page:
    * I can view all the albums I own.

* As a logged-in user, I want to be able to view a specific album and its associated songs and likes.
  * When I'm on the `/albums/:albumId` page:
    * I can view the details of the albums, as well as the associated songs and likes.
      

### Updating albums

* As a logged-in user, I want to be able to edit my albums by clicking an Edit button associated with the albums.
  * When I'm on the `/albums/:albumId` pages:
    * I can click "Edit" to make changes to an album I own.
      * So that I can add and remove songs or change the album's name and the year recorded.

### Deleting albums

* As a logged in user, I want to be able to delete my albums by clicking a Delete button associated with the albums.
  * When I'm on the `/albums/:albumId` pages:
    * I can click "Delete" to permanently delete an album I own.

## Likes

### Like a playlist

* As a logged-in user, I want to be able to like a playlist by clicking a Like button associated with the playlist.
  * When I'm on the `/playlists/:playlistId` pages:
    * I can click "Like" to like or unlike a playlist.

### Follow a user

* As a logged-in user, I want to be able to follow a user by clicking a Follow button associated with the user.
  * When I'm on the `/users/:userId` pages:
    * I can click "Follow" to like or unlike a playlist.
