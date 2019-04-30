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

* index on `email, unique: true`
* index on `session_token, unique: true`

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

* `user_id` references `users`
* index on `user_id`

## `activities`

|**column name**           |**data type** |**details** |
|-----------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `user_id`         | integer   | not null, foreign key |
| `route_id`        | integer   | foreign key           |
| `type`            | string    | not null              |
| `elevation_total` | integer   | not null              |
| `distance_total`  | float     | not null              |
| `end_time`        | datetime  | not null              |
| `start_time`      | datetime  | not null              |
| `name`            | string    | not null              |
| `description`     | text      |                       |

* `user_id` references `users`
* `route_id` references `routes`
* index on `[user_id, route_id]`

## `waypoints`

|**column name**           |**data type** |**details** |
|-----------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `route_id`        | integer   | not null, foreign key |
| `order`           | integer   | not null              |
| `lat`             | string    | not null              |
| `long`            | string    | not null              |

* `route_id` references `routes`
* index on `[user_id` and `route_id]`

## `user_follows`

|**column name**           |**data type** |**details** |
|--------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `user_id`      | integer   | not null, indexed, foreign_key |
| `follower_id`  | integer   | not null, indexed, foreign_key |

* `user_id` references `users`
* `follower_id` references `users`
* index on `[user_id` and `follower_id]`

