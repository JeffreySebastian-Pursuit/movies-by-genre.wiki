# PSQL Database Schema

***

### users
| Column Name | DataType | Constraints |
|-------------|----------|-------------|
| id          | INT      | PRIMARY KEY |
| display_name| TEXT     | NOT NUL     |
| photo_url| TEXT | NOT NULL|

### movies
| Column Name | DataType | Constraints |
|-------------|----------|-------------|
| id          | INT      | PRIMARY KEY |
| genre | TEXT     | NOT NUL     |
| title | TEXT | NOT NULL|
| thumbnail | TEXT | NOT NULL|
| year | INT | NOT NULL|
| synopsis | TEXT | NOT NULL |
| duration | NUMERIC | NOT NULL |
| favorite | INT | |
| users_id | INT | f_key: ref (users.id) |


### comments
| Column Name | DataType | Constraints |
|-------------|----------|-------------|
| id          | INT      | PRIMARY KEY |
| comment | TEXT     |    |
| users_id| INT | f_key: ref (users.id) |
| movies_id | INT | f_key: ref (movies.id)|

