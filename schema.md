Schema
## `Users`

| **column name**           | **Data Type** | **Details**                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| firstname       | string    | not null, indexed         |
| lastname        | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| birthday        | date      |                           |
| gender          | string    |                           |
| country         | string    |                           |
| city            | string    |                           |
| weight          | integer   |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## Routes

| **column name**           | **Data Type** | **Details**   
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

| **column name**           | **Data Type** | **Details**   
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

| **column name**           | **Data Type** | **Details**   
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| route_id        | integer   | not null, foreign key |
| order           | integer   | not null              |
| lat             | string    | not null              |
| long            | string    | not null              |

## User-follows

| **column name**           | **Data Type** | **Details**   
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| user_id      | integer   | not null, indexed, foreign_key |
| follower_id  | integer   | not null, indexed, foreign_key |

## Photos

| **column name**           | **Data Type** | **Details**   
|------------|---------|--------------------------------|
| id         | integer | not null, primary key          |
| type       | string  | not null                       |
| activity_id| integer | indexed, foreign_key           |
| user_id    | integer | not null, indexed, foreign_key |
| img_url    | string  | not null                       |
