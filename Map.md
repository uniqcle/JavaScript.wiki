- Creating Map
- Iterating map
- Methods

## Creating Map

Разработчики используют объекты для хранения пар «ключ-значение», а массивы – для хранения индексированных списков. Чтобы предоставить разработчикам больше гибкости, JavaScript представил два новых типа итерируемых объектов в спецификации ECMAScript 2015: Maps (упорядоченные коллекции пар «ключ-значение») и Sets (коллекции уникальных значений).

```js
const person = {
    name: 'Andrey', 
    age: 36, 
    job: 'Fullstack'
}

const entries = [
    ['name', 'Andrey'], 
    ['age', 36], 
    ['job', 'Fullstack']
]; 

// console.log( Object.entries(person) ); 
// console.log( Object.fromEntries(entries) ); 
```

```js
const map = new Map(entries); 
```


