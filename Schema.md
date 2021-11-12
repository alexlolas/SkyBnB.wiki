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

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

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
|  `user_id` | integer  | not null, indexed, foreign key  |
|  `listing_id` |  integer | not null, indexed, foreign key  |
|  `created_at` | datetime  |  not null |
|  `updated_at` | datetime  |  not null |

* `user_id` references `users`
* `listing_id` references `listings`
* index on [:listing_id, :user_id], unique: true

