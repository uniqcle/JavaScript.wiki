- Creating Map
- Iterating map
- Methods

## Creating Map

> Объекты для хранения пар «ключ-значение»

```js
const person = {
    name: 'Andrey', 
    age: 36, 
    job: 'Fullstack'
}
```

> Массивы – для хранения индексированных списков.

```js
const entries = [
    ['name', 'Andrey'], 
    ['age', 36], 
    ['job', 'Fullstack']
]; 

// console.log( Object.entries(person) ); 
// console.log( Object.fromEntries(entries) ); 
```

> JavaScript представил два новых типа итерируемых объектов в спецификации ECMAScript 2015: ```Maps``` (упорядоченные коллекции пар «ключ-значение») и ```Sets``` (коллекции уникальных значений).

```js
const map = new Map(entries); 
console.log( map ); //{ 'name' => 'Andrey', 'age' => 36, 'job' => 'Fullstack' }

map instanceof Object   // true
map instanceof Map     // true
map.size              //3
```


