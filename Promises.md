> Объект ```Promise``` используется для отложенных и асинхронных вычислений.

```js
const promise = new Promise((res, rej) => {
    console.log('setTimeout started'); 
    setTimeout(()=> {
        console.log('setTimeout ended'); 
        if(true){
            res({
                status1: 'result 1'
            });
        } else {
            rej(new Error("время вышло!"));
            //rej('promise failed'); 
        }
         
    }, 2000); 
}); 

promise.
        then( 
            //(data) => console.log(data)
            //data => console.log(data)
            // function(data){
            //     console.log(data)
            // } 
            (data) => { 
                return new Promise((res, rej) => {
                    res({ status2: data['status1'] + ' result 2'}); 
            })}
         )
        .then( data => console.log(data) )    
        .catch( 
            //(error) => console.log(error) 
            // error => console.log(error)
            function(error){
                console.log(error)
            }
            )
        .finally( () => console.log('Независимо от того что что выпало then/catch'));    
```

<details>
<summary>setTimeout()</summary>

```js
console.log('Request data...'); 

// setTimeout(() => {
//     console.log('Preparing data...');
//     var backData = {
//         server: "aws", 
//         port: 234
//     }
    
//     setTimeout( ()=> {
//         backData.modified = 'test'; 
//         console.log('Recieved data...', backData); 
//     }, 2000); 
// }, 2000); 

const p = new Promise( (res, rej) => {
    setTimeout(()=>{
        console.log('Preparing data...')
        data = {
            server: "aws", 
            port: 3000
        }
        res(data); 
    }, 2000); 
}); 

p
    .then( (data) => {
        console.log(data)
        return data; 
    } )
    .then((clientData) => {
      return new Promise((res, rej) => {
          setTimeout(() => {
              console.log('Modified data...')
              clientData.modified = true; 
              res(clientData)
          }, 2000); 
      }); 
    })
    .then((clientData) => console.log(clientData))
    .catch( err => console.error('Error: ', err) );
```
 
</details>

<details>
<summary> sleep </summary>

```js
const sleep = (ms) => {
    return new Promise(resolve => {
        setTimeout(() => {
            resolve(); 
        }, ms); 
    })
}

sleep(2000).then( () => console.log('After 2 sec') );
sleep(3000).then( () => console.log( 'After 3 sec') );  
```

</details>

### ```fetch```

```js
fetch('https://jsonplaceholder.typicode.com/posts/')
    .then( res => res.json() )         // Получаем ответ от нашего сервиса и применяем метод json
    .then( data => console.log(data) ) // Получен. данные выводим в консаоль
    .catch( () => console.log('some error') ); // Если сервис вернет ошибку - отловим в catch
```

<details>
<summary> fetch with promise </summary>

```js
const delay = ms => {
    return new Promise( r => setTimeout( () => r(), ms)); 
}

const url = 'https://jsonplaceholder.typicode.com/todos/'; 

function fetchTodo(){
    console.log('Fetch todo started...')
   return delay(2000)
        .then( () => {
           return fetch(url)
         })
        .then(response => response.json()) 
}

fetchTodo()
    .then( data => { console.log('Data: ',  data )} )
    .catch( e => console.error(e) ); 
```

</details>

<details>
<summary> fetch with async/await </summary>

```js
const delay = (ms) => {
    return new Promise((res) => setTimeout(() => {
        data = 'data'; 
        res(data); 
    }, ms) ); 
}

const url = 'https://jsonplaceholder.typicode.com/todos/'; 

async function fetchAsyncTodo(){
    console.log('Fetch started...')
    try {
        await delay(2000);
        const response = await fetch(url);
        const data = await response.json(); 
        console.log('Data: ', data)
    } catch(error) {
        console.error(error)
    }
}

fetchAsyncTodo(); 
```

</details>
 
### ```Promise.all()``` / ```Promise.race()```

```js
const delay = (ms) => {
    return new Promise((res, rej) => {
        setTimeout(() => {
            res('Выполнилось за ' + ms); 
        }, ms); 
    }); 
}

// delay(2000).then((data) => console.log(data));  
// delay(4000).then((data) => console.log(data)); 

// Выполняется когда все промисы выполнятся
Promise.all([delay(2000), delay(4000) ])
    // .then( (data) => console.log(data) ); 
    .then(() => console.log('Выполнилось за 2 промиса') );

// Выполняется тогда, когда выполняется самый первый промис
Promise.race([delay(2000), delay(4000)])
    .then(data => console.log(data) );  
```
 