Schema
## `users`

|**column name**           |**data type** |**details** |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `first_name`      | string    | not null, indexed         |
| `last_name`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `birthday`        | date      |                           |
| `gender`          | string    |                           |
| `country`         | string    |                           |
| `city`            | string    |                           |
| `weight`          | integer   |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `routes`

|**column name**           |**data type** |**details** |  
|-----------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `user_id`         | integer   | not null, foreign key |
| `type`            | string    | not null              |
| `elevation_total` | integer   | not null              |
| `distance_total`  | float     | not null              |
| `estimated_time`  | integer(seconds)  | not null      |
| `name`            | string    | not null              |
| `description`     | text      |                       |

## `activities`

|**column name**           |**data type** |**details** |
|-----------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `user_id`         | integer   | not null, foreign key |
| `route_id`        | integer   | not null, foreign key |
| `type`            | string    | not null              |
| `elevation_total` | integer   | not null              |
| `distance_total`  | float     | not null              |
| `end_time`        | datetime  | not null              |
| `start_time`      | datetime  | not null              |
| `name`            | string    | not null              |
| `description`     | text      |                       |

## `waypoints`

|**column name**           |**data type** |**details** |
|-----------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `route_id`        | integer   | not null, foreign key |
| `order`           | integer   | not null              |
| `lat`             | string    | not null              |
| `long`            | string    | not null              |

## `user_follows`

|**column name**           |**data type** |**details** |
|--------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `user_id`      | integer   | not null, indexed, foreign_key |
| `follower_id`  | integer   | not null, indexed, foreign_key |
