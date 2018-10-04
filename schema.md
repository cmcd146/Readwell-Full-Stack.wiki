## Database Schema

`users`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed |
| `username` | string | indexed |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |



`books`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `title` | string | not null, indexed |
| `isbn` | integer | not null, indexed, unique |
| `genre` | string | indexed |
| `year` | integer | not null, indexed |


`authors`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `fname` | string | indexed |
| `lname` | string | not null, indexed |
| `birthdate` | date | |
| `origin` | string| |
| `description` | text |  |

`reviews`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `title` | string | not null, indexed |
| `body` | text | not null |
| `score` | integer | indexed |
| `book_id` | integer | not null, indexed, foreign key |

`bookshelves`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |

`books-bookshelves`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `book_id` | integer | not null, foreign key |
| `bookshelf_id` | integer | not null, foreign key |

`users-bookshelves`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key |
| `bookshelf_id` | integer | not null, foreign key |


`books-authors`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `book_id` | integer | not null, foreign key |
| `author_id` | integer | not null, foreign key |

`books-users`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key |
| `books_id` | integer | not null, foreign key |
| `read_status` | string | not null, indexed |
