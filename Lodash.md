*  **Install** 
* **Array Methods**
  - [Finding](https://github.com/uniqcle/JavaScript/wiki/Arrays#finding-elements-arrfind-arrfindindex) ```_.head(arr)```,  

### Install

```js
import _ from 'lodash'
import { isArray } from 'lodash'
```

### Array Methods

> Search

```js
_.findIndex(myArr2, function (item) { //поиск индекса эл-та
        return item === 76
    })
```

> Change

```js
 _.chunk(myArray); //chunk(array, [size])  Разбиваем массив на блоки нескольких массивов
 _.compact(myArray2); //массив, который не содержит (false, null, NaN, undefined, 0, '')
 _.drop(myArray, 3); //drop(arr, [size]) Удаляет c 1 по size элемент
 _.dropRight(myArray2, 2) //аналогично, только справа
 _.dropWhile(myArr, function (item) {
        return item < 10 //удаляем пока меньше 10
    })
_.dropRightWhile(myArr, function (item) {
        return item < 10 // удаляем пока меньше 10 
    })
_.fill(myArr, 'Hi', 1, 3) //заполняет эл-ты с 1- по 3. Изменяет исходный массив
```