# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

`users`
* `GET /api/users/:userId` - returns user information for current user as well as relevant joins table information
* `POST /api/users` - sign up

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`books`
* `GET /api/books` - return information from books table (filtered depending on situation)
* `GET /api/books/:id` - returns book as well as associated author and review information
* `POST /api/books` - create book

`reviews`
* `POST /api/books/:id/reviews` - add review to associated book

`bookshelves`
* `GET /api/bookshelves` - returns relevant bookshelf info (depending on whether a user is signed on or not), as well as corresponding joins table information
* `POST /api/bookshelves` - create bookshelf

`bookshelves-users`
* `POST /api/bookshelves-users` - add user-bookshelf info to joins table to allow user to follow bookshelf

`books-users`
* `POST /api/books-users` - add user-book info to joins table to allow user to add book and book read status to profile

`books-bookshelves`
* `POST /api/books-bookshelves` - add books-bookshelf info to joins table to allow user to add books to their bookshelves

