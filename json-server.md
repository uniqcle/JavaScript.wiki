```js
npm i -g json-server                                  // Установка json-server глобально в систему
```

> ```data.json```

```js
{
    "posts" : [
        {
            "title": "My First Blog",
            "body": "Lorem ipsum dolor sit amet consectetur adipisicing elit. Rem fuga nisi cum earum odio assumenda provident laborum quisquam ipsum, eaque accusantium maiores incidunt atque porro dicta dolores ad soluta modi?",
            "author": "John Doe",
            "id": 1
        },
        {
            "title": "Second Post",
            "body": "Lorem ipsum dolor sit amet consectetur adipisicing elit. Rem fuga nisi cum earum odio assumenda provident laborum quisquam ipsum, eaque accusantium maiores incidunt atque porro dicta dolores ad soluta modi?",
            "author": "Mary Jane",
            "id": 2
        },
        {
            "title": "Third Post",
            "body": "Lorem ipsum dolor sit amet consectetur adipisicing elit. Rem fuga nisi cum earum odio assumenda provident laborum quisquam ipsum, eaque accusantium maiores incidunt atque porro dicta dolores ad soluta modi?",
            "author": "Tom Soyer",
            "id": 3
        }
    ]
}
```

```js
npx json-server --watch data/data.json --port 8000   // Запуск json-server
```