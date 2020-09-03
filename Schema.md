### User Table
***
| Column name  | Data Type    | constraints       |
| :---        |    :----:   |:---                 |
| id      | integer  | not null, autoIncrement, primary key |
| username   | string        | not null, unique   |
| email      | string        | not null, unique   |
| hashedPassword | string    | not null           |
| created_at | datetime      | not null           |
| updated_at | datetime      | not null           |
***
### Music Table
***
| Column name  | Data Type    | constraints       |
| :---        |    :----:   |:---                 |
| id      | integer  | not null, primary key      |
| title   | string        | not null              |
| url     | string        | not null              |
| description | string        |                   |
| user_id     | integer       | not null, unique, foreign key |
| created_at | datetime      | not null           |
| updated_at | datetime      | not null           |
* user_id references User.id
***
### Likes Table
***
| Column name  | Data Type    | constraints       |
| :---        |    :----:   |:---                 |
| id      | integer  | not null, primary key      |
| user_id   | integer       | not null, foreign key |
| music_id     | integer     | not null, unique, foreign key |
| created_at | datetime      | not null           |
| updated_at | datetime      | not null           |
* user_id references User.id
* music_id references Music.id
***
### Comments Table
***
| Column name  | Data Type    | constraints       |
| :---        |    :----:   |:---                 |
| id      | integer  | not null, primary key      |
| comment | string        | not null              |
| user_id   | integer       | not null, foreign key |
| music_id     | integer     | not null, unique, foreign key |
| created_at | datetime      | not null           |
| updated_at | datetime      | not null           |
* user_id references User.id
* music_id references Music.id
***
### Library Table
***
| Column name  | Data Type    | constraints       |
| :---        |    :----:   |:---                 |
| id      | integer  | not null, primary key      |
| user_id   | integer       | not null, foreign key |
| music_id     | integer     | not null, foreign key |
| like_id     | integer     | not null, unique, foreign key |
| updated_at | datetime      | not null           |
* user_id references User.id
* music_id references Music.id
* like_id references Likes.id