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
<summary>fetch через then</summary>

```js
// Ajax запросы через Fetch. Обернем это в функцию
function getCurrencyValue(code, name) {

    fetch('https://www.cbr-xml-daily.ru/daily_json.js') // возвращает промис
    .then((result) => {
        return result.json() // возвращает промис
    })
    .then((jsonData) => {
        const today = jsonData.Valute[code].Value
        const yesterday = jsonData.Valute[code].Previous;

        console.log(`Текущий курс ${name} к рублю ${today}`)

        if (today > yesterday) {
            console.log('Наблюдается повышение')
        } else if (today < yesterday) {
            console.log('Наблюдается понижение')
        } else {
            console.log('Стабильность')
        }
    })
    .catch(function (err) {
        console.log('ошибка ' + err)
    })
}

getCurrencyValue('USD', 'доллар')
getCurrencyValue('EUR', 'евро')
```

</details>

<details>
<summary>fetch через async await</summary>

```js
async function getCurrencyValue(code, name) {
    let promiseResult, jsonObject

    try {
        promiseResult = await fetch('https://www.cbr-xml-daily.ru/daily_json.js')
        jsonObject = await promiseResult.json();

    } catch (e) {
        console.log('ошибка получения данных')
    }

    const today = jsonObject.Valute[code].Value
    const yesterday = jsonObject.Valute[code].Previous;

    console.log(`Текущий курс ${name} к рублю ${today}`)

    if (today > yesterday) {
        console.log('Наблюдается повышение')
    } else if (today < yesterday) {
        console.log('Наблюдается понижение')
    } else {
        console.log('Стабильность')
    }

}

getCurrencyValue('USD', 'доллар')
getCurrencyValue('EUR', 'евро')
```

</details>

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

### Fetch - запрос данных и обработка ошибок

> через then. смотрим result.ok

```js
fetch('https://jsonplaceholder.typicode.com/posts')
.then((result) => {
    if (result.ok) {
        return result.json();
    } else {
        return 'error fetch'
    }

})
.then(data => console.log(data))
.catch(error => console.log(error))
```

> через then. 

```js
fetch('https://jsonplaceholder.typicode.com/posts')
.then(result => {
    if (!result.ok) {
        throw new Error('Ответ сети был не ок')
    }
    return result.json();
})
.then(data => {
    console.log(data)
})
.catch(error => console.log(error))
```

> через async await

```js
async function getData() {
    try {
        const result = await fetch('https://jsonplaceholder.typicode.com/posts')
        if (!result.ok) {
            throw new Error('Ошибка получения данных async await...')
        }
        const data = await result.json();
        console.log('обработка ', data)
    } catch (e) {
        console.log(e)
    }
}

getData()
```

### Fetch отправка POST запроса

```js
const data = {
    title: 'new title',
    body: 'Lorem ipsum dolor sit amet.',
    userId: 1
}

fetch('https://jsonplaceholder.typicode.com/posts', {
    method: 'POST',
    headers: {
        'Content-type': 'application/json; charset=UTF-8'
    },
    body: JSON.stringify(data)
})
.then(response => response.json())
.then(json => console.log(json))
```
