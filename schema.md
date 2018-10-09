## Database Schema

### `users`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `name` | string | indexed |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
* index on `session_token, unique: true`
* index on `email, unique: true`
* index on `name`


### `books`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `title` | string | not null, indexed |
| `author` | string | not null, indexed |
| `isbn` | integer | not null, indexed, unique |
| `genre` | string | indexed |
| `year` | integer | not null, indexed |
* index on `title`
* index on `author`
* index on `isbn, unique: true`
* index on `genre`
* index on `year`

### `reviews`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `body` | text | not null |
| `score` | integer | indexed |
| `author_id` | integer | not null, indexed, foreign key |
| `book_id` | integer | not null, indexed, foreign key |
* `book_id` references `id` in `books` table
* `author_id` references `id` in `users` table
* index on `score`
* index on `[author_id, book_id], unique: true`
* index on `book_id`


### `bookshelves`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |
| `creator_id` | integer | not null, indexed, foreign key |
* `creator_id` references `id` in `users` table
* index on `[name, creator_id], unique: true`
* index on `creator_id`


### `shelvings`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `book_id` | integer | not null, foreign key |
| `bookshelf_id` | integer | not null, foreign key |
* `book_id` references `id` in `books` table
* `bookshelf_id` references `id` in `bookshelves` table
* index on `[bookshelf_id, book_id], unique: true`
* index on `book_id`


### `books_users`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key |
| `book_id` | integer | not null, foreign key |
| `read_status` | string | not null, indexed |
* `user_id` references `id` in `users` table
* `book_id` references `id` in `books` table
* index on `[user_id, book_id], unique: true`
* index on `book_id`
* index on `read_status`

## Bonus

### `users_bookshelves`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key |
| `bookshelf_id` | integer | not null, foreign key |
* `user_id` references `id` in `users` table
* `bookshelf_id` references `id` in `bookshelves` table
* index on `[user_id, bookshelf_id], unique: true`
* index on `bookshelf_id`