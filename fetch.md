```js
// Ajax запросы через Fetch
// Сайт с курсами валют: https://www.cbr-xml-daily.ru/

fetch('https://www.cbr-xml-daily.ru/daily_json.js') // возвращает промис
    .then((result) => {
        return result.json() // распарсиваем в json. Возвращает промис
    })
    .then((jsonData) => {
        console.log(jsonData) //js объект с данными из json
        console.log(`Текущий курс ${jsonData.Valute.USD.Value}`)
    })
    .catch(function(err){
        console.log('ошибка ' + err)
    })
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