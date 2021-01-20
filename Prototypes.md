## Prototype

С помощью него мы расширяем объекты

```js
const person = new Object({
    name: 'Andrey', 
    age: 25, 
    greet: function(){
        console.log('Hello'); 
    } 
}); 
// Создание прототипа
Object.prototype.sayHello = function(){
    console.log('Hello, friend');
}

const lena = Object.create(person); 
lena.name = 'Elena'; 

const str = 'Im string'; // str = new String('Im string')
```

<details>
<summary> multiBy </summary>

```js
const array = [1, 2, 3, 4, 5];

// function multiBy(arr, n){
//     return arr.map(function(i){
//         return i*n; 
//     })
// }
// console.log(multiBy(array, 2)); 

Array.prototype.mutliBy = function(n){
    return this.map(function(i){
        return i*n
    })
}
```

</details>

> Comparing objects

```js
Object.getPrototypeOf(x) === Object.getPrototypeOf(y);  //true/false

//deprecated. Only for debugging
x.__proto__ === y.__proto__
```