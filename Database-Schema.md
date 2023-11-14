
## Database Schema

## `users`

| **column name**       | **data type** | **details**                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many :listings`
+ `has_many :bookings`
  
## `listings`
| **column name**       | **data type** | **details**                   |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `title`              | string    | not null                       |
| `description`        | string    | not null                       |
| `owner_id`           | integer   | not null, indexed, foreign key |
| `price`              | float     | not null                       |
| `capacity`           | float     | not null                       |
| `beds`               | float     | not null                       |
| `bath `              | float     | not null                       |
| `lat`                | float     | not null                       |
| `lng`                | float     | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `owner_id` references `users`
+ index on `[:owner_id, :title], unique: true`
+ `belongs_to :owner`
  
## `bookings`
| **column name**       | **data type** | **details**                   |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `owner_id`        | bigint    | not null, indexed, foreign key |
| `guest_id`        | integer   | not null, indexed, foreign key |    
| `price`           | float     | not null                       |
| `check_in_date`   | datetime  | not null                       |
| `check_out_date`  | datetime  | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `owner_id` references `users`  
+ index on `[:owner_id, :guest_id], unique: true`
+ `belongs_to :guest`
+ `belongs_to :listing`

## `reviews`
| **column name**       | **data type** | **details**                   |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `owner_id`        | bigint    | not null, indexed, foreign key |
| `description`     | datetime  | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `owner_id` references `users`  
+ `belongs_to :owner`
+ `belongs_to :listing`
