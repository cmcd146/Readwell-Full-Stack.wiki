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
* `PATCH /api/books/:id/reviews/:reviewId` - update a review
* `DELETE /api/books/:id/reviews/:reviewId` - delete review


`bookshelves`
* `GET /api/bookshelves` - returns relevant bookshelf info (depending on whether a user is signed on or not), as well as corresponding joins table information
* `POST /api/bookshelves` - create a bookshelf
* `PATCH /api/bookshelves/:bookshelvesId` - edit a bookshelf
* `DELETE /api/bookshelves/:bookshelvesId` - remove `bookshelves` info to allow user to delete bookshelf

`books_users`
* `POST /api/booksUsers` - add user-book info to joins table to allow user to add book and book read status to profile
* `PATCH /api/booksUsers/:booksUsersId`- allow user to edit read-status
* `DELETE /api/booksUsers/:booksUsersId` - remove `books_users` info to allow user to delete book from their profile

`shelvings`
* `POST /api/booksBookshelves` - add `shelvings` info to allow user to add books to their bookshelves
* `DELETE /api/booksBookshelves/:booksBookshelvesId` - remove `shelvings` info to allow user to remove book from bookshelf

## Bonus
`users_bookshelves`
* `POST /api/bookshelvesUsers` - add user-bookshelf info to joins table to allow user to follow bookshelf
* `DELETE /api/usersBookshelves/:usersBookshelvesId` - remove `users_bookshelves` info to allow user to unfollow bookshelf