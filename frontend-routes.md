# Frontend Routes and Components

Our components are organized like so:
* `Root`
  * `App`
    * `Navbar`
    * (main components here)
    * `Footer`

The following routes will determine which main components are rendered.
* `/` 
  * `Splash`
* `/login` (redirect to `/user/:userId` if logged in)
  * `SessionForm`
* `/signup` (redirect to `/user/:userId` if logged in)
  * `NewUserForm`
* `/user/:userId`
  * `ProfileComponent`
  * `ProfileBookshelfIndex`
    * `ProfileBookshelfIndexItem`
  * `CurrReadComponent`
* `/book/:bookId`
  * `BookComponent`
  * `ReviewIndex`
    * `ReviewIndexItem`
  * `AddReviewForm`
* `/book/new`
  * `AddBookForm`
* `/bookshelves`
  * `BookshelfIndex`
    * `BookshelfIndexItem`
      * `BookPictureIndex`
        * `BookPictureIndexItem`