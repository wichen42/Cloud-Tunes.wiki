# Postgres Database Schema

## **users**
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null, indexed, unique |
| `session_token`   | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `session_token, unique: true`
* has_many `comments`
* has_many `likes`
* has_many `tracks`
* has_many `followers`

***

## **comments**
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `body`       | string    | not null              |
| `user_id`     | integer   | not null              |
| `track_id`    | integer   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
* belongs_to `user`
* index on `user_id`
* index on `track_id`

***

## **likes**
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`     | integer   | not null              |
| `track_id`    | integer   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
* index on `[:user_id, :track_id], unique: true`
* belongs to `user`
* belongs to `track`

***

## **tracks**
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`     | integer   | not null              |
| `description` | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
* belongs_to `user`
* has_many `comments`
* has_many `likes`