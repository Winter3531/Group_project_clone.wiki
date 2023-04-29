```javascript
{
    users: {
        1: {
            id: 1,
            username: "Demo",
            email: "demo@aa.io"
        }
    },
    albums: {
        1: {
            id: 1,
            album_name: "Spotipy Singles",
            year_recorded: 2023,
            album_length: "25min 38sec",
            Songs: [
                {
                    Id: 1,
                    song_name: "Whatever",
                    song_length: "3 min 2 sec",
                    album_id: 1,
                }
            ],
            artist_info: {
                user_id: 1,
                artist_name: "Artist Name"
            }
        },
    },
    playlists: {
        1: {
            id: 1,
            playlist_name: "Xyz",
            owner_id: 1,
            Songs: [
                {
                    Id: 1,
                    song_name: "Whatever",
                    song_length: "3 min 2 sec",
                    album_id: 1,
                }
            ],
            artist_info: {
                user_id: 1,
                username: "ArtistName01"
            }
        },
    },
    likes: {
        1: {
            user_id: 1,
            type: "playlist",
            like_id: 2
        },
        2: {
            user_id: 1,
            type: "user",
            like_id: 3
        }
    },
    music_player: {
        unknown: "mystery"
    },
}
```