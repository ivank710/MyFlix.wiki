# Backend Routes

## HTML
* `GET / StaticPagesController#root` - root page view

## API Endpoints

### Users
* `POST /users` - Sign up

### Session
* `POST /session` - Sign in
* `DELETE /session` - Sign out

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
