Schema
## Users

| Users           | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| Password Digest | string    | not null                  |
| Session Token   | string    | not null, indexed, unique |
| Firstname       | string    | not null, indexed         |
| Lastname        | string    | not null, indexed         |
| Email           | string    | not null, indexed, unique |
| Birthday        | date      |                           |
| Gender          | string    |                           |
| Country         | string    |                           |
| City            | string    |                           |
| Weight          | integer   |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


## Routes

| Routes          | Data Type | Details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| user_id         | integer   | not null, foreign key |
| type            | string    | not null              |
| elevation_total | integer   | not null              |
| distance_total  | float     | not null              |
| estimated_time  | integer(seconds)  | not null      |
| name            | string    | not null              |
| description     | text      |                       |

## Activities

| Activities        | Data Type | Details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| user_id         | integer   | not null, foreign key |
| route_id        | integer   | not null, foreign key |
| type            | string    | not null              |
| elevation_total | integer   | not null              |
| distance_total  | float     | not null              |
| end_time        | datetime  | not null              |
| start_time      | datetime  | not null              |
| name            | string    | not null              |
| description     | text      |                       |

## Waypoints

| Waypoints       | Data Type | Details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| route_id        | integer   | not null, foreign key |
| order           | integer   | not null              |
| lat             | string    | not null              |
| long            | string    | not null              |

## User-follows

| User Follows | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| user_id      | integer   | not null, indexed, foreign_key |
| follower_id  | integer   | not null, indexed, foreign_key |

## Photos

| photos     |         |                                |
|------------|---------|--------------------------------|
| id         | integer | not null, primary key          |
| type       | string  | not null                       |
| workout_id | integer | not null, indexed, foreign_key |
| user_id    | integer | not null, indexed, foreign_key |
| url        | string  | not null                       |
