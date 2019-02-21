# Database Schema


## **`users`**

| column name         | data type | details                   |   
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null                  |   
| `email`           | string    | not null, indexed, unique |   
| `password_digest` | string    | not null                  |   
| `session_token`   | string    | not null, indexed, unique |   

+ index on `email, unique: true`
+ index on `session_token, unique: true`


## **`movies`**

| column name      | data type | details                   |   
|-------------|-----------|---------------------------|
|  `id`        | integer   | not null                  |   
| `title`      | string    | not null, indexed, unique |   
| `description`| text      | not null                  |   
| `year`       | integer   | not null                  |   
| `genre`      | string    | not null                  |      

+ index on `title, unique: true`


## **`profiles`**

| column name    | data type | details                        |  
|------------|-----------|--------------------------------|
| `id`         | integer   | not null                       |   
| `username`   | string    | not null                       |   
| `user_id`    | integer   | not null, foreign key, indexed, unique |   

+ `user_id` references `users`
+ index on `user_id, unique: true`


## **`lists`**

| column name | data type | details                   | 
|-------------|-----------|---------------------------|
| `id`          | integer   | not null                  |  
| `profile_id`  | integer   | not null, foreign key, indexed, unique |   

+ `profile_id` references `profiles`
+ index on `profile_id, unique: true`


## **`list_items`**
### (joins-table)

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null                  |
| list_id     | integer   | not null, foreign key, indexed, unique |
| movie_id    | integer   | not null, foreign key, indexed, unique |

+ `list_id` references `lists`
+ `movie_id` references `movies`
+ index on `list_id, unique: true`
+ index on `movie_id, unique: true`
