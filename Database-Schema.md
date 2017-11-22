# Database Schema
## `users`
|**column**        |**data type**|**details**               |
|:-----------------|:------------|:-------------------------|
|`id`              |integer      |not null, primary key     |
|`username`        |string       |not null, indexed, unique |
|`email`           |string       |not null, indexed, unique |
|`img_url`         |string       |not null                  |
|`password_digest` |string       |not null                  |
|`session_token`   |string       |not null, indexed, unique |
|`created_at`      |datetime     |not null                  |
|`updated_at`      |datetime     |not null                  |

## `playlists`
|**column**        |**data type**|**details**                    |
|------------------|-------------|-------------------------------|
|`id`              |integer      |not null, primary key          |
|`title`           |string       |not null, indexed, unique      |
|`author_id`       |integer      |not null, indexed, foreign key |
|`img_url`         |string       |not null                       |
|`created_at`      |datetime     |not null                       |
|`updated_at`      |datetime     |not null                       |
* `author_id` references `users`

## `songs`
|**column**        |**data type**|**details**                    |
|------------------|-------------|-------------------------------|
|`id`              |integer      |not null, primary key          |
|`title`           |string       |not null, indexed              |
|`artist_id`       |integer      |not null, indexed, foreign key |
|`album_id`        |integer      |not null, indexed, foreign key |
|`playlist_id`     |integer      |indexed, foreign key           |
|`song_url`        |string       |not null                       |
|`created_at`      |datetime     |not null                       |
|`updated_at`      |datetime     |not null                       |
* a `song` may not necessarily belong to a `playlist`
* optional: `artist_id` and `album_id` would require another table (or artists and albums could be implemented as playlists themselves)

## `playlist_songs`
|**column**        |**data type**|**details**                    |
|------------------|-------------|-------------------------------|
|`id`              |integer      |not null, primary key          |
|`playlist_id`     |integer      |not null, indexed, foreign key |
|`song_id`         |integer      |not null, indexed, foreign key |
|`created_at`      |datetime     |not null                       |
|`updated_at`      |datetime     |not null                       |

## `playlist_follows`
|**column**        |**data type**|**details**                    |
|------------------|-------------|-------------------------------|
|`id`              |integer      |not null, primary key          |
|`user_id`         |integer      |not null, indexed, foreign key |
|`playlist_id`     |integer      |not null, indexed, foreign key |
|`created_at`      |datetime     |not null                       |
|`updated_at`      |datetime     |not null                       |

## `user_follows`
|**column**        |**data type**|**details**                    |
|------------------|-------------|-------------------------------|
|`id`              |integer      |not null, primary key          |
|`user_id`         |integer      |not null, indexed, foreign key |
|`followed_user_id`|integer      |not null, indexed, foreign key |
|`created_at`      |datetime     |not null                       |
|`updated_at`      |datetime     |not null                       |