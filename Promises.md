```js
const promise = new Promise((res, rej) => {
    throw new Error('some error'); 
    setTimeout(() => {
        if(true) {
            res('promise OK')
        } else {
            rej('promise failed')
        }
    }, 2000); 
}); 

promise
    .then( data => console.log(data) )
    .catch( error => console.log(error)); 
```