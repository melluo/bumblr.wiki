# `users`
| column name     | data type | details                   |   
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |   
| username        | string    | not null, indexed, unique |   
| email           | string    | not null, indexed, unique |   
| password_digest | string    | not null                  | 
| session_token   | string    | not null, indexed, unique |  
| created_at      | datetime  | not null                  |  
| updated_at      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
# `follows`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| followee_id | integer   | not null, indexed, foreign key |
| follower_id | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `followee_id` references `users`
* `follower_id` references `users`
* index on `[:followee_id, :follower_id], unique: true`
# `posts`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| body        | string    | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `author_id` references `users`
* index on `author_id`
# `likes`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| post_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `user_id` references `users`
* `post_id` references `posts`
* index on `[:post_id, :user_id], unique: true`
# `comments`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| comment     | text      | not null                       |
| user_id     | integer   | not null, indexed, foreign key |
| post_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `user_id` references `users`
* `post_id` references `posts`
* index on `[:post_id, :user_id]`
# `tags`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| tag_text    | string    | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| post_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `author_id` references `users`
* `post_id` references `posts`
* index on `[:post_id, :author_id, :reblogger_id]`
# `reblogs`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| post_id      | integer   | not null, indexed, foreign key |
| author_id    | integer   | not null, indexed, foreign key |
| reblogger_id | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
* `post_id` references `posts`
* `author_id` references `users`
* `reblogger_id` references `users`
* index on `[:post_id, :author_id, :reblogger_id]`