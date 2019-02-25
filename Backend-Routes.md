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
* `GET /api/movies` - all movies
* `GET /movies/:id` - specific movie

### Profiles
* `GET /api/profiles` - all profiles of an user
* `GET /profiles/:id` - specific profile
* `PATCH /profiles/:id` - specific profile to update

### Lists
* `GET /lists/:id` - specific list

### Genres
* `GET /api/genres` - all genres
* `GET /genres/:id` - specific genre
