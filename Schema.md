# Postgres Database Schema

## `users`

|  column name | data type  |  details |
|---|---|---|
| `id`  |  integer | not null, primary key |
|  `username` | string  |  not null, indexed, unique |
|  `email` |  string | not null, indexed, unique  |
|  `password_digest` | string  |  not null |
|  `session_token` | string  |  not null, indexed, unique |
|  `created_at` | datetime  | not null  |
|  `updated_at` |  datetime | not null  |

* indexed on `username, unique: true`
* indexed on `email, unique: true`
* indexed on `session_token, unique: true`

## `listings`

|  column name | data type  |  details |
|---|---|---|
| `id`  |  integer | not null, primary key  |
| `title`  | string  | not null  |
|  `body` |  string |  not null |
| `location` | string| not null, indexed|
|  `author_id` |  integer |  not null, indexed, foreign key |
|  `created_at` | datetime  |  not null |
|  `updated_at` |  datetime | not null  |

* `author_id` references `users`
* indexed on `author_id`
* indexed on `location`

## `ratings`

|  column name |  data type |  details |
|---|---|---|
|  `id` |  integer |  not null, primary key |
|  `rating` |  integer |  not null |
|  `user_id` | integer  | not null, indexed, foreign key  |
|  `listing_id` |  integer | not null, indexed, foreign key  |
|  `created_at` | datetime  |  not null |
|  `updated_at` | datetime  |  not null |

* `user_id` references `users`
* `listing_id` references `listings`
* indexed on [`listing_id`, `user_id`], unique: true

## `comments`

| column name | data type  |  details |
|---|---|---|
|  `id` | integer  | not null, primary key  |
|  `user_id` | integer  | not null, indexed, foreign key  |
|  `body` | string  | not null  |
|  `comment_id` | integer  | not null, indexed |
| `listing_id`  | integer  |  not null, indexed, foreign key |
| `created_at`  |  datetime | not null  |
|  `updated_at` | datetime  | not null  |

* `user_id` references `users`
* `listing_id` references `listings`
* indexed on `user_id`
* indexed on `listing_id`
* indexed on `comment_id`

## `likes`

| column name  |  data type |  details |
|---|---|---|
|  `id` |  integer |  not null, primary key |
|  `user_id` | integer  | not null, indexed, foreign key  |
|  `comment_id` |  integer | not null, indexed, foreign key   |
|  `created_at` | datetime  |  not null |
|  `updated_at` |  datetime | not null  |

* `user_id` references `users`
* `comment_id` references `comments`
* indexed on `user_id`
* indexed on `comment_id`


