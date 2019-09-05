## Backend Routes

## HTML
* `GET /` `StaticPagesController`

## API Endpoints

### `users`
* `GET /api/dashboard` - returns user information 
* `GET /api/user/userId` - returns user information 
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - login
* `DELETE /api/session` - log out

### `teachers`
* `GET /api/teachers/:language` - returns a list of teachers given a language
* `GET /api/teacher/:teacherId/:language` - returns teacher's information



