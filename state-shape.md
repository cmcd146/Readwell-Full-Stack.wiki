## State Shape

```js
{
entities: {
  users: {
    1: {
      id: 1,
      username: 'cmcd146',
      email: 'cmcd146@yahoo.com'
      }
  },
  books: {
    1: {
      id: 1,
      title: 'book title',
      isbn : 12383942844,
      genre : 'horror',
      authorId: 3,
    }
  },
  authors: {
    1: {
      id: 1,
      fname: 'john',
      lname: 'updike',
      birthdate: 'nov 10, 1933',
      origin: 'New York City, New York'
     }
  }
  reviews: {
    1: {
      id: 1,
      title: 'john',
      body: 'What a wonderful book.',
      score: 5,
      bookId: 2
     }
  }
  bookshelves: {
    1: {
      id: 1,
      name: 'read',
     }
  }
  books-bookshelves: {
    1: {
      id: 1,
      bookId: 1,
      bookshelfId: 2
     }
  }
  books-authors: {
    1: {
      id: 1,
      bookId: 1,
      authorId: 2
     }
  }
  users-books: {
    1: {
      id: 1,
      bookId: 1,
      userId: 2
     }
  }
  users-bookshelves: {
    1: {
      id: 1,
      bookshelfId: 1,
      userId: 2
     }
  }
}
 ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 25 }
}
```
