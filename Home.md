# BlueTube

# users

| column name     |  data type    | details  |
| -------------   |:-------------:| -----:|
| id              | integeger     | not null, primary key |
| username        | string        | not null, indexed, unique |
| email           | string        | not null, indexed, unique |
| password_digest | string        | not null |
| session_token   | string        | not null, indexed, unique |
| created_at      | datetime      | not null |
| updated_at      | datetime      | not null |

- index on username, unique: true
- index on email, unique: true
- index on session_token, unique: true


# videos

| column name     |  data type    | details                       |
| -------------   |:-------------:| -----:                        |
| id              | integer       | not null, primary key         |
| view_count      | integer       | not null                      |
| like_count      | integer       | not null                      |
| dislike_count   | integer       | not null                      |
| title           | string        | not null                      |
| description     | string        |                               |
| video_file      | string        | not null                      | 
| url             | string        | not null, unique              |
| author_id       | integer       | not null, indexed, foreign key|
| created_at      | datetime      | not null                      |
| updated_at      | datetime      | not null                      |

- author_id references users
- index on author_id


# comments

| column name     |  data type    | details                       |
| -------------   |:-------------:| -----:                        |
| id              | integer       | not null, primary key         |
| body            | string        | not null                      |
| upvote_count    | integer       | not null                      |
| downvote_count  | integer       | not null.                     |
| parent_id       | integer       | indexed, foreign key.         |
| video_id        | integer       | not null, indexed, foreign key| 
| author_id       | integer       | not null, indexed, foreign key|
| created_at      | datetime      | not null                      |
| updated_at      | datetime      | not null                      |

- parent_id references comments
- video_id references videos
- author_id references users
- index on comment_id
- index on video_id
- index on author_id


# likes

| column name     |  data type    | details  |
| -------------   |:-------------:| -----:|
| id              | integer       | not null, primary key |
| video_id        | integer       | not null, indexed, foreign key|
| liker_id        | integer       | not null, indexed, foreign key|
| positive_like   | boolean       | not null |
| created_at      | datetime      | not null |
| updated_at      | datetime      | not null |

- liker_id references users
- video_id references videos
- index on liker_id
- index on video_id


# upvotes

| column name     |  data type    | details  |
| -------------   |:-------------:| -----:|
| id              | integeger     | not null, primary key |
| comment_id      | string        | not null, indexed, foreign key|
| voter_id        | string        | not null, indexed, foreign key|
| positive_vote   | boolean       | not null |
| created_at      | datetime      | not null |
| updated_at      | datetime      | not null |

- voter_id references users
- comment_id references comments
- index on voter_id
- index on comment_id

