# Database Schema

## `users`

| column name   | data type     | details  |
| :------------- | :------------- | :----- |
| id     | integer | not null, primary key |
| email     | string | not null, indexed, unique |
| username     | string      |   not null, indexed, unique |
| profile_picture_url     | string      |   |
| is_private     | boolean      |  not null |
| password_digest     | string      |   not null |
| session_token | string     |    not null, indexed, unique |
| created_at     | datetime      |   not null |
| updated_at | datetime     |    not null |

* has many `playlists`
* has many `songs`
* has many `followers` ***bonus***
* has many `followings` ***bonus***
* can set profile to `private` or `public` ***bonus***

## `songs`

| column name   | data type     | details  |
| :------------- | :------------- | :----- |
| id     | integer | not null, primary key |
| title     | string | not null |
| time    | time | not null |
| song_url    | string | not null |
| artist_id     | integer | not null, indexed, foreign key |
| album_id     | integer      | not null, indexed, foreign key  |
| created_at     | datetime      |   not null |
| updated_at | datetime     |    not null |

* belongs to `artist`
* belongs to `album` 
* has many `playlists`
* has many `users`
* **note**: `album` is the `song` for singles

## `albums`

| column name   | data type     | details  |
| :------------- | :------------- | :----- |
| id     | integer | not null, primary key |
| title     | string | not null |
| year     | integer | not null |
| category     | string |  |
| description     | text |  |
| artist_id     | integer | not null, indexed, foreign key |
| album_artwork_url     | string | |
| created_at     | datetime      |   not null |
| updated_at | datetime     |    not null |

* belongs to `artist`
* has many `songs`

## `artists`

| column name   | data type     | details  |
| :------------- | :------------- | :----- |
| id     | integer | not null, primary key |
| name     | string | not null |
| description     | text |  |
| artist_image_url     | string | |
| created_at     | datetime      |   not null |
| updated_at | datetime     |    not null |

* has many `albums`
* has many `songs`

## `playlists`

| column name   | data type     | details  |
| :------------- | :------------- | :----- |
| id     | integer | not null, primary key |
| name     | string | not null |
| description     | string |  |
| playlist_image_url     | string |  |
| user_id     | integer | not null, indexed, foreign key  |
| created_at     | datetime      |   not null |
| updated_at | datetime     |    not null |

* belongs to `user`
* has many `songs`

## `playlists_songs`

| column name   | data type     | details  |
| :------------- | :------------- | :----- |
| id     | integer | not null, primary key |
| playlist_id     | integer | not null, indexed, foreign key |
| song_id     | integer | not null, indexed, foreign key  |
| created_at     | datetime      |   not null |
| updated_at | datetime     |    not null |

* belongs to `playlist`
* belongs to `song`
* index on `[:playlist_id, :song_id]`, unique

## `songs_users`

| column name   | data type     | details  |
| :------------- | :------------- | :----- |
| id     | integer | not null, primary key |
| song_id     | integer | not null, indexed, foreign key |
| user_id     | integer | not null, indexed, foreign key  |
| created_at     | datetime      |   not null |
| updated_at | datetime     |    not null |

* belongs to `user`
* belongs to `song`
* index on `[:song_id, :user_id]`, unique 

## `followers_followings` (***bonus***)

| column name   | data type     | details  |
| :------------- | :------------- | :----- |
| id     | integer | not null, primary key |
| follower_id     | integer | not null, indexed, foreign key |
| following_id     | integer | not null, indexed, foreign key |
| created_at     | datetime      |   not null |
| updated_at | datetime     |    not null |

* belongs to `following`
* belongs to `follower`
* index on `[:follower_id, :following_id]`, unique
