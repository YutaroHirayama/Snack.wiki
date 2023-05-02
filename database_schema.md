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