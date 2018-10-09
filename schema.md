## Database Schema

### `users`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed |
| `username` | string | indexed |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |



### `books`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `title` | string | not null, indexed |
| `author` | string | not null, indexed |
| `isbn` | integer | not null, indexed, unique |
| `genre` | string | indexed |
| `year` | integer | not null, indexed |

### `reviews`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `title` | string | not null, indexed |
| `body` | text | not null |
| `score` | integer | indexed |
| `author_id` | integer | indexed, foreign |
| `book_id` | integer | not null, indexed, foreign key |

### `bookshelves`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |
| `creator_id` | integer | not null, indexed, foreign key |

### `shelvings`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `book_id` | integer | not null, foreign key |
| `bookshelf_id` | integer | not null, foreign key |

### `books_users`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key |
| `books_id` | integer | not null, foreign key |
| `read_status` | string | not null, indexed |

## Bonus

### `users_bookshelves`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key |
| `bookshelf_id` | integer | not null, foreign key |