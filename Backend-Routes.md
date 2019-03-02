# Backend Routes

## HTML
* `GET / StaticPagesController#root` - root page view

## API Endpoints

### Users
* `POST /api/users` - Sign up

### Session
* `POST /api/session` - Sign in
* `DELETE /api/session` - Sign out

### Movies
* `GET /api/movies` - Index
* `GET /api/movies/:id` - Show

### Profiles
* `GET /api/profiles` - Index
* `GET /api/profiles/:id` - Show
* `PATCH /api/profiles/:id` - Update

### Lists
* `GET /api/lists/:id` - Show

### Genres
* `GET /api/genres` - Index
* `GET /api/genres/:id` - Show
