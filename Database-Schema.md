### User
| column name     | datatype | details                   |
|-----------------|----------|---------------------------|
| id              | integer  | not null, primary key     |
| username        | string   | not null, indexed, unique |
| email           | string   | not null, indexed, unique |
| password_digest | string   | not null                  |
| session_token   | string   | not null, indexed, unique |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |

### Server
| column name | datatype | details               |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| name        | string   | not null              |
| owner_id    | integer  | not null, foreign key |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |

### Channel
| column name | datatype | details               |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| name        | string   | not null              |
| server_id   | integer  | not null, foreign key |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |

### Post
| column name | datatype | details               |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| body        | string   | not null              |
| channel_id  | integer  | not null, foreign key |
| owner_id    | integer  | not null, foreign key |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |