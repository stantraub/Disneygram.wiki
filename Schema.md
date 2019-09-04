# Database Schema

## `Users`
| Column Name     | Data Type     | Details                   |
| -------------   |:-------------:| -------------------------:|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`	  | string	  | not null, indexed, unique |
| `created_at`	  | datetime	  | not null                  |
| `updated_at`	  | datetime	  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `Pics`

| column name |	data type |	details |
| -------------   |:-------------:| -------------------------:|
| `id`              | integer       | not null, primary key     |
| `body`        | string        | not null, indexed, unique |
| `location???`        | string        |  |
| `author_id`           | integer        | not null, indexed, unique |
| `created_at`	  | datetime	  | not null                  |
| `updated_at`	  | datetime	  | not null                  |

* `author_id` references `users`
* index on `author_id`

## `Likes`

| column name |	data type |	details |
| -------------   |:-------------:| -------------------------:|
| `id`              | integer       | not null, primary key     |
| `user_id`        | integer        | not null, indexed, unique |
| `pic_id`           | integer        | not null, indexed, unique |
| `created_at`	  | datetime	  | not null                  |
| `updated_at`	  | datetime	  | not null                  |

* `user_id` references `users`
* `pic_id` references `pics`
* index on `[:pic_id, :user_id], unique: true`

## `Comments`

| column name |	data type |	details |
| -------------   |:-------------:| -------------------------:|
| `id`              | integer       | not null, primary key     |
| `body`        | string        | not null, indexed, unique |
| `author_id`           | integer        | not null, indexed, unique |
| `pic_id`           | integer        | not null, indexed, unique |
| `created_at`	  | datetime	  | not null                  |
| `updated_at`	  | datetime	  | not null                  |

* `author_id` references `users`
* `pic_id` references `pics`
* index on `author_id`