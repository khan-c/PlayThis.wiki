# Sample State
```
{
  entities: {
    playlists: {
      1: {
        id: 1,
        title: "hiphoppy",
        author_id: 5,
        img_url: "dj-avascript/hoppeduphip.jpg",
        playlist_songs_ids: [1,3,5,7,54,345,56,234,32,46],
        follows: 12,
        current_user_follows: false
      },
      2: {
        id: 1,
        title: "groovy",
        author_id: 16,
        img_url: "wiggly/groove.jpg",
        playlist_songs_ids: [9,45,6,2,74,78,89,90,100,32,45],
        follows: 432,
        current_user_follows: false
      },
      3: {
        id: 1,
        title: "break up",
        author_id: 9,
        img_url: "boilerplate/breakingup.jpg",
        playlist_songs_ids: [91,40,52,57,58,73,72,128,9],
        follows: 5,
        current_user_follows: true
      }
    },
    playlist_songs: {
      3: {
        id: 34,
        title: "shake it out",
        artist: "wonderboy",
        album_id: 2,
        file_path: "shake_it_out.mp3"
      },
      7: {
        id: 12,
        title: "rumble in the hood",
        artist: "big homie",
        album_id: 4,
        file_path: "rumble_hood.mp3"
      },
      65: {
        id: 97,
        title: "magical",
        artist: "taymor lift",
        album_id: 9,
        file_path: "magical.mp3"
      },
    },
    users: {
      11: {
        id: 11,
        username: "franky_frank_and_the_monkey_bunch",
        followed_playlist_ids: [12,4,5,6,7,2],
        followed_users_ids: [4,6,2,7,56],
        img_url: "frank_monkey.jpg",
        current_user_follows: true
      }
      23: {
        id: 23,
        username: "automusical",
        followed_playlist_ids: [9,5,7,1,62],
        followed_users_ids: [17,4,124,47,25,5],
        img_url: "robot_dance.jpg",
        current_user_follows: true
      },
      25: {
        id: 25,
        username: "blue_jazz_hands",
        followed_playlist_ids: [10,50,38,25,74],
        followed_users_ids: [6,22,54,24,87],
        img_url: "blue_man_high_five.jpg",
        current_user_follows: true
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    sessionErrors: [
      "Incorrect username/password combination",
      "Username cannot be blank", 
      "Username already taken", 
      "Password must be 6 or more characters", 
      "Password cannot be blank"
    ],
    playlistFormErrors: ["Title cannot be blank"],
    playbackErrors: ["Error while playing song."]
  },
  session: {
    currentUser: {
      id: 57,
      username: "puppyhead",
      img_url: "floppy_ears.jpg"
      friend_ids: [1,5,6],
      followed_playlist_ids: [5,43,15,7,9]
    }
  },
  playback: {
    currentlyPlayingId: 2,
    currentSongDuration: 194,
    currentPlaybackTime: 57,
    playQueue: [1,4,67],
    playStatus: "PLAYING" ["PLAYING", "PAUSED", "LOADING"]
  }
}
```