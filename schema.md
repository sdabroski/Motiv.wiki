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

## Workouts

| Workouts        | Data Type | Details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| user_id         | integer   | not null, foreign key |
| type            | string    | not null              |
| elevation_total | integer   | not null              |
| start_time      | datetime  | not null              |
| end_time        | datetime  | not null              |
| total_distance  | float     | not null              |
| name            | string    | not null              |
| description     | text      |                       |

## Waypoints

| Waypoints    | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| workout_id   | integer   | not null, indexed, foreign_key |
| latitude     | string    | not null                       |
| longitude    | string    | not null                       |
| when_created | datetime  | not null                       |

## User-follows

| User Follows | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| user_id      | integer   | not null, indexed, foreign_key |
| follower_id  | integer   | not null, indexed, foreign_key |

## Workout photos

| workout photos |         |                                |
|----------------|---------|--------------------------------|
| id             | integer | not null, primary key          |
| workout_id     | integer | not null, indexed, foreign_key |
| url            | string  | not null                       |


## Profile photos

| profile photos |         |                                |
|----------------|---------|--------------------------------|
| id             | integer | not null, primary key          |
| user_id        | integer | not null, indexed, foreign_key |
| url            | string  | not null                       |

