*  ***[Install](https://github.com/uniqcle/JavaScript/wiki/Lodash#install)*** 
*  ***[Search, Filter](https://github.com/uniqcle/JavaScript/wiki/Lodash#search-filter)***  ```_.findIndex()```, ```_.filter()```, ```_.reject()```, ```_.find()```, ```_.take()```
*  ***[Change](https://github.com/uniqcle/JavaScript/wiki/Lodash#change)*** ```_.chunk()```, ```_.fill()```, ```_.pullAt()```, ```_.join()```, ```_.range()```
*  ***[Delete](https://github.com/uniqcle/JavaScript/wiki/Lodash#delete)*** ```_.compact```, ```_.drop()```, ```_.dropRigh()```, ```_.dropWhile()```, ```_.dropRightWhile()```, ```_.pull()```,```_.without()```, ```_.remove()```  
*  ***[Iterating](https://github.com/uniqcle/JavaScript/wiki/Lodash#iterating)*** ```_.forEach()```, ```_.map()```, ```_.every()```, ```_.some()```, ```_.reduce()```
*  ***[Sorting, Grouping](https://github.com/uniqcle/JavaScript/wiki/Lodash#sorting-grouping)*** ```_.sortBy()```, ```_.groupBy()```, ```_.sortedUniq()```
*  ***[Number](https://github.com/uniqcle/JavaScript/wiki/Lodash#number)*** ```_.add()```, ```_.multiply()```, ```_.subtract()```, ```_.divide()```, ```_.max/maxBy()```, ```_.min/minBy()```, ```_.mean/meanBy()```, ```_.sum/sumBy()```, ```_.random()```, ```_.inRange()```
*  ***[String](https://github.com/uniqcle/JavaScript/wiki/Lodash#string)*** ```_.words()```, ```_.repeat()```
*  ***[Object](https://github.com/uniqcle/JavaScript/wiki/Lodash#object)*** ```_.clone()```, ```_.cloneDeep()```, ```_.omit()```, ```_.assign()```, ```_.get()/_.set()```
*  ***[Function](https://github.com/uniqcle/JavaScript/wiki/Lodash#function)*** ```_.delay()```, ```_.bindAll()```, ```_.debounce()```, ```_.times```
*  ***[Utils](https://github.com/uniqcle/JavaScript/wiki/Lodash#utils)*** ```_.isString()```, ```_.isNumber()```, ```_.isObject()```, ```_.isNull()```, ```_.isUndefined()```, ```_.template()```

### Install
```js
npm install lodash
npm i lodash@4.17.10
```

```js
import _ from 'lodash'
import { isArray } from 'lodash'
```
```js
//chaining
import _ from 'lodash'

export function paginate(items, pageNumber, pageSize) {
    const startIndex = (pageNumber - 1) * pageSize;
    return _(items).slice(startIndex).take(pageSize).value()
}
```

### Search, Filter

```js
_.head(array)	                 // Возвращаем 1 элемент массива
_.last(array)                    // Получить последний элемент массива
_.nth(array, n)                  // Получить n-й элемент, n может быть отрицательным
_.keys()                         // Получение ключей. Аналог Object.keys(data)
_.values()                       // Получение значений. Аналог Object.values(data)
_.includes(array, elem)          // Наличие эл-та
```
```js
//_.findIndex()
_.findIndex(myArrObj, item => {
        return item.id === 3  //Поиск индекса. 
    })
_.findIndex(myArrObj, { id: 3 }) //более коротка запись
```
```js
// _.filter()
_.filter( objLo, MultiByThree )  // Возвращает по условию
function MultiByThree(obj){
  return obj.id === 1
}

_.filter( objLo, {active:true} )
_.filter( objLo, {active:true, id:1} )
_.filter( objLo, ['active', false] )
```
```js
//_.reject()
_.reject(objLo, item => {          // обратная ф-ии filter
    return item.id > 2
  })
```
```js
//_.find()
_.find( objLo, ['active', true] ) //Возвращает 1-й попавшийся эл-т
```
```js
// _.take(array, [n=1]) Creates a slice of array with n elements taken from the beginning.
```

### Change

```js
 _.chunk(myArray);                             //chunk(array, [size])  Разбиваем массив на блоки нескольких массивов
_.fill(myArr, 'Hi', 1, 3)                     //заполняет эл-ты с 1- по 3. Изменяет исходный массив
_.pullAt(myArr, 5)                            //удаляет по индексу. Возвращает эл-т, а модифицирует исходник
_.join(myArr, '-')                            //соединяет эл-ты по символу
_.range(10)                                   // быстро создает массивы из 0-10 эл-в
_.range(10, 25)                               // быстро создает массивы из 10-25 эл-в
_.slice(array, [start], [end])	              // Массив обрезки не включает конец
_.union(arrayA, arrayB)                       // Объединение массивов
_.intersection(arrayA, arrayB)                // Пересечение массивов
```

### Delete 

```js
_.tail(array)                                   // Удаляем первый элемент массива
_.initial(array)                                // Удаляем последний элемент массива
 _.compact(myArray2);                          //массив, который не содержит (false, null, NaN, undefined, 0, '')
 _.drop(myArray, 3);                           //drop(arr, [size]) Удаляет c 1 по size элемент
 _.dropRight(myArray2, 2)                      //аналогично, только справа
 _.dropWhile(myArr, function (item) {
        return item < 10                       //удаляем пока меньше 10
    })
_.dropRightWhile(myArr, function (item) {
        return item < 10                      // удаляем пока меньше 10 
    })
_.pull(myArr, 5)                              //удаляет 5-ки в массиве. Исходник меняется 
_.without(myArr, 5, 6)                        //удаляет эл-ты, при этом не изменяя исходник
_.remove(arrLo, item => {                     // удаляет по условию 
    return item > 5
  })

```

### Iterating

```js
//_.forEach()
_.forEach( objLo, item => {      // .each() Пробегается по всем элементам коллекции, 
...                             // запуская функцию обратного вызова для каждого элемента
})
```
```js
//_.map()
 _.map(objLo, obj => obj.name)    //short
 _.map(objLo, 'name')

_.map( objLo, item => {        // Создает массив элементов, 
    return item.name + ' 3'    // прогоняя каждый элемент коллекции через функцию обратного вызова
})

let resObjLo =  _.map( objLo, MultiByThree )
function MultiByThree(obj){
    return obj.id * 3
}
```
```js
//_.every()
_.every(objLo, item => {          //проверяет удовлетво-т ли все эл-ты массива условию
    return item.id > 2
})

// _.some()
 _.some(objLo, item => {         //есть хотя бы 1 эл-т, удовлетворяющ. условию
    return item.id > 2
})
```
```js
//_.reduce()
_.reduce(objLo, (memo, item) => {  //работает как аккумулятор, накапливая результат
    return memo + item.id
}, 0)
```

### Sorting, Grouping

```js
//_.sortBy()
_.sortBy(objLo, item => {         //сортировка по id (asc)
    return item.id
})

//_.groupBy()
_.groupBy(objLo, "active")       //группировка по полю active
_.groupBy(objLo, item => {      
    return item.active
})
//false: (2) [{…}, {…}]
//true: (2) [{…}, {…}]

//orderBy
// Sort by `user` in ascending order and by `age` in descending order.
_.orderBy(users, ['user', 'age'], ['asc', 'desc']);

state={sortColumn: { column: 'title', order: 'asc' }}
_.orderBy(filtered, [sortColumn.column], [sortColumn.order])
```
```js
//_.sortedUniq()
var sortedArray = [1, 1, 2, 3, 3, 3, 5, 8, 8];
var result = _.sortedUniq(sortedArray);
// -> [1, 2, 3, 5, 8]
```

### Number 

```js
_.add(2, 23)                       //сложение 2-х чисел
_.multiply(2, 3)                  //умножение 2-х чисел
_.subtract(3, 2)                  //вычитание 2-го из 1-го
_.divide(6, 2)                   //деление
_.max(arrLo)                     //max по массиву
_.maxBy(objLo, 'id')             //max по объекту, id по кот.фильтруем
_.min(arrLo)                    //max по массиву
_.minBy(objLo, 'id')            //min по объекту, id по кот.фильтруем
_.mean(arrLo)                  //среднее арифметич. массива
_.meanBy(objLo, 'id')          //среднее арифметич.
_.sum(arrLo)                   //сумма чисел в массиве
_.sumBy(objLo, 'id')           //сумма чисел в объекте по полю
_.random(10, 20, true)         //диапазон, true - сотые доли
_.inRange(4, 20)               // Находится ли 4 в дипазоне 0-20
_.inRange(4, 10, 20)           // Находится ли 4 в дипазоне 10-20
```

### String

```js
_.words(strLo)    // подсчитывает кол-во слов и в массив
_.repeat("-", 10) // повторяет строку 10 раз
```

### Object

```js
_.clone()                                 //клонирует объект, напр., чтоб не изменять по ссылке исходник
_.cloneDeep()
_.omit(user, ['occupation', 'street'])   // Удаление атрибутов из объекта
```
```js
// _.assign()   // Дополняет объект отсутствующими св-ми из др. объекта
  function A() {
    this.a = 1
  }

  function B(o) {
    this.b = 2
  }
 _.assign({ c: 3 }, new A, new B)
```
```js
// _.extend()   // Глубокое наследование
  ...
  A.prototype.aa = 11;
  A.prototype.bb = 22;
  _.extend({ c: 3 }, new A, new B)
```
```js
//_.get() / _.set()

const user = {
  name: 'uniqcle',
  location: 'house',
  occupation: {
    title: 'developer',
    experience: 'senior',
    skillset: ['js', 'php',]
  }
}

_.get(user, 'occupation.skillset[2]', ''); //object, what select, '' по-умолч. возврат empty
_.set(user, 'occupation.skillset[0]', 'jquery')
```

### Function

```js
//_.delay() Аналоги setTimeout только с параметром
  function User() {
    this.name = "new user"
    _.bindAll(this, ['sayHi']) 
  }

  User.prototype = {
    sayHi: function (str) {
      console.log(this.name + ' says hello' + str)
    },
    sayHiWithDelay: function (delay) {
      _.delay(this.sayHi, delay, 'Car');           //delay c параметром
    }
  }

  let user = new User();
  user.sayHiWithDelay(2000);
```
```js
//.bindAll(this, [methods])
  function User() {
    this.name = "new user"
    _.bindAll(this, ['sayHi'])    //! Связывает все методы с this
  }

  User.prototype = {
    sayHi: function () {
      console.log(this.name + ' says hello')
    },
    sayHiWithDelay: function (delay) {
      setTimeout(this.sayHi, delay);           //window this
      //setTimeout(this.sayHi.bind(this), delay) //binding
    }
  }

  let user = new User();
  user.sayHiWithDelay(2000);
```
```js
// _.debounce() Возвращает ф-ю, кот. запустит входную ф-ю только выдержав паузу после своего последнего запуска.
function validateEmail() {
    // Validate email here and show error message if not valid
}

var emailInput = document.getElementById("email-field");
emailInput.addEventListener("keyup", _.debounce(validateEmail, 500));
```
```js
//_.times() Выполняет указанный callback n-раз, возвращая массив результатов
function getRandomInteger() {
    return Math.round(Math.random() * 100);
}

var result = _.times(5, getRandomNumber);
// result => [64, 70, 29, 10, 23]
```

### Utils

```js
_.isString()
_.isNumber()
_.isObject()
_.isNull()
_.isUndefined()
```
```js
_.template()
let template = _.template('<div><%= name %>, <%= age %> </div>');
console.log(template({ name: 'Kirill', age: 6 }));
```