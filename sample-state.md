```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "taylor.swift@gmail.com",
        username: "tswift89",
        profile_picture_url: "https://unsplash.com/photos/LVMG26EQfsk",
        is_private: false 
      },
      2: {
        id: 2,
        email: "drake@hotmail.com",
        username: "drake",
        profile_picture_url: "https://unsplash.com/photos/gxC8OUPUeUU",
        is_private: false
      },
      3: {
        id: 3,
        email: "zedd@gmail.com",
        username: "zedd90",
        profile_picture_url: "https://unsplash.com/photos/0YHIlxeCuhg",
        is_private: true
      }
    },
    songs: {
      1: {
        id: 1,
        title: "One In a Million",
        time: 3:50,
        song_url: "https://bit.ly/2W7a3VR",
        artist_id: 20,
        album_id: 9      
      },
      2: {
        id: 2,
        title: "Formation",
        time: 3:26,
        song_url: "https://bit.ly/2Vjn2Xv",
        artist_id: 21,
        album_id: 10 
      },
      3: {
        id: 3,
        title: "bad guy",
        time: 3:14,
        song_url: "https://bit.ly/2KZXuul",
        artist_id: 22,
        album_id: 11
      },
      4: {
        id: 4,
        title: "xanny",
        time: 4:03,
        song_url: "https://bit.ly/2KZXdms",
        artist_id: 22,
        album_id: 11
      },
    },
    albums: {
      9: {
        id: 9,
        title: "One In a Million",
        year: 2018,
        category: "Dance",
        description: "",
        artist_id: 20,
        song_ids: [1],
        album_artwork_url: "https://unsplash.com/photos/9QjbejABFn8"
      },
      10: {
        id: 10,
        title: "Lemonade",
        year: 2019,
        category: "Pop",
        description: "" ,
        artist_id: 21,
        song_ids = [2],
        album_artwork_url: "https://unsplash.com/photos/bsU_7Ln2E2Y"
      },
      11: {
        id: 11,
        title: "WHEN WE FALL ASLEEP, WHERE DO WE GO?",
        year: 2019,
        category: "Alternative",
        description: "",
        artist_id: 22,
        song_ids: [3, 4],
        album_artwork_url: "https://unsplash.com/photos/0khu-rgbjzo"
      },
    },
    artists: {
     20: {
        id: 20,
        name: "Matoma",
        description: "",
        album_ids: [9],
        song_ids: [1],
        artist_image_url: "https://unsplash.com/photos/0k39-3943"
      },
      21: {
        id: 21,
        name: "Beyonce",
        description: "",
        album_ids: [10],
        song_ids: [2],
        artist_image_url: "https://unsplash.com/photos/0kxj-3049"
      },
      22: {
        id: 22,
        name: "Billie Eilish",
        description: "",
        album_ids: [11],
        song_ids: [3, 4],
        artist_image_url: "https://unsplash.com/photos/fjdk-394k"
      }
    },
    playlists: {
      49: {
        id: 49,
        name: "Gym tunes",
        description: "Songs for getting swoll",
        user_id: 1, 
        song_ids: [1, 2],
        playlist_image_url: "https://unsplash.com/photos/T4pyizC6G1k"
      },
      50: {
        id: 50,
        name: "Party songs",
        description: "Songs for the dinner party",
        user_id: 2,
        song_ids: [1, 3],
        playlist_image_url: "https://unsplash.com/photos/aso6SYJZGps"
      }
    },
    playlists_songs: {
      88: {
        playlist_id: 49,
        song_id: 1
      },
      89: {
        playlist_id: 49,
        song_id: 2
      },
      90: {
        playlist_id: 50,
        song_id: 1
      },
      91: {
        playlist_id: 50,
        song_id: 3
      }
    },
    songs_users: {
      100: {
        song_id: 1,
        user_id: 3
      },
      101: {
        song_id: 2,
        user_id: 1
      },
      102: {
        song_id: 2,
        user_id: 3
      },
      103: {
        song_id: 3,
        user_id: 3
      }
    },
    followers_followings: {
      29: {
        follower_id: 1,
        following_id: 2
      },
      30: {
        follower_id: 2,
        following_id: 1
      },
      31: {
        follower_id: 1,
        following_id: 3
      }
    }
  },
  ui: {
    loading: true/false,
    queued_song_ids: [3, 2]
  },
  errors: {
    login: ["User with that username or password does not exist"],
    user: ["Invalid username or password"],
    playlist: ["You already added this song to this playlist"],
    library: ["You already added this song to your library"]
  },
  session: { currentUserId: 3 }
}
```