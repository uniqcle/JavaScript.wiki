```js
const promise = new Promise((res, rej) => {
    // throw new Error('some error'); // код отлавливает catch и не будет выполнен
    setTimeout(() => {
        if(true) {
            res('promise OK')
        } else {
            rej('promise failed')
        }
    }, 2000); 
}); 

promise
    .then( data => console.log(data) )    // При успешном выполнении промиса
    .catch( error => console.log(error)); // В случае ошибки
```

<details>
<summary>fetch()</summary>

```js
fetch('https://jsonplaceholder.typicode.com/posts/')
    .then( res => res.json() )         // Получаем ответ от нашего сервиса и применяем метод json
    .then( data => console.log(data) ) // Получен. данные выводим в консаоль
    .catch( () => console.log('some error') ); // Если сервис вернет ошибку - отловим в catch
```

</details>
