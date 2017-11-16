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
    users: {
      11: {
        id: 11,
        username: "franky_frank_and_the_monkey_bunch",
        img_url: "frank_monkey.jpg"
      }
      23: {
        id: 23,
        username: "automusical",
        img_url: "robot_dance.jpg"
      },
      25: {
        id: 25,
        username: "blue_jazz_hands",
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