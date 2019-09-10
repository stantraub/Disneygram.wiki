# Database Schema


## `users`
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

### Associations
* `user` `has_many posts` 
* `user` `has_many comments`
* `user` `has_many likes`
* `user` `has_many follows`
* `user` `has_many followers through follows`

***

## `posts`

| column name |	data type |	details |
| -------------   |:-------------:| -------------------------:|
| `id`              | integer       | not null, primary key     |
| `body`        | string        | not null |
| `location`(BONUS)        | string        |  |
| `author_id`           | integer        | not null, foreign key, indexed |
| `created_at`	  | datetime	  | not null                  |
| `updated_at`	  | datetime	  | not null                  |

* `author_id` references `users`
* index on `author_id`

### Associations
* `post` `belongs to` a `user`
* `post` `has_many comments`
* `post` `has_many likes`

***


## `likes`

| column name |	data type |	details |
| -------------   |:-------------:| -------------------------:|
| `id`              | integer       | not null, primary key     |
| `user_id`        | integer        | not null, foreign key, indexed |
| `post_id`           | integer        | not null, foreign key, indexed |
| `comment_id`           | integer        | not null, foreign key, indexed |
| `created_at`	  | datetime	  | not null                  |
| `updated_at`	  | datetime	  | not null                  |

* `user_id` references `users`
* `post_id` references `posts`
* index on `[:post_id, :user_id], unique: true`
* index on `[:comment_id, :user_id], unique: true`
* show first person in follower array that liked the photo

### Associations
* `like` `belongs to` a `user`
* `like` `belongs to` a `comment`
* `like` `belongs to` a `post`

***


## `comments`

| column name |	data type |	details |
| -------------   |:-------------:| -------------------------:|
| `id`              | integer       | not null, primary key     |
| `body`        | string        | not null |
| `author_id`           | integer        | not null, foreign key, indexed |
| `post_id`           | integer        | not null, foreign key, indexed |
| `created_at`	  | datetime	  | not null                  |
| `updated_at`	  | datetime	  | not null                  |

* `author_id` references `users`
* `post_id` references `posts`
* index on `author_id`
* index on `post_id`

### Associations
* `comment` `belongs to` a `user`
* `comment` `belongs to` a `post`
* `comment` `has_many likes`

## `follows`

| column name |	data type |	details |
| -------------   |:-------------:| -------------------------:|
| `id`              | integer       | not null, primary key     |
| `follower_id`     | integer      | not null, foreign key, indexed |
| `following_id`    | integer   | not null, foreign key, indexed |
| `created_at`	  | datetime	  | not null                  |
| `updated_at`	  | datetime	  | not null                  |

* `follower_id` references `users` (logged in user)
* `following_id` references `users` (user that current wants to follow)
*  index on `[:following_id, :follower_id], unique: true`
*  index on `follower_id`

### Associations
* `follow` `belongs to` a `follower`
* `follow` `belongs to` a `user`