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

### ```fetch```


<details>
<summary>fetch()</summary>

```js
fetch('https://jsonplaceholder.typicode.com/posts/')
    .then( res => res.json() )         // Получаем ответ от нашего сервиса и применяем метод json
    .then( data => console.log(data) ) // Получен. данные выводим в консаоль
    .catch( () => console.log('some error') ); // Если сервис вернет ошибку - отловим в catch
```

</details>
