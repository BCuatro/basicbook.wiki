# _Users_

| Column Name      | Data Type | Detail                  |
|------------------|-----------|-------------------------|
| id               | integer   | null false, primary key |
| email            | string    | null false, unique      |
| first_name       | string    | null false              |
| last_name        | string    | null false              |
| bio              | text      | null false              |
| password_digest  | string    | null false              |
| session_token    | string    | null false, unique      |
| created_at       | datetime  | null false              |
| updated_at       | datetime  | null false              |


# _Posts_

| Column Name | Data Type | Detail                  |
|-------------|-----------|-------------------------|
| id          | integer   | null false, primary key |
| author_id   | integer   | null false, unique      |
| profile_id  | integer   | null false              |
| body        | text      | null false              |
| created_at  | datetime  | null false              |
| updated_at  | datetime  | null false              |

# _Comments_

| Column Name       | Data Type | Detail                  |
|-------------------|-----------|-------------------------|
| id                | integer   | null false, primary key |
| author_id         | integer   | null false, unique      |
| post_id           | integer   | null false              |
| status_id         | integer   | null false              |
| parent_comment_id | integer   | null false              |
| body              | text      | null false              |
| created_at        | datetime  | null false              |
| updated_at        | datetime  | null false              |



# _Friends_

| Column Name | Data Type | Detail                  |
|-------------|-----------|-------------------------|
| id          | integer   | null false, primary key |
| user_id     | integer   | null false, unique      |
| friend_id   | integer   | null false              |
| created_at  | datetime  | null false              |
| updated_at  | datetime  | null false              |

# _Friend Request_
| Column Name  | Data Type | Detail                  |
|--------------|-----------|-------------------------|
| id           | integer   | null false, primary key |
| user_id      | integer   | null false, unique      |
| requester_id | integer   | null false              |
| acceptance   | boolean   | null false              |
| created_at   | datetime  | null false              |
| updated_at   | datetime  | null false              |

# _Likes_
| Column Name   | Data Type | Detail                  |
|---------------|-----------|-------------------------|
| id            | integer   | null false, primary key |
| liker_id      | integer   | null false, unique      |
| likeable_id   | integer   | null false              |
| likeable_type | string    | null false              |
| created_at    | datetime  | null false              |
| updated_at    | datetime  | null false              |