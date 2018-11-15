## Users
|        id       |  integer |   not null, primary key   |
|:---------------:|:--------:|:-------------------------:|
|     username    |  string  |     not null, indexed     |
|      email      |  string  | not null, indexed, unique |
| password_digest |  string  |          not null         |
|  session_token  |  string  | not null, indexed, unique |
| profile_pic_url |  string  |          not null         |
|    created_at   | datetime |          not null         |
|   updated_at    | datetime |          not null         |

## Playlists
|     id     |  integer | not null, primary key |
|:----------:|:--------:|:---------------------:|
| author_id  |  integer |        indexed        |
|    title   |  string  |   not null, indexed   |
| created_at | datetime |        not null       |
| updated_at | datetime |        not null       |


## Song_playlists
|      id     |  integer | not null, primary key |
|:-----------:|:--------:|:---------------------:|
|   song_id   |  integer |        indexed        |
| playlist_id |  integer |        indexed        |
|  created_at | datetime |        not null       |
|  updated_at | datetime |        not null       |

## Songs
|     id     |  integer | not null, primary key |
|:----------:|:--------:|:---------------------:|
|  album_id  |  integer |   not null, indexed   |
|    title   |  string  |   not null, indexed   |
|  song_url  |  string  |        not null       |
| created_at | datetime |        not null       |
| updated_at | datetime |        not null       | 

## Song-artists
|     id     |  integer | not null, primary key |
|:----------:|:--------:|:---------------------:|
|  artist_id |  integer |   not null, indexed   |
|   song_id  |  integer |   not null, indexed   |
| created_at | datetime |        not null       |
| updated_at | datetime |        not null       |

## Albums
|     id     |  integer | not null, primary key |
|:----------:|:--------:|:---------------------:|
|  image_url |  string  |        not null       |
|    title   |  string  |   not null, indexed   |
| created_at | datetime |        not null       |
| updated_at | datetime |        not null       |

## Artists
|     id     |  integer | not null, primary key |
|:----------:|:--------:|:---------------------:|
|    name    |  string  |   not null, indexed   |
|  image_url |  string  |                       |
| created_at | datetime |        not null       |
| updated_at | datetime |        not null       |

## Follows
|        id        |  integer | not null, primary key |
|:----------------:|:--------:|:---------------------:|
|  followeable_id  |  integer |        not null       |
| followeable_type |  string  |       not null        |
|    created_at    | datetime |        not null       |
|    updated_at    | datetime |        not null       |          

# Bonus

## Song_genres
|     id     |  integer | not null, primary key |
|:----------:|:--------:|:---------------------:|
|  genre_id  |  integer |   not null, indexed   |
|   song_id  |  integer |   not null, indexed   |
| created_at | datetime |        not null       |
| updated_at | datetime |        not null       |

## Genres
|     id     |  integer | not null, primary key |
|:----------:|:--------:|:---------------------:|
|    title   |  string  |   not null, indexed   |
| created_at | datetime |        not null       |
| updated_at | datetime |        not null       |