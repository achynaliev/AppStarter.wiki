# users table

| col_name      | data_type     | details                  |
| ------------- |:-------------:| --------                 |
| id            | integer       | not null, primary-key    |
| username      | string        | not null ,unique, indexed|
| email         | string        | not null, unique, indexed|
| password_digest | string      | not null |
| session_token | string        | not null, unique         |
| created_at | datetime      |   not null               |
| updated_at | datetime      |   not null               |

# projects table

| col_name      | data_type     | details                  |
| ------------- |:-------------:| --------                 |
| id            | integer       | not null, primary-key    |
| title      | string        | not null |
| short_description  | text        | not null|
| full_description | string      | not null |
| funding_amount | integer        | not null         |
| funding_end_date  | datetime        | not null|
| category | string      | not null |
| image_url | string        | not null         |
| video_url | string        | not null         |
| user_id | integer        | not null, foreing_key         |
| created_at | datetime      |   not null               |
| updated_at | datetime      |   not null               |