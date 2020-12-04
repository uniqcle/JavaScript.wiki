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