* [**Creating Array**](https://github.com/uniqcle/JavaScript/wiki/Arrays#creating-array) ```[]```, ```new Array()```, ```Array.from(arr)```
* **Methods**
  - [Finding elements](https://github.com/uniqcle/JavaScript/wiki/Arrays#finding-elements-arrfind-arrfindindex) ```arr.find```, ```arr.findIndex()```
  - [Finding elements by index](https://github.com/uniqcle/JavaScript/wiki/Arrays#finding-element-by-index-arrindexof-arrlastindexof-arrincludes) ```arr.indexOf()```, ```arr.lastIndexOf()```, ```arr.includes()```
  - [Adding new elements](https://github.com/uniqcle/JavaScript/wiki/Arrays#adding-new-elements-arrunshift-arrsplice-arrpush) ```arr.unshift()```, ```arr.splice()```, ```arr.push()```
  - [Updating elements](https://github.com/uniqcle/JavaScript/wiki/Arrays#updating-elements-arrsplice-arrfill) ```arr.splice()```, ```arr.fill```
  - [Removing elements](https://github.com/uniqcle/JavaScript/wiki/Arrays#removing-elements-arrshift-arrsplice-arrpop) ```arr.shift()```, ```arr.splice()```, ```arr.pop()```
  - [Emptying an Array](https://github.com/uniqcle/JavaScript/wiki/Arrays#emptying-an-array--arrlength0) ```[]```, ```arr.length=0```
  - [Combining and Slicing Arrays](https://github.com/uniqcle/JavaScript/wiki/Arrays#combining-and-slicing-arrays-arrconcat-arrslice) ```arr.concat()```, ```arr.slice()```
  - [Spread Operator](https://github.com/uniqcle/JavaScript/wiki/Arrays#spread-operator-arr) ```...arr```
  - [Iterating an array](https://github.com/uniqcle/JavaScript/wiki/Arrays#iterating-an-array-forof-arforeach) ```for...of```, ```ar.forEach()```
  - [Joining arrays](https://github.com/uniqcle/JavaScript/wiki/Arrays#joining-arrays-arrjoin-arrsplit) ```arr.join()```, ```arr.split()```
  - [Sorting arrays](https://github.com/uniqcle/JavaScript/wiki/Arrays#sorting-arrays-arrsort-arrreverse) ```arr.sort()```, ```arr.reverse()```
  - [Testing elements](https://github.com/uniqcle/JavaScript/wiki/Arrays#testing-elements-arrevery-arrsome) ```arr.every()```, ```arr.some()```
  - [Filtering an array](https://github.com/uniqcle/JavaScript/wiki/Arrays#filtering-an-array-arrfilter)```arr.filter()```
  - [Mapping and array](https://github.com/uniqcle/JavaScript/wiki/Arrays#mapping-and-array-arrmap) ```arr.map()```
  - [Reducing an array](https://github.com/uniqcle/JavaScript/wiki/Arrays#reducing-an-array-arrreduce) ```arr.reduce()```

## Creating ```[]```, ```new Array()```, ```Array.from(arr)```

> literal ```[]```

```javascript
var colors = ['белый', 'черный', 'пользовательский'];
var el = document.getElementById('colors');
el.textContent = colors[0];
```

> constructor ```new Array()```

```javascript
var colors = new Array('белый', 
                       'черный',
                       'пользовательский');
var el = document.getElementById('colors');
el.textContent = colors[0];
```

> ```Array.from(arrayLike[, mapFn[, thisArg]])``` создаёт новый экземпляр Array из массивоподобного или итерируемого объекта.

```js
// ----------------- 1 вариант с ES5-----------------
 
const boxes = document.querySelectorAll(".box");
console.log(boxes);

// ES5
var boxesES5 = Array.prototype.slice.call(boxes);
console.log(boxesES5);

boxesES5.forEach(function(item){
    item.style.backgroundColor = "#00cec9";
})
 

// ----------------- 2 вариант с ES6 -----------------
 
const boxes = document.querySelectorAll(".box");
console.log(boxes);

const boxesES6 = Array.from(boxes);
console.log(boxesES6);

Array.from(boxes).forEach(item => item.style.backgroundColor = "#00cec9")
 

// ----------------------- String example -----------------------
 
var string = "Hello";
const arrayFromString = Array.from(string);
console.log(arrayFromString);

// Документация по методу Array.from()
// https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Global_Objects/Array/from
```

```js
const arr = [1,23,4,5,5,6,7,8];

const newArr = Array.from(arr, item => item * 2); // 2, 46,  8, 10, 10, 12, 14, 16
```

<details>
<summary> creating array with unique elements </summary>

```js
const numbers = [3,3,3,5,6,7,23,4,55,55,3];

const uniq = Array.from( new Set(numbers) );

console.log( uniq )
```

</details>

<details>
<summary> Arrays of Objects and Objects in Arrays </summary>

Массивы - это особый тип объектов. Массив содержит множество взаимосвязанных пар "имя/значение" (как и любой обект), но ключом к каждому значению служит индекс. 

**Объект**

```js
//В объекте сохраняется стоимость номеров в отеле. 
costs = {
	room1: [420, 410, 230], 
	room2: [460, 470, 490], 
	room3: [230, 610, 600], 
	room4: [620, 620, 640], 
}; 
```

Для доступа к первой стоимости из room1 используется ```costs.room1[0]```

**Массив**

```js
//Вместо имен свойств используются индексы
costs = [
    {accom: 420, food: 40, phone: 10}, 
    {accom: 460, food: 20, phone: 20}, 
    {accom: 230, food: 0, phone: 0}, 
    {accom: 620, food: 150, phone: 60}
];
```
Значением элемента в массиве может быть объект. Доступ к значению ```costs[2].phone```
 
</details>

## Methods

### Finding elements ```arr.find()```, ```arr.findIndex()```

```arr.find(callback[, thisArg])``` возвращает значение первого найденного в массиве элемента, которое удовлетворяет условию переданному в callback функции.  В противном случае возвращается undefined.

```js
const numbers = [1,2,-3,4,5,-65,6,7,35,345,54,6,7];

function findNegative(item, index, arr){
    if( item < 0 ) return arr[index]
}

const res = numbers.find( findNegative ); //-3
``` 

> ```arr.findIndex(callback[, thisArg])``` возвращает индекс в массиве, если элемент удовлетворяет условию проверяющей функции. В противном случае возвращается ```-1```.

```js
const persons = [
    {name: 'Alex', age: 13},
    {name: 'Kirill', age: 6},
    {name: 'Andrew', age: 36}
];

function myFind(person){
    return person.age === 36;
}

const res = persons.findIndex( myFind );
console.log( res ) //2
```

> Reference Types

```js
const courses = [
    {id: 1, name: 'a'}, 
    {id: 2, name: 'b'}, 
    {id: 3, name: 'c'}, 
    {id: 4, name: 'd'}
]; 

const resValue = courses.find(function(course){
    return course.name === 'a';  //{ id: 1, name: 'a' }
})

const resIndex = courses.findIndex(function(course){
    return course.name === 'c'
})
```

### Finding element by index ```arr.indexOf()```, ```arr.lastIndexOf()```, ```arr.includes()```

> Primitives

```js
const numbers = [1, 2, 3, 4, 5];

//return index of element, or -1 if false
numbers.indexOf(2) 

//return last index
numbers.lastIndexOf(4)
```

> ```arr.includes(searchElement[, fromIndex = 0])``` определяет, содержит ли массив определённый элемент, возвращая ```true```/```false```

```
numbers.includes(1) //numbers.indexOf(2) !== -1
```

### Adding new elements ```arr.unshift()```, ```arr.splice()```, ```arr.push()```
```js
const numbers = [3, 4]; 

//in beginning
numbers.unshift(1,2); 

//in middle. adding/changing/deleting
// array.splice(start[, deleteCount[, item1[, item2[, ...]]]])
numbers.splice(2, 0, 'a', 'b'); //[ 1, 2, 'a', 'b', 3, 4 ]
numbers.splice(2, 1, 'c', 'd') //[ 1, 2, 'c', 'd', 4 ]
numbers.splice(3, 1, 'e') //[ 1, 2, 3, 'e' ]
numbers.splice(2, 2) //[ 1, 2 ]

//in end
numbers.push(5, 6); 
```

### Updating elements ```arr.splice()```, ```arr.fill```

>  ```array.splice(start[, deleteCount[, item1[, item2[, ...]]]])```

```js
const numbers = [1,2,3,4,5,6,7];
const newArr = ["test1", "test2"]

//удаляет 2 последних эл-та и заменяет их новым массивом
const removed = numbers.splice( numbers.length-2, 2 , ...newArr);

console.log( removed ) //[ 6, 7 ]
console.log( numbers ); //[ 1, 2, 3, 4, 5, 'test1', 'test2' ]
```

> ```arr.fill(value[, start = 0[, end = this.length]])``` заполняет все элементы массива от начального до конечного индексов одним значением.

```js
const numbers = [1,2,3,4,5];
console.log( numbers.fill("test", 1,4) ) //[ 1, 'test', 'test', 'test', 5 ]

const filled = new Array(4).fill("1");
console.log( filled ) //[ '1', '1', '1', '1' ]

const numbers = [1,2,3,4,5];
console.log( numbers.fill("6", 3, 5)) //[ 1, 2, 3, '6', '6' ]

function fillNumbers(n){
    return Array(n).fill(0).map((number, index, arr)=> {
        return index + 1;
    });
}
```

### Removing elements ```arr.shift()```, ```arr.splice()```, ```arr.pop()```
```js
const numbers = [1, 2, 3, 4, 5];

//beginning
const firstElement = numbers.shift(); 

//in middle. adding/changing/deleting
// array.splice(start[, deleteCount[, item1[, item2[, ...]]]])
const middleElement = numbers.splice(1, 1) //return array

//end
const lastElement = numbers.pop()
```

### Emptying an Array ```[]```, ```arr.length=0```
```js
//Solution 1
numbers = []; 

//Solution 2
numbers.length = 0; 

//Solution 3
numbers.splice(0, numbers.length)

//Solution 4
while(numbers.length > 0)
    numbers.pop(); 
```

### Combining and Slicing Arrays ```arr.concat()```, ```arr.slice()```

> Primitives

```js
const first = [1, 2, 3]; 
const second = [4, 5, 6]; 

//concat
const combined = first.concat(second); 

//arr.slice([begin[, end]])
const slice = combined.slice(2, 4); 
```

> Reference types. NOT copying arrays only reference

```js
const obj1 = [{id: 10}]
const obj2 = [ 
        {id: 20}, 
        {id: 30}
      ]


obj1[0].id = 50
const concat = obj1.concat(obj2); //[ { id: 50 }, { id: 20 }, { id: 30 } ]
```

### Spread Operator ```...arr```

> Arrays

```js
const first = [1, 2, 3]; 
const second = [4, 5, 6]; 

const numbers = [...first, ...second]; 
```

> Objects

```js
const russiaCities = {
    Moscow: 10, 
    Novosibirsk: 2, 
    Omsk: 1
}; 

const europeCities = {
    Berlin: 10, 
    Paris: 7, 
    Rome: 2
}

const cities = {...russiaCities, ...europeCities}; 
```

> Use in functions

```js
//Solution 1
const max = Math.max(...numbers); //max  = Math.max.apply(null, numbers); 

//Solution 2
const divs = document.querySelectorAll('div'); //collection dom elements. is not array
const nodes = [...divs] //array
```

> Rest Operator ```for...of```, ```ar.forEach()```

```js
//const first = [1, 2, 3, 4, 5, 6]; 

function sum(a, b, ...rest){
    console.log(...rest); //3,4,5,6
    console.log( a+b ); //3
}

sum(...first); //3
```

### Iterating an array ```for...of```, ```ar.forEach()```

```js
const numbers = [1,2,3,4,5]; 

//for...of
for(let number of numbers)
    console.log(number)

//arr.forEach
numbers.forEach( (number, index) =>{
    console.log(number, index)
}) 
```

### Joining arrays ```arr.join()```, ```arr.split()```

> ```arr.join([separator])``` объединяет все элементы массива, если разделитель не задан, элементы массива разделяются запятой ```','```.

```js
const numbers = [1,2,3,4,5]; 

//arr.join() return string
const joined = numbers.join(','); 
```

> ```str.split([separator[, limit]])``` разбивает объект String на массив строк путём разделения строки указанной подстрокой.

```js
const message = 'This is string for split method'; 
const parts = message.split(' ')

const combined = parts.join(' '); 

//example
const linked = message.split(' ').join('-'); //This-is-string-for-split-method
```

### Sorting arrays ```arr.sort()```, ```arr.reverse()```

> Sorting by Alphabet is good, but numbers must to recode. 

```js
const numbers = [5,3,67,2,34,5];
const sort = numbers.sort(sorting);

function sorting(a,b){
    // < 0, a comes first
    // > 0, b comes first
    // = 0, nothing will be changed
    return a-b;
}
console.log( sort )

```

> Objects

```js
const courses = [
    {id: 1, name: 'a'}, 
    {id: 3, name: 'm'}, 
    {id: 4, name: 'e'}, 
    {id: 2, name: 'c'},
]; 
//sorting by name
 courses.sort(function(a, b){
     //a<b = -1
     //a>b = 1
     //a === b = 0
     const nameA = a.name.toUpperCase(); 
     const nameB = b.name.toUpperCase(); 

     if(nameA < nameB) return -1; 
     if(nameA > nameB) return 1; 
     return 0; 
 }); 

 console.log(courses)
```

<details>
<summary>Sorting Object</summary>

```js
//working with objects
const products = [
    {
        title: 'samsung x',
        price: 12300,
        count: 34
    },
    {
        title: 'iphone y',
        price: 17000,
        count: 40
    },
    {
        title: 'xiomi y',
        price: 21000,
        count: 500
    }
];

const sortObj = products.sort(sortingObj);

function sortingObj(a, b){
    return a.count - b.count;
}

console.log( sortObj )
```

</details>

### Testing elements ```arr.every()```, ```arr.some()```

> ```arr.every(callback(currentValue[, index[, array]])[, thisArg])``` все ли элементы в массиве соответствуют условию заданному в передаваемой функции.  Возвращает ```true```, если вызов callback вернёт ```true``` для каждого элемента arr.

```js
const numbers = [1,2,3,4,5]; 
//arr.every() удовлетворяют ли все элементы массива условию
const allPositive = numbers.every(function(number){
    return number >= 0; 
})

const numbers = [1,2,3,4,5,65,6,7,35,345,54,6,7];

function bigEnough(number){
    return number > 10;
}

if ( !numbers.every(bigEnough) ) console.log( 'Есть числа меньше 10')
```

> arr.some(callback) проверяет, удовлетворяет ли какой-либо элемент массива условию. Возвращает ```true```, если вызов callback вернёт ```true``` для какого-нибудь элемента arr

```js
const numbers = [1,2,3,4,5,65,6,7,35,345,54,6,7];

function atLeast(number){
    return number < 10;
}

if( numbers.some( atLeast )) console.log( 'Есть числа меньше 10')


const atLeastOnePositive = numbers.some(function(number){
    return number <=0; 
})
```

### Filtering an array ```arr.filter()```

> create new array

```js
//Primitives
const numbers = [1, -2, 4, -5, 6, 7]; 

const filteredNumbers = numbers.filter(number=>{
    return number >=0; 
})
//or short entry
const filtereNumbers = numbers.filter(number=> (number>=0))


//Objects
const courses = [
    {id: 1, name: 'a'}, 
    {id: 2, name: 'b'}, 
    {id: 3, name: 'c'}
]

const filteredCourses = courses.filter(course=>{
    return course.id ===1
})
```

<details>
<summary>isOdd, Double Elements, Objects </summary>

```js
const numbers = [1, 2, 4, 6, 12, 11, 20, 27, 22, 24];

function isOdd(number){
    return number % 2 !== 0;
}

const odd = numbers.filter( isOdd );

//Убираем дублирующие элементы
const nums = [1,2,3,3,4,5,6,6];
const newNums = nums.filter( (number, index, arr) => {
    return arr.indexOf(number) === index
})

console.log( newNums )


const persons = [
    {
        name: 'Alex',
        age: 13
    },
    {
        name: 'Kirill',
        age: 6
    },
    {
        name: 'Andrew',
        age: 36
    }
];

const adultPersons = persons.filter( person=>{
    return person.age < 14
});

console.log( adultPersons );
```

</details>

### Mapping and array ```arr.map()```

> create new array

```js
const numbers = [1,2,3,4,5]; 
const items = numbers.map(number=>{
    return '<li>' + number + '</li>'; 
}); 
const list = '<ul>' + items.join('') + '</ul>'; 

//return object
const objItems = numbers.map(number=>{
   return {value: number}; 
}); 

const numbers = [1,2,3,-1, 0, -2, 4,5]; 

const items = numbers
    .filter(number=>number>0)     //профильтровали массив 
    .map(number => ({value: number})) //создали элементы объектов
    .filter(object => {
        return object.value > 2
    })
```

<details>
<summary>working with array</summary>

```js
function double(value, index, arr){
    return value * 2;
}

function multiDouble(value, index, arr){
    return value * index;
}

const numbersDouble = numbers.map( double );
const multi = numbers.map( multiDouble );

console.log( numbersDouble )
console.log( multi )


const strings = ['1', '2', '3'];
const nums = strings.map( Number ); //item => Number(item)
console.log( nums )
```

</details>

<details>
<summary>working with objects</summary>

```js
const products = [
    {
        title: 'samsung x',
        price: 12300,
        count: 34
    },
    {
        title: 'iphone y',
        price: 17000,
        count: 40
    },
    {
        title: 'xiomi y',
        price: 21000,
        count: 500
    }
];

const totalProductsValue = products.map( item=>  ({
    name: item.title,
    totalCount: item.price * item.count
})  );

console.log( totalProductsValue )
```

</details>

### Reducing an array ```arr.reduce()```
> single ouput

```js
const numbers = [1,2,3,-1, 0, -2, 4,5]; 

let sum = 0; 
for(let n of numbers)
    sum+= n; 

//another way
const total = numbers.reduce((accumulator, number)=>{
    return accumulator+number
}, 0); //initial value for accumulator

//another way
const numbers = [1,2,3,4,5]

const total = numbers.reduce( sum, 0);

function sum(item, accum){
    return accum + item;
}
console.log( total )

//shopping cart with discount
function shop(discount, ...prices){
    const total = prices.reduce( (a, b)=> a+b); 
    return total - (total*0.1)/1;  
    //return total * (1-discount)
}

shop(0.1, 20, 30); //45
```

<details>
<summary>max of array</summary>

```js
const numbers = [1,2,3,4,5, 10]

const max = numbers.reduce(callback, -Infinity);

function callback(accum, item){
    if( accum < item ){
        return item;
    } else {
        return accum;
    }
}

console.log( max );
```

</details>


<details>
<summary>min of array</summary>

```js
const numbers = [0, 1, -1, 3, 4, 8];

const min = numbers.reduce(callback, 0);

function callback(accum, value){
    if( accum > value ){
        return value
    } else {
        return accum;
    }
}

console.log ( min );
```

</details>

<details>
<summary>filter, accum of object</summary>

```js
const obj = [
    {
        name: 'laptop',
        price: 1000,
        count: 4
    },
    {
        name: 'book',
        price: 2000,
        count: 5
    },
    {
        name: 'phone',
        price: 3000,
        count: 6
    }
];

const sum = obj
        .filter(item => {return item.name !== 'book'})
        .reduce(callback, 0);

function callback(accum, item){
        return accum + item.count;
}

console.log( sum )
```

</details>
 
<details>
<summary>Сортировка массива</summary>

```js
let numbers = [12, 3, 7, 9, 10, 5];

for (let i = 0; i <= numbers.length - 2; i++) {
  let minValue = numbers[i];

  for (let j = i + 1; j <= numbers.length - 1; j++) {
    if (numbers[j] < minValue) {
      minValue = numbers[j];
      let swap = numbers[i];
      numbers[i] = minValue;
      numbers[j] = swap;
    }
  }
}

console.log(numbers); // Выведет: [3, 5, 7, 9, 10, 12];
```


</details> 