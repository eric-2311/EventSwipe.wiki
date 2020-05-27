## Users
| column name | data type | description |
|---------|--------------|----------------|
| id | integer | not null, indexed, unique, primary key |
| first_name | string | not null |
| last_name | string | not null |
| email | string | not null, indexed, unique |
| password_digest | string | not null, unique |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |


## Events
| column name | data type | description |
|---------|-----------|-------------|
| id | integer | not null, indexed, unique, primary key | 
| host_id | integer |not null, indexed, unique, foreign key |
| title | string | not null, unique |
| description | string | not null |
| price | float | not null |
| location | string | not null |
| start_date | datetime | not null |
| end_date | datetime | not null |
| created_at | datetime | not null |
|updated_at | datetime | not null |


## Registration 
| column_name | data type | description |
|--------------|-----------|------------|
| id | integer | not null, indexed, unique, primary key |
| user_id | integer | not null, indexed, unique, foreign key |
| event_id | integer | not null, indexed, unique, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |


## Bookmarks
| column name | data type | description |
|-------------|-------------|---------------|
| id | integer | not null, indexed, unique, primary key |
| user_id | integer | not null, indexed, unique, foreign key |
| event_id | integer | not null, indexed, unique, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |