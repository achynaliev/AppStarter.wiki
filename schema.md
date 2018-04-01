# users table

| col_name      | data_type     | details                  |
| ------------- |:-------------:| --------                 |
| id            | integer       | not null, primary-key    |
| username      | string        | not null ,unique, indexed|
| email         | string        | not null, unique, indexed|
| password_digest | string      | not null |
| image_url | string      |  |
| session_token | string        | not null, unique         |
| created_at | datetime      |   not null               |
| updated_at | datetime      |   not null               |

# projects table

| col_name      | data_type     | details                  |
| ------------- |:-------------:| --------                 |
| id            | integer       | not null, primary_key    |
| title      | string        | not null |
| short_description  | text        | not null|
| full_description | string      | not null |
| funding_goal | integer        | not null         |
| funding_end_date  | datetime        | not null|
| total_funded | integer        |         |
| category | string      | not null |
| image_url | string        |          |
| video_url | string        |         |
| user_id | integer        | not null, foreign_key         |
| created_at | datetime      |   not null               |
| updated_at | datetime      |   not null               |

# backings table

| col_name      | data_type     | details                  |
| ------------- |:-------------:| --------                 |
| id            | integer       | not null, primary_key    |
| user_id      | integer        | not null, foreign_key |
| project_id  | integer        | not null, foreign_key|
| reward_id | integer      | not null, foreign_key|

# rewards table

| col_name      | data_type     | details                  |
| ------------- |:-------------:| --------                 |
| id            | integer       | not null, primary_key    |
| amount      | integer        | not null |
| description  | string        | not null|
| title | string      | not null |
| project_id | integer        | not null, foreign_key      |

# readings table

| col_name      | data_type     | details                  |
| ------------- |:-------------:| --------                 |
| id            | integer       | not null, primary_key    |
| image_url      | string        | not null |
| link_url  | string        | not null|
| category  | string        | not null|

# recommendations table

| col_name      | data_type     | details                  |
| ------------- |:-------------:| --------                 |
| id            | integer       | not null, primary_key    |
| user_id      | integer        | not null, foreign_key |
| category_id  | integer        | not null, foreign_key|

# category table

| col_name      | data_type     | details                  |
| ------------- |:-------------:| --------                 |
| id            | integer       | not null, primary_key    |
| name      | string        | not null, unique |

## User associations

### has_many projects
### has_many backings
### has_many rewards through backings
### has_many recommendation

## Project associations

### belongs_to user
### has_many backings
### has_many rewards
### has_many backers through backings

## Backings associations

### belongs_to user
### belongs_to rewards
### has_one project through rewards

## Rewards associations

### belongs_to project
