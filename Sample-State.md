# Sample State
```
{
  entities: {
    playlists: {
      1: {
        id: 1,
        title: "hiphoppy",
        author_id: 5,
        songs: [1,3,5,7,54,345,56,234,32,46],
        follows: 12,
        // current_user_follows allows us to know whether to post or delete a user's like!
        current_user_follows: false
      },
      2: {
        id: 1,
        title: "groovy",
        author_id: 16,
        songs: [9,45,6,2,74,78,89,90,100,32,45],
        follows: 432,
        current_user_follows: false
      },
      3: {
        id: 1,
        title: "break up",
        author_id: 9,
        songs: [91,40,52,57,58,73,72,128,9],
        follows: 5,
        current_user_follows: true
      }
    },
    songs: {
      1: {
        id: 1,
        title: "shake it out",
        artist_id: 13,
        album_id: 2,
        song: "shake_it_out.mp3"
      },
      2: {
        id: 2,
        title: "rumble in the hood",
        artist_id: 19,
        album_id: 4,
        song: "rumble_hood.mp3"
      },
      3: {
        id: 3,
        title: "magical",
        artist_id: 19,
        album_id: 9,
        song: "magical.mp3"
      },
    },
    users: {
      11: {
        id: 11,
        username: "franky_frank_and_the_monkey_bunch",
        followed_playlists: [12,4,5,6,7,2],
        img_url: "frank_monkey.jpg"
      }
      23: {
        id: 23,
        username: "automusical",
        followed_playlists: [9,5,7,1,62],
        img_url: "robot_dance.jpg"
      },
      25: {
        id: 25,
        username: "blue_jazz_hands",
        followed_playlists: [10,50,38,25,74],
        img_url: "blue_man_high_five.jpg"
      }
    }
  },
  ui: {
    loading: true/false,
    sort_playlists: some-sorting-function
  },
  errors: {
    login: ["Incorrect username/password combination"],
    playlistForm: ["Title cannot be blank"],
  },
  session: {
    id: 57,
    username: "puppyhead",
    img_url: "floppy_ears.jpg"
  }
}
```