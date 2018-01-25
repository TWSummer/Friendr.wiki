# FriendFinder Routes

## Frontend Routes
+ `/login`
+ `/signup`
+ `/friends` - Search friends
+ `/users/:userName` - user profile
+ `/questions/` - Answer match questions
+ `/messages/new` - create a message
+ `/messages/:messageId` - View a message

---
## API Endpoints

### `users`
+ `GET /api/users` - returns the user information for the User Search feature
+ `GET /api/users/:username` - returns details on an individual user
+ `POST /api/users` - sign up

### `chirps`
+ `GET /api/chirps` - returns relevant chirps (filtered by `data`/`params`)
+ `GET /api/chirps/:id` - returns chirp
+ `POST /api/chirps` - creates a chirp
+ `PATCH /api/chirps/:id` - edit a chirp
+ `DELETE /api/chirps/:id` - remove a chirp

### `likes`
+ `POST /api/likes` - like a chirp
+ `DELETE /api/likes` - unlike a chirp