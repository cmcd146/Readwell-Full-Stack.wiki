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
      author: 'author',
      isbn : 12383942844,
      genre : 'horror',
      authorId: 3,
    }
  },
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
  users-books: {
    1: {
      id: 1,
      bookId: 1,
      userId: 2,
      readStatus: 'read'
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
