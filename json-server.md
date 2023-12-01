```https://dummyjson.com/```

```js
npm i -g json-server                                  // Установка json-server глобально в систему
```

> ```data.json```

```js
{
    "posts" : [
        {
            "title": "My First Blog",
            "body": "Lorem ipsum dolor sit amet consectetur adipisicing elit. ",
            "author": "John Doe",
            "id": 1
        },
        {
            "title": "Second Post",
            "body": "Lorem ipsum dolor sit amet consectetur adipisicing elit.",
            "author": "Mary Jane",
            "id": 2
        },
        {
            "title": "Third Post",
            "body": "Lorem ipsum dolor sit amet consectetur adipisicing elit.",
            "author": "Tom Soyer",
            "id": 3
        }
    ], 
    "users" : []
}
```

```js
npx json-server --watch src/data.json --port 8000   // Запуск json-server
json-server db.json                                 // npx json-server db.json 
```

```js
 http://localhost:8000/posts    // доступная ссылка
 http://localhost:8000/users
```

> ```glitch.com```

```
// server.js
const jsonServer = require('json-server');
const server = jsonServer.create();
const router = jsonServer.router('db.json');
const middlewares = jsonServer.defaults();
const port = 8000;

server.use(middlewares);
server.use(router);

server.listen(port);
```