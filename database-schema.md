## users

| column name   | data type     | details  |
| ------------- | ------------- | ----- |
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
* has many `followers` 
* has many `followings`
* has many `songs`
* can set profile to `private` or `public`

## songs

| column name   | data type     | details  |
| ------------- | ------------- | ----- |
| id     | integer | not null, primary key |
| title     | string | not null |
| time    | integer | not null |
| artist_id     | integer | not null, indexed |
| album_id     | integer      |   not null, indexed |

* belongs to `artist`
* belongs to `album` 
* has many `playlists`
* has many `users`

## albums

| column name   | data type     | details  |
| ------------- | ------------- | ----- |
| id     | integer | not null, primary key |
| title     | string | not null |
| year     | integer | not null |
| category     | string |  |
| studio     | string |  |
| description     | text |  |
| artist_id     | integer | not null, indexed |
| album_artwork_url     | string | |

* belongs to `artist`
* has many `songs`

## artists

| column name   | data type     | details  |
| ------------- | ------------- | ----- |
| id     | integer | not null, primary key |
| name     | string | not null |
| description     | text |  |
| artist_image_url     | string | |

* has many `albums`
* has many `songs`

## playlists

| column name   | data type     | details  |
| ------------- | ------------- | ----- |
| id     | integer | not null, primary key |
| name     | string | not null |
| description     | string |  |
| playlist_image_url     | string |  |
| created_at     | datetime      |   not null |
| updated_at | datetime     |    not null |

* has many `users`
* has many `songs`

## playlists_users

| column name   | data type     | details  |
| ------------- | ------------- | ----- |
| id     | integer | not null, primary key |
| user_id     | integer | not null |
| playlist_id     | integer | not null  |

* belongs to `user`
* belongs to `playlist`
* index on `[:user_id, :playlist_id]`

## playlists_songs

| column name   | data type     | details  |
| ------------- | ------------- | ----- |
| id     | integer | not null, primary key |
| playlist_id     | integer | not null |
| song_id     | integer | not null  |

* belongs to `playlist`
* belongs to `song`
* index on `[:playlist_id, :song_id]`

## songs_users

| column name   | data type     | details  |
| ------------- | ------------- | ----- |
| id     | integer | not null, primary key |
| song_id     | integer | not null |
| user_id     | integer | not null  |

* belongs to `user`
* belongs to `song`
* index on `[:song_id, :user_id]`

## followers_followings

| column name   | data type     | details  |
| ------------- | ------------- | ----- |
| id     | integer | not null, primary key |
| follower_id     | integer | not null, indexed |
| following_id     | integer | not null, indexed |

* belongs to `following`
* belongs to `follower`
* index on `[:follower_id, :following_id]`
