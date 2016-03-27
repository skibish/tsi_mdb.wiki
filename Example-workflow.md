# Example workflow

We search for sessions in some period: ```/api/session?from=2016-01-01&to=2016-12-30```

We've got following response back:
```json
  {
    "_id": "56f79f836cba1726002b4157",
    "seats": {
      "1:1": true,
      "1:2": true,
      "1:3": true
    },
    "dt_finish": "2016-09-19T19:27:06.087Z",
    "dt_start": "2016-09-19T17:43:06.087Z",
    "movie_id": "56f79f836cba1726002b4154",
    "auditorium_id": "56f79f836cba1726002b4155",
    "dt_updated": "1999-01-01T00:00:00.000Z",
    "dt_created": "2016-03-27T08:53:22.987Z"
  },
  {
    "_id": "56f79f836cba1726002b415b",
    "seats": {
      "1:1": true,
      "1:2": true,
      "1:3": true,
      "1:4": true
    },
    "dt_finish": "2016-03-04T03:12:25.625Z",
    "dt_start": "2016-03-04T02:12:25.625Z",
    "movie_id": "56f79f836cba1726002b4158",
    "auditorium_id": "56f79f836cba1726002b4159",
    "dt_updated": "1999-01-01T00:00:00.000Z",
    "dt_created": "2016-03-27T08:53:22.987Z"
  },
  {
    "_id": "56f79f836cba1726002b415f",
    "seats": {
      "1:1": true,
      "1:2": true,
      "1:3": true
    },
    "dt_finish": "2016-07-09T22:48:05.781Z",
    "dt_start": "2016-07-09T21:59:05.781Z",
    "movie_id": "56f79f836cba1726002b415c",
    "auditorium_id": "56f79f836cba1726002b415d",
    "dt_updated": "1999-01-01T00:00:00.000Z",
    "dt_created": "2016-03-27T08:53:22.987Z"
  }
```

Selecting session with id ```56f79f836cba1726002b4157```

Let's try to do payment!

**POST /api/payment**

```json
{
  "user_id": "56f79fb115b6651d008552e2",
  "sessions": [{"session_id": "56f79f836cba1726002b4157", "seats": ["2:3", "2:1"]}],
  "payment": {
      "type": "cc",
      "cc": "123*123",
      "price_type": "deleniti"
  }
}
```

Response:

```json
{
  "message": "User not correct"
}
```

We do not have any user yet. Let's create it!

**POST /api/user**

```json
{
  "discount": 0.1,
  "name": "John Kovalsky",
  "type": "registered"
}
```

Response:

```json
{
  "message": "User created!",
  "id": "56f79fb115b6651d008552e5"
}
```

Ok, now lets, try to buy tickets again!

**POST /api/payment**

```json
{
  "user_id": "56f79fb115b6651d008552e2",
  "sessions": [{"session_id": "56f79f836cba1726002b4157", "seats": ["2:3", "2:1"]}],
  "payment": {
      "type": "cc",
      "cc": "123*123",
      "price_type": "deleniti"
  }
}
```

Response:

```json
{
  "message": "Following seats are taken",
  "data": [
    {
      "session_id": "56f79f836cba1726002b4157",
      "seat": "2:3"
    },
    {
      "session_id": "56f79f836cba1726002b4157",
      "seat": "2:1"
    }
  ]
}
```

Oh no, somebody already bought tickets for these places! Let's try another one.

**POST /api/payment**

```json
{
  "user_id": "56f79fb115b6651d008552e2",
  "sessions": [{"session_id": "56f79f836cba1726002b4157", "seats": ["10:3", "10:2"]}],
  "payment": {
      "type": "cc",
      "cc": "123*123",
      "price_type": "deleniti"
  }
}
```

Response:

```json
{
  "message": "Payment done!",
  "id": "56f7a6a615b6651d008552ed"
}
```

Yay! We have bought tickets!

Let's print them:

**GET /api/payment/56f7a6a615b6651d008552ed/print**

Response:

```json
{
  "total": 16.2,
  "tickets": [
    {
      "movie": "eaque id optio",
      "start": "2016-09-19T17:43:06.087Z",
      "auditorium": "labore officia officiis",
      "seat": "10:3"
    },
    {
      "movie": "eaque id optio",
      "start": "2016-09-19T17:43:06.087Z",
      "auditorium": "labore officia officiis",
      "seat": "10:2"
    }
  ]
}
```

Good. Let's see what prices we have.

**GET /api/price**

Response:

```json
[
  {
    "_id": "56f79f836cba1726002b42e4",
    "description": "Fugit quo illum ducimus nihil nihil nobis cupiditate eum. Vel velit soluta id et unde. Nesciunt nisi dolor deserunt enim aperiam.",
    "type": "deleniti",
    "amount": 9,
    "dt_updated": "1999-01-01T00:00:00.000Z",
    "dt_created": "2016-03-27T08:53:22.998Z"
  },
  {
    "_id": "56f79f836cba1726002b42e5",
    "description": "Similique eum dolores sunt dolores. Quo illo tempore laborum dolorem dolorem nisi. Aut dolores velit reprehenderit. Id delectus delectus. Eos suscipit sit est molestiae ut et voluptate quis. Voluptatem deleniti id consequatur maiores ullam facere ut minus laborum.",
    "type": "cumque",
    "amount": 9,
    "dt_updated": "1999-01-01T00:00:00.000Z",
    "dt_created": "2016-03-27T08:53:22.998Z"
  },
  {
    "_id": "56f79f836cba1726002b42e6",
    "description": "Et eaque at quia quia quis repellendus. Hic sed adipisci. Impedit est iure in eos. Nobis molestiae quasi voluptas ad. Quae numquam aperiam dolore iste quam perferendis.",
    "type": "enim",
    "amount": 9,
    "dt_updated": "1999-01-01T00:00:00.000Z",
    "dt_created": "2016-03-27T08:53:22.998Z"
  }
]
```

Ok. Let's create price with type `deleniti`.

**POST /api/price**

```json
{
  "type": "deleniti",
  "amount": 9,
  "description": "asdsdsdsd"
}
```

Response:

```json
{
  "code": 11000,
  "index": 0,
  "errmsg": "E11000 duplicate key error collection: cinema.prices index: type_1 dup key: { : \"deleniti\" }",
  "op": {
    "description": "asdsdsdsd",
    "amount": 9,
    "type": "deleniti",
    "_id": "56f7a80e15b6651d008552f0",
    "dt_updated": "1999-01-01T00:00:00.000Z",
    "dt_created": "2016-03-27T08:51:27.263Z",
    "is_deleted": false,
    "__v": 0
  }
}
```

We have here mongoDB error. Types must be unique in `price` collection.