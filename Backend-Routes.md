# Backend Routes

## HTML
* `GET / StaticPagesController#root` - root page view

## API Endpoints

### Users
* `POST /users` - sign up

### Session
* `POST /session` - sign in
* `DELETE /session` - sign out

### Movies
* `GET /api/movies` - Index
* `GET /movies/:id` - Show

### Profiles
* `GET /api/profiles` - Index
* `GET /profiles/:id` - Show
* `PATCH /profiles/:id` - Update

### Lists
* `GET /lists/:id` - Show

### Genres
* `GET /api/genres` - Index
* `GET /genres/:id` - Show
