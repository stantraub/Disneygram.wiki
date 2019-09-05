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

### NOTE: User has many followers/following (self-join)

## `Posts`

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
| `post_id`           | integer        | not null, indexed, unique |
| `created_at`	  | datetime	  | not null                  |
| `updated_at`	  | datetime	  | not null                  |

* `user_id` references `users`
* `post_id` references `posts`
* index on `[:post_id, :user_id], unique: true`
* show first person in follower array that liked the photo

## `Comments`

| column name |	data type |	details |
| -------------   |:-------------:| -------------------------:|
| `id`              | integer       | not null, primary key     |
| `body`        | string        | not null, indexed, unique |
| `author_id`           | integer        | not null, indexed, unique |
| `post_id`           | integer        | not null, indexed, unique |
| `created_at`	  | datetime	  | not null                  |
| `updated_at`	  | datetime	  | not null                  |

* `author_id` references `users`
* `post_id` references `posts`
* index on `author_id`