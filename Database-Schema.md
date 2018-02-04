# users

column name | data type | details
---|---|----
id | integer | not null, primary key
username | string | not null, indexed, unique
password_digest | string | not null
session_token | string | not null, indexed, unique
demo | boolean | 
created_at | datetime | not null
updated_at | datetime | not null

# profiles

column name | data type | details
---|---|----
id | integer | not null, primary key
user_id | integer | not null, indexed, unique
name | string | not null
birthdate | date | not null
gender | string | not null
latitude | double | 
longitude | double | 
about_me | text | 
looking_for | text | 
created_at | datetime | not null
updated_at | datetime | not null
primary_img_url | string | not null

# search_queries

column name | data type | details
---|---|----
id | integer | not null, primary key
user_id | integer | not null, indexed, unique
min_age | integer | 
max_age | integer |
max_distance | integer | 
active_within | integer | number of days
created_at | datetime | not null
updated_at | datetime | not null

# questions 

column name | data type | details
---|---|----
id | integer | not null, primary key
question | text | not null
created_at | datetime | not null
updated_at | datetime | not null

# question_options

column name | data type | details
---|---|----
id | integer | not null, primary key
question_id | integer | not null, indexed
body | text | not null
created_at | datetime | not null
updated_at | datetime | not null

# question_answers 

column name | data type | details
---|---|----
id | integer | not null, primary key
question_id | integer | not null, indexed
user_id | integer | not null, indexed
question_option_id | integer | not null, indexed
importance | integer | not null, indexed
created_at | datetime | not null
updated_at | datetime | not null

# question_friend_answers

column name | data type | details
---|---|----
id | integer | not null, primary key
question_answer_id | integer | not null, indexed
question_option_id | integer| not null, indexed
created_at | datetime | not null
updated_at | datetime | not null

# profile_images

column name | data type | details
---|---|----
id | integer | not null, primary key
user_id | integer | not null, indexed
image_url | string | not null
created_at | datetime | not null
updated_at | datetime | not null

# messages

column name | data type | details
---|---|----
id | integer | not null, primary key
sender_id | integer | not null, indexed
recipient_id | integer | not null, indexed
body | text | not null
created_at | datetime | not null
updated_at | datetime | not null