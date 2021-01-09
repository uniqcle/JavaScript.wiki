- Creating Map
- Methods ```map.get()```, ```map.set()```, ```map.has()```, ```map.delete()```, ```map.clear()```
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
const arr =  [...map]

map instanceof Object   // true
map instanceof Map     // true
map.size              //3
```

## Methods ```map.get()```, ```map.set()```, ```map.has()```, ```map.delete()```, ```map.clear()```

```js
//get
const value = map.get('job') //Fullstack

//set
// Map принимают любой тип данных в качестве ключа, но не допускают дублирования ключей.
map
    .set('newField1', 34)
    .set(person, 'Value of Object')
    .set(NaN, 'value for Nan')

console.log( map.get(person) ) //Value of Object
console.log( map.get(NaN)) //value for Nan

//delete
map.delete('newField1') // true/false

//has
map.has('newField1') //true/false

//clear
map.clear()
```

## Iterating map

```js
for(let entry of map.entries() ){
    console.log(entry)
}

for(let [key, value] of map){
    console.log(key, value)
}

for(let value of map.values() ){
    console.log(value)
}

map.forEach((value, key, map)=>{
    console.log(value, key)
})
```