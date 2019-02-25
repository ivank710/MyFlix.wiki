# Backend Routes

## HTML
* `GET / StaticPagesController#root` - root page view

## API Endpoints

### Users
* `POST /api/users` - sign up

### Session
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

### Movies
* `GET /api/movies` - all movies
* `GET /api/movies/:id` - specific movie

### Profiles
* `GET /api/profiles` - all profiles of an user
* `GET /api/profiles/:id` - specific profile
* `PATCH /api/profiles/:id` - specific profile to update

### Lists
* `GET /api/lists/:id` - specific list

### Genres
* `GET /api/genres` - all genres
* `GET /api/genres/:id` - specific genre
