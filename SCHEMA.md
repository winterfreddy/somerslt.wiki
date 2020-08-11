# Postgres Database Schema

## `Users`
Column Name     | Data Type | Details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`email  `         | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* index on `email, unique: true`
* index on `session_token, unique: true`

## `Blogs`
Column Name     | Data Type | Details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`body`            | string    | not null
`likes`           | integer   | not null
`author_id`       | integer   | not null, indexed, foreign_key
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* `author_id` references `users`
* index on `author_id`

## `Likes`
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

## `Follows`
Column Name     | Data Type | Details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`user1_id`        | integer   | not null, indexed, foreign_key
`user2_id`        | integer   | not null, indexed, foreign_key
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* `user1_id` references `users`
* `user2_id` references `users`
* index on `[:user1_id, :user2_id], unique: true`
// validates user1_id != user2_id