# Postgres Database Schema

## `users`
Column Name     | Data Type | Details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username`        | string    | not null, indexed, unique
`email  `         | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `blogs`
Column Name     | Data Type | Details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`title`           | string    | not null
`body`            | text      | not null
`likes`           | integer   | not null
`author_id`       | integer   | not null, indexed, foreign_key
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* `author_id` references `users`
* index on `author_id`
* 'likes' refers to likes count per blog

## `likes`
Column Name     | Data Type | Details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`blog_id`         | integer   | not null, indexed, foreign_key
`user_id`         | integer   | not null, indexed, foreign_key
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* `blog_id` references `blogs`
* `user_id` references `users`
* index on `[:blog_id, :user_id], unique: true`

## `follows`
Column Name     | Data Type | Details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`follower_id`     | integer   | not null, indexed, foreign_key
`followee_id`     | integer   | not null, indexed, foreign_key
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* `follower_id` references `users`
* `followee_id` references `users`
* index on `[:follower_id, :followee_id], unique: true`
// validates follower_id != followee_id