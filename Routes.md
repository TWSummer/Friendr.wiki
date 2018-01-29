# FriendFinder Routes

## Frontend Routes
+ `/login`
+ `/signup`
+ `/friends` - Search friends
+ `/users/:userName` - user profile
+ `/questions/` - Answer match questions
+ `/messages/` - View messages index
+ `/messages/:username` - View conversation with another user, reply to messages.

---
## API Endpoints

### `users`
+ `GET /api/users` - returns the user information for the User Search feature
+ `GET /api/users/:username` - returns details on an individual user
+ `PATCH /api/users/:username` - updates user profile if username matches current user's username
+ `POST /api/users` - sign up

### `messages`
+ `GET /api/messages` - returns messages the current user has received
+ `GET /api/messages/:id` - returns individual message
+ `POST /api/messages` - sends a message

### `questions`
+ `GET /api/questions` - returns the next question that the user has not answered
+ `POST /api/questions` - Adds user's answer to the question