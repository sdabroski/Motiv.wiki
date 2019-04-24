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



