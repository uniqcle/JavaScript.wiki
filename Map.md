- Map ```Map()```
  * [Creating Map](https://github.com/uniqcle/JavaScript/wiki/Map#creating-map)
  * [Methods](https://github.com/uniqcle/JavaScript/wiki/Map#methods-mapget-mapset-maphas-mapdelete-mapclear) ```map.get()```, ```map.set()```, ```map.has()```, ```map.delete()```, ```map.clear()```
  * [Iterating map](https://github.com/uniqcle/JavaScript/wiki/Map#iterating-map)
  * [Advantages of Usage](https://github.com/uniqcle/JavaScript/wiki/Map#advantages-of-usage)
- [Set ```Set()```](https://github.com/uniqcle/JavaScript/wiki/Map#set-set)

## Map ```Map()```

### Creating Map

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

### Methods ```map.get()```, ```map.set()```, ```map.has()```, ```map.delete()```, ```map.clear()```

<details>
<summary>Methods</summary>

```js
set(key, value)	// Добавляет пару ключ-значение в Map. return object
delete(key)	// Удаляет пару ключ-значение из Map по ключу. return true/false
get(key)	// Возвращает значение по ключу. return value
has(key)	// Проверяет наличие элемента в Map по ключу. return true/false
clear()	         //Удаляет все элементы из Map	N/A
keys()	        // Возвращает все ключи в Map. return Object MapIterator
values()	// Возвращает все значения в Map. return Object MapIterator
entries()	// Возвращает все ключи и значения в Map в формате [ключ, значение]. return Object MapIterator
forEach()	// Итерация по Map в порядке вставки	N/A
size	        // Возвращает количество элементов в Map. return number
```

</details>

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

### Advantages of Usage

Map похожи на объекты тем, что они тоже состоят из пар ключ-значение. Но Map имеют несколько преимуществ перед объектами:

- Размер: у Map есть свойство size, тогда как у объектов нет встроенного способа вычислить их размер.
- Итерация: структуры Map являются итеративными, а объекты – нет.
- Гибкость: в качестве ключей к значениям Map поддерживают разные типы данных (примитивные или объекты), в то время как объекты могут использовать только строки.
- Упорядоченность: Map сохраняют элементы в порядке вставки, тогда как объекты являются неупорядоченными.

Благодаря этим преимуществам Map являются мощной структурой данных. Тем не менее, объект имеет ряд важных преимуществ над Map:

- JSON: объекты безупречно работают с функциями JSON.parse() и JSON.stringify(). Это важно потому, что JSON – очень распространенный формат данных, с которым работают многие REST API.
- Работа с одним элементом: работая с известным значением в объекте, вы можете обращаться к нему напрямую с помощью ключа без необходимости использования метода типа get().

## Set ```Set()```

```js
const set = new Set([1,2,3,3,4,5,6,6,7,7,7,9]); //Создаем массив уникальных значений

//Возвращает кол-во элементов
set.size

//Добавляет только уникальные значения
set
    .add(10)
    .add(20)
    .add(30)
    .add(30); 

//Проверяет есть ли элемент со значением
set.has(30)  //true/false

//Удаляет элемент
set.delete(10); 

//Очищает set
//set.clear(); 

//Получает значения
set.values()

//Получает ключи
set.keys() 

//Получает ключ и значение
set.entries()

//for...of
for(let key of set){
    console.log(key) // по сути является и значением
}
```