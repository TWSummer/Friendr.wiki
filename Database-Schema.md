# users

column name | data type | details
---|---|----
id | integer | not null, primary key
username | string | not null, indexed, unique
password_digest | string | not null
session_token | string | not null, indexed, unique

# profiles

column name | data type | details
---|---|----
id | integer | not null, primary key
user_id | integer | not null, indexed, unique
birthdate | date | 
gender | string | 
latitude | double | 
longitude | double | 
about_me | text | 
looking_for | text | 


# search_queries

column name | data type | details
---|---|----
id | integer | not null, primary key
user_id | integer | not null, indexed, unique
min_age | integer | 
max_age | integer |
max_distance | integer | 
active_within | integer | number of days


email	string	not null, indexed, unique
img_url	string	not null

created_at	datetime	not null
updated_at	datetime	not null
chirps
column name	data type	details
id	integer	not null, primary key
body	string	not null
author_id	integer	not null, indexed, foreign key
created_at	datetime	not null
updated_at	datetime	not null
author_id references users
likes
column name	data type	details
id	integer	not null, primary key
user_id	integer	not null, indexed, foreign key
chirp_id	integer	not null, indexed, foreign key
created_at	datetime	not null
updated_at	datetime	not null
user_id references users
chirp_id references chirps
index on [:chirp_id, :user_id], unique: true
