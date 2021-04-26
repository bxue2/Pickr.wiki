## **Database Schema**

***
## **The Main tables**
***
### **User**
| Column name     | Data type | Details                                |
|-----------------|-----------|----------------------------------------|
| id              | int   | not null, primary key, auto-increment  |
| username      | string    | not null, unique                               |
| email           | string    | not null, unique                       |
| hashedPassword | string    | not null                               |
| createdAt      | datetime  | not null                               |
| updatedAt      | datetime  | not null                               |

***
### **Albums**
| Column Name | Data Type | Details                     |
|-------------|-----------|-----------------------------|
| id          | int       | primary key, auto-increment |
| name        | varchar   | not null          |
| description | string    |                   |
| user_id     | int      | not null, foreign key                  |
| createdAt  | timestamp | not null                    |
| updatedAt  | timestamp | not null                    |
* `user_id` references `User table`
***
### Pictures
***
| column name | data type | details                               |
|-------------|-----------|---------------------------------------|
| id          | int   | not null, primary key, auto-increment |
| name        | varchar    | not null                              |
| description | string    |                                       |
| image_url   | string    | not null                      |
| user_id    | int         | not null, foreign key                 |
| createdAt  | datetime  | not null                              |
| updatedAt  | datetime  | not null                              |
* `user_id` references `user table`

### Tags
***
| column name | data type | details                               |
|-------------|-----------|---------------------------------------|
| id          | int   | not null, primary key, auto-increment |
| name        | varchar    | not null, unique                     |
***
### Comments
***
| column name | data type | details                               |
|-------------|-----------|---------------------------------------|
| id          | int   | not null, primary key, auto-increment |
| comment        | string    | not null                           |
| picture_id   | int    | not null, foreign key                      |
| user_id    | int         | not null, foreign key                 |
| createdAt  | datetime  | not null                              |
| updatedAt  | datetime  | not null                              |
* `user_id` references `user table`
* `picture_id` references `pictures table`
***
## **Join Tables**
***
### Picture Tags
***
| column name | data type | details                               |
|-------------|-----------|---------------------------------------|
| id   | int   | not null, primary key, auto-increment             |
| picture_id   | int   | not null, foreign_key                    |
| tag_id       | int   | not null, foreign_key                    |
* `picture_id` references `Pictures table`
* `tag_id` references `Tags table`

### Album Pictures
***
| column name | data type | details                               |
|-------------|-----------|---------------------------------------|
| id   | int   | not null, primary key, auto-increment             |
| album_id    | int   | not null, foreign_key                    |
| picture_id   | int   | not null, foreign_key                    |
| picture_order   | int   | not null                   |
* `album_id` references `Albums table`
* `picture_id` references `Pictures table`


***
## **Bonus Tables**
***
### Follows
***
| column name | data type | details                               |
|-------------|-----------|---------------------------------------|
| id   | int   | not null, primary key, auto-increment             |
| follower_id   | int   | not null, foreign_key                    |
| following_id  | int   | not null, foreign_key                    |
* `follower_id` and `following_id` reference `Users table`
***
### Favorites
***
| column name | data type | details                               |
|-------------|-----------|---------------------------------------|
| id   | int   | not null, primary key, auto-increment             |
| user_id   | int   | not null, foreign_key                    |
| picture_id  | int   | not null, foreign_key                    |
* `user_id` references `Users table`
* `picture_id` references `Pictures table`
***
### Sounds
***
| column name | data type | details                               |
|-------------|-----------|---------------------------------------|
| id   | int   | not null, primary key, auto-increment             |
| sound_url  | string   | not null                   |
| user_id  | int   | not null, foreign_key                    |
***
### Sound Picture Join table
***
| column name | data type | details                               |
|-------------|-----------|---------------------------------------|
| id   | int   | not null, primary key, auto-increment             |
| sound_id   | int   | not null, foreign_key                    |
| picture_id  | int   | not null, foreign_key                    |