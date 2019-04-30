```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "taylor.swift@gmail.com",
        username: "tswift89",
        profilePictureUrl: "https://unsplash.com/photos/LVMG26EQfsk",
        isPrivate: false 
      },
      2: {
        id: 2,
        email: "drake@hotmail.com",
        username: "drake",
        profilePictureUrl: "https://unsplash.com/photos/gxC8OUPUeUU",
        isPrivate: false
      },
      3: {
        id: 3,
        email: "zedd@gmail.com",
        username: "zedd90",
        profilePictureUrl: "https://unsplash.com/photos/0YHIlxeCuhg",
        isPrivate: true
      }
    },
    songs: {
      1: {
        id: 1,
        title: "One In a Million",
        time: 3:50,
        songUrl: "https://bit.ly/2W7a3VR",
        artistId: 20,
        albumId: 9      
      },
      2: {
        id: 2,
        title: "Formation",
        time: 3:26,
        songUrl: "https://bit.ly/2Vjn2Xv",
        artistId: 21,
        albumId: 10 
      },
      3: {
        id: 3,
        title: "bad guy",
        time: 3:14,
        songUrl: "https://bit.ly/2KZXuul",
        artistId: 22,
        albumId: 11
      },
      4: {
        id: 4,
        title: "xanny",
        time: 4:03,
        songUrl: "https://bit.ly/2KZXdms",
        artistId: 22,
        albumId: 11
      },
    },
    albums: {
      9: {
        id: 9,
        title: "One In a Million",
        year: 2018,
        category: "Dance",
        description: "",
        artistId: 20,
        songIds: [1],
        albumArtworkUrl: "https://unsplash.com/photos/9QjbejABFn8"
      },
      10: {
        id: 10,
        title: "Lemonade",
        year: 2019,
        category: "Pop",
        description: "" ,
        artistId: 21,
        songIds = [2],
        albumArtworkUrl: "https://unsplash.com/photos/bsU_7Ln2E2Y"
      },
      11: {
        id: 11,
        title: "WHEN WE FALL ASLEEP, WHERE DO WE GO?",
        year: 2019,
        category: "Alternative",
        description: "",
        artistId: 22,
        songIds: [3, 4],
        albumArtworkUrl: "https://unsplash.com/photos/0khu-rgbjzo"
      },
    },
    artists: {
     20: {
        id: 20,
        name: "Matoma",
        description: "",
        albumIds: [9],
        songIds: [1],
        artistImageUrl: "https://unsplash.com/photos/0k39-3943"
      },
      21: {
        id: 21,
        name: "Beyonce",
        description: "",
        albumIds: [10],
        songIds: [2],
        artistImageUrl: "https://unsplash.com/photos/0kxj-3049"
      },
      22: {
        id: 22,
        name: "Billie Eilish",
        description: "",
        albumIds: [11],
        songIds: [3, 4],
        artistImageUrl: "https://unsplash.com/photos/fjdk-394k"
      }
    },
    playlists: {
      49: {
        id: 49,
        name: "Gym tunes",
        description: "Songs for getting swoll",
        userId: 1, 
        songIds: [1, 2],
        playlistImageUrl: "https://unsplash.com/photos/T4pyizC6G1k"
      },
      50: {
        id: 50,
        name: "Party songs",
        description: "Songs for the dinner party",
        userId: 2,
        songIds: [1, 3],
        playlistImageUrl: "https://unsplash.com/photos/aso6SYJZGps"
      }
    },
    playlistsSongs: {
      88: {
        playlistId: 49,
        songId: 1
      },
      89: {
        playlistId: 49,
        songId: 2
      },
      90: {
        playlistId: 50,
        songId: 1
      },
      91: {
        playlistId: 50,
        songId: 3
      }
    },
    songsUsers: {
      100: {
        songId: 1,
        userId: 3
      },
      101: {
        songId: 2,
        userId: 1
      },
      102: {
        songId: 2,
        userId: 3
      },
      103: {
        songId: 3,
        userId: 3
      }
    },
    followersFollowings: {
      29: {
        followerId: 1,
        followingId: 2
      },
      30: {
        followerId: 2,
        followingId: 1
      },
      31: {
        followerId: 1,
        followingId: 3
      }
    }
  },
  ui: {
    loading: true/false,
    queuedSongIds: [3, 2],
    currentSongId: 1,
    isPlaying: true/false,
    shufflePlay: true/false, 
    repeat: none/once/all,
    showLibraryNav: true/false,
    showSongOptions: true/false
  },
  errors: {
    login: ["User with that username or password does not exist"],
    user: ["Invalid username or password"]
  },
  session: { currentUserId: 3 }
}
```