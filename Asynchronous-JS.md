- [```promise```](https://github.com/uniqcle/JavaScript/wiki/Asynchronous-JS#promise)
- [```Promise.all()``` / ```Promise.race()```](https://github.com/uniqcle/JavaScript/wiki/Asynchronous-JS#promiseall--promiserace)
- [```fetch```](https://github.com/uniqcle/JavaScript/wiki/Asynchronous-JS#fetch)
- [```async```/```await```](https://github.com/uniqcle/JavaScript/wiki/Asynchronous-JS#asyncawait)

### Синхронный и Асинхронный код в JavaScript

> ```Асинхронная задача``` - это задача, которая не понятно когда будет выполнена. Через 1сек, через 1час или же вообще не выполнена. 

<details>
<summary>Обозначение проблемы</summary>

```js
// Есть три функции. Каждая из которых выполняет определенные действия.
// Выводит информацию в консоль.

function functionFirst() {
    console.log("functionFirst");
}

function functionSecond() {
    console.log("functionSecond");
}

function functionThird() {
    console.log("functionThird");
}

// Запустим все три функции по очереди

functionFirst();
functionSecond();
functionThird();

// В консоли увидим поочередный вывод
// functionFirst
// functionSecond
// functionThird
```

</details>


<details>
<summary>Добавим задержку</summary>

```js
function functionFirst() {
    console.log("functionFirst");
}

function functionSecond(){
    setTimeout(function(){
        console.log("functionSecond");
    }, 1000);
}

function functionThird() {
    console.log("functionThird");
}

functionFirst();
functionSecond();
functionThird();

// В консоли увидим поочередный вывод
// functionFirst
// functionThird
// functionSecond
```

</details>


<details>
<summary>Ко всем функциям</summary>

```js
function functionFirst() {
    setTimeout(function () {
        console.log("functionFirst");
    }, 1500);
}

function functionSecond() {
    setTimeout(function () {
        console.log("functionSecond");
    }, 1000);
}

function functionThird() {
    setTimeout(function () {
        console.log("functionThird");
    }, 500);
}

functionFirst();
functionSecond();
functionThird();

// В консоли увидим поочередный вывод
// functionThird
// functionSecond
// functionFirst
```

</details>


<details>
<summary>Решение задачи на callback функциях</summary>

```js
function functionFirst(callback){
    setTimeout(function(){
        console.log("functionFirst");
        callback();
    }, 1500);
}

function functionSecond(callback) {
    setTimeout(function () {
        console.log("functionSecond");
        callback();
    }, 1000);
}

function functionThird(callback) {
    setTimeout(function () {
        console.log("functionThird");
        callback();
    }, 500);
}

console.log("Start!");

functionFirst(function(){
    console.log("Text from callback function");

    functionSecond(function(){
        console.log("Text from second callback");
        
        functionThird(function(){
            console.log("Callback in Third function");
        });
    });
});

console.log("Final");

// В консоли увидим корректный требуемый  вывод
// functionFirst
// functionSecond
// functionThird
```

</details>



### ```promise```

> Объект ```Promise``` используется для отложенных и асинхронных вычислений. ```const promise = new Promise((res, rej) => {...});```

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

<details>
<summary>Загрузка картинок по очереди</summary>

```js
const url1 = "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS5IXAQ_uAcTwQyKvuO9aTZ33CtSdcZpM2wHQ&usqp=CAU"; 
const url2 = "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQDMgu9po6syyE-XMjUSZro6T_urhIFgiGMfQ&usqp=CAU"; 
const url3 = "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ3oRdNUQMK78McuLBOfXQoI9qxjx3QPby2lA&usqp=CAU"; 

// const img = new Image(); 
// img.height = 200; 
// img.src = url1; 

// img.addEventListener('load', function(){
//     const img2 = new Image(); 
//     img2.height = 200; 
//     img2.src = url2; 

//     document.body.append(img2);

//     img2.addEventListener('load', function(){
//         const img3 = new Image(); 
//         img3.height = 200; 
//         img3.src = url3; 
    
//         document.body.append(img3);

//         img3.addEventListener('load', ()=> {
//             console.log('Все картинки загружены')
//         }); 
    
//     }); 

// }); 

// document.body.append(img); 

function loadImage(url){
    return new Promise((resolve, reject) => {
        const img = new Image(); 
        img.src = url; 
        img.height = 200; 
        document.body.append(img); 

        img.addEventListener('load', () => {
            resolve(); 
        }); 
        img.addEventListener('error', () => {
            reject(); 
        }); 
 
    }); 
}

loadImage(url1)
    .then(() => {
        console.log('pic 1 is loaded')
    })
    .then(()=>{ 
        loadImage(url2); 
        console.log('pic 2 is loaded')
    })
    .then( ()=> {
        loadImage(url3); 
        console.log('pic 3 is loaded')
    }); 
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

<details>
<summary>.all .allSettled .race .resolve .reject </summary>

```js
console.log('start')

const promise1 = new Promise((res, rej) => {
    setTimeout(() => {
        res( '1' )
        //rej(new Error('my error'))
    }, 1000); 
}); 

const promise2 = new Promise((res, rej) => {
    setTimeout(() => {
        //res( '2' )
        rej(new Error('my error'))
    }, 2000);
}); 

const promise3 = new Promise((res, rej) => {
    setTimeout(() => {
        res( '3' )
    }, 3000);
}); 

Promise
    //.all([promise1, promise2, promise3]) // должно быть завершение всех промисов
    //.allSettled([promise1, promise2, promise3]) // даже если в к-л промисе ошибка
    //.race([promise1, promise2, promise3]) // ждем самый бытсрый промис
    //.resolve(10) // завершить промис успешно с переданным значением
    .reject(new Error('Ошибка')) // Завершить с ошибкой и передать ошибку
    .then( data => console.log (data))
    .catch(error => console.error(error)); 


console.log('end')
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

## ```async```/```await```

```js
console.log('start')

async function asyncFunc(){

  const promise = new Promise((res, rej) => {
      setTimeout(() => {
          res( '1' )
          //rej(new Error('my error'))
          //throw new Error('Ошибка')
      }, 1000);
  });

  try{
      // await ожидает выполнение промиса, аналогия с then
      const result = await promise;
      console.log(result + 2)
      return result;
  } catch (error){
      console.error(error);
  }

}

asyncFunc()
    .then( data => console.log(data))

console.log('end')
```

<details>
<summary>async fetch</summary>

```js
async function asyncFetch(){
    // fetch('https://jsonplaceholder.typicode.com/todos/1')
    //   .then(response => response.json())
    //   .then(json => console.log(json))
   try{
     const response = await fetch('https://jsonplaceholder.typicode.com/todos/')
     const json = await response.json();
     console.log(json)
   } catch(error){
      console.error(error)
   }
}

asyncFetch();
```

</details>
