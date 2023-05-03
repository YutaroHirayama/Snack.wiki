# Database Schema

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null, unique          |
| password    | string    | not null,                 |
| first_name  | string    | not null,                 |
| last_name   | string    | not null,                 |
| email       | string    | not null, indexed, unique |
| profile_pic | string    |                           |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## `channels`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| owner_id    | integer   | foreign key               |
| channel_name| string    |                           |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |


## `channel-member`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| channel_id  | integer   | not null, foreign key     |
| user_id     | integer   | not null, foreign key     |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## `messages`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| owner_id    | integer   | not null, foreign key     |
| channel_id  | integer   | not null, foreign key     |
| message     | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## `replies`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| owner_id    | integer   | not null, foreign key     |
| message_id  | integer   | not null, foreign key     |
| message     | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |