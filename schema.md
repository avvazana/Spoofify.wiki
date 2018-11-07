# Users
|  Column Name  |   Data Type   |    Details             |
| ------------- | ------------- | -------------          |
|      id       | integer       | not null,primary key   |
|   username    | string        | not null, indexed      |
|      email    | string        | not null,indexed,unique|
|password_digest| string        | not null               |
|      session_token       | string  | not null,indexed,unique|
|   created_at    | datetime  | not null|
|   updated_at    | datetime  | not null|

# Playlists
|  Column Name  |   Data Type   |    Details    |
| ------------- | ------------- | ------------- |
|      id       | integer  | not null,primary key|
|   user_id    | integer  | indexed|
|      title       | string  | not null,indexed|


# Song_playlists
|  Column Name  |   Data Type   |    Details    |
| ------------- | ------------- | ------------- |
|    song_id    | integer  | indexed|
|   playlist_id | integer  | indexed|

# Songs
|  Column Name  |   Data Type   |    Details    |
| ------------- | ------------- | ------------- |
|    id    | integer  | not null, primary key|
|   albumn_id | integer  | not null, indexed|
|   title     | string  | not null, indexed

# Albums
|  Column Name  |   Data Type   |    Details    |
| ------------- | ------------- | ------------- |
|    id         | integer       | not null, primary key|
|   artist_id     | integer       | not null, indexed|
|   title       | string        | not null, indexed|

# Albums
|  Column Name  |   Data Type   |    Details    |
| ------------- | ------------- | ------------- |
|    id         | integer       | not null, primary key|
|   artist_id     | integer       | not null, indexed|
|   title       | string        | not null, indexed|

# Artist
|  Column Name  |   Data Type   |    Details    |
| ------------- | ------------- | ------------- |
|    id         | integer       | not null, primary key|
|   name        | string        | not null, indexed|
