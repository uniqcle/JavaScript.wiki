- Creating Map
- Methods
- Iterating map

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

const arr = Object.entries(person)         //[ [ 'name', 'Andrey' ], [ 'age', 36 ], [ 'job', 'Fullstack' ] ]
const object = Object.fromEntries(entries) //{ name: 'Andrey', age: 36, job: 'Fullstack' }
```

> JavaScript представил два новых типа итерируемых объектов в спецификации ECMAScript 2015: ```Maps``` (упорядоченные коллекции пар «ключ-значение») и ```Sets``` (коллекции уникальных значений).

```js
const map = new Map( Object.entries( person ) ); //{ 'name' => 'Andrey', 'age' => 36, 'job' => 'Fullstack' }
const object = Object.fromEntries( map ); //{ name: 'Andrey', age: 36, job: 'Fullstack' }
const arr = Object.entries( object )     //[ [ 'name', 'Andrey' ], [ 'age', 36 ], [ 'job', 'Fullstack' ] ]
const arr = Array.from(map)             //[ [ 'name', 'Andrey' ], [ 'age', 36 ], [ 'job', 'Fullstack' ] ]

map instanceof Object   // true
map instanceof Map     // true
map.size              //3
```

## Methods

### ```map.get()``` 

```js
const value = map.get('job') //Fullstack
```

### ```map.set()```

```js
map
    .set('newField1', 34)
    .set('newField2', 'test value')
/*
Map(5) {
  'name' => 'Andrey',
  'age' => 36,
  'job' => 'Fullstack',
  'newField1' => 34,
  'newField2' => 'test value'
}
*/
```


