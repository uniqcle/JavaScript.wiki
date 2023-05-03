- [Function Declaration](https://github.com/uniqcle/JavaScript/wiki/Functions#function-declaration)
- [Function-expression](https://github.com/uniqcle/JavaScript/wiki/Functions#function-expression) ```Named```, ```Anonymous```, ```Immediately Called```
- [Arrow Function](https://github.com/uniqcle/JavaScript/wiki/Functions#arrow-function) ```()=>{}```
- [Timers](https://github.com/uniqcle/JavaScript/wiki/Functions#timers)
- [Closures](https://github.com/uniqcle/JavaScript/wiki/Functions#closures)
- [Currying ](https://github.com/uniqcle/JavaScript/wiki/Functions#currying)
- [Getters/Setters Methods](https://github.com/uniqcle/JavaScript/wiki/Functions#getterssetters-methods)


## Function Declaration
```javascript
var msg = 'Подпишитесь на нашу рассылку и получите скидку 10%!';

function updateMessage() {
  var el = document.getElementById('message');
  el.textContent = msg;
}

updateMessage();
```

## Function-expression. 

> Named.

```js
function getSize(width, height){
	return width * height; 
}

var size = getSize(2, 3); 
```

<details>  
<summary> Return Array</summary> 

```javascript
function getSize(width, height, depth){
	var area = width * height; 
	var volume = width * height * depth; 
	var sizes = [area, volume]; 

	return sizes; 
}

var areaOne = getSize(3, 2, 5)[0]; 
var volumeOne = getSize(3, 2, 1)[1];
```

</details>


> Anonymous Function-expression. 

```js
var size = function(width, height){
	return width*height; 
};

var area = size(3, 3); //9
var another = size; 

another(); //9 
```
> Ф-ия выражение не обрабатывается, пока интерпретатор не дойдет до инструкции, в которой она содержится. 
Следовательно нельзя вызвать такую ф-ию прежде, чем интерпретатор ее обнаружит. 

> Immediately Called Function-expression

```js
// Конечные скобки дают команду интерпретатору немедленно вызвать ф-ию
// Внешние скобки гарантируют, что интерпретатор будет тракторвать этот код как выражение
var area = (function(){
	var width = 3; 
	var height = 2; 
	return width * height; 
}() ); 
```

### Arrow Function
```js
function (x) { return x*x; }

// Краткая форма
(x)=> x * x;        
 x => x * x;        //Если функция имеет один аргумент
(x, y) => x * y;    // 2 аргумента
() = Math.random(); // Ниодного аргумента

// Блочная форма
(x,y) => {
	return x*y; 
}

// Нельзя переносить стрелочку на новую строку
(x, y)    // Syntax Error
=> x+y; 

(x, y) => // OK 
x+y; 

//Если результатом ф-ии является литерал объекта, необходимо заключать в круглые скобки
(x, y) => ({
	param1: x, 
        param2: y
}); 
```

```js
//1. 
(data) => console.log(data)
//2. 
data => console.log(data)
//3. 
const resValue = courses.find(function(course){
    return course.name === 'a';   
})

const courseValue = courses.find( course => course.name === 'a' )
```

Захватывают this из окружающего контекста

<details>
<summary>Param Arguments </summary> 

```arguments``` объект функции, в который входят параметры функции. 

```js
function sum(a, b){
    
    //console.log(arguments) 
    
    var total = 0; 
    for(let argument of arguments)
        total+=argument; 

    return total; 
}

console.log( sum(2,2) ); 
```

</details>


<details>
<summary> Timers </summary>

> setTimeout(someFunction, delayInMs)

```js
function setNewTimer() {
    console.log('console log')
}

let timerID = setTimeout(setNewTimer, 5000)
```
```js
let timerID = setTimeout(function () {
    console.log('console log')
}, 5000)

clearTimeout(timerID); 
```

> setInterval(someFunction, ms)

```js
function setNewInterval() {
    console.log('set new interval')
}

let timerId = setInterval(setNewInterval, 2000);

//clearInterval(timerId)
```

</details>

### Closures

```js
var collectContainer = function () {
  var food = 'макароны';
  var eatDinner = function () {
    console.log('Поел ' + food);
  };
  return eatDinner;
};

var schoolkid = collectContainer(); 
console.log(schoolkid); 

schoolkid(); 
```

```js
function sayGoodbye() {
    console.log('good bye')

    function sayHello() {
        console.log('hello')
    }

    return sayHello;
}

let saySomething = sayGoodbye(); //good bye
saySomething(); //good bye
                //hello
```

```js
function stopWatch() {
    let startTime = Date.now();

    function delayTime() {
        console.log(Date.now() - startTime);
    }

    return delayTime;
}

let timer = stopWatch(); //инициализация startTime

for (let i = 0; i < 100000; i++) {
    let foo = Math.random() * 1000;
}

timer(); 
```

```js
// Замыкает n внутри себя
function createCulc(n){
    return function(){
        console.log(1000*n) 
    }
}

const calc = createCulc(2); 
calc(); 
```

<details>
<summary> Пример складывание чисел </summary>

```js
function incrementor(n){
    return function(num){
        return num + n; 
    }
}

const addOne = incrementor(2); 
const addTwo = incrementor(2);

console.log(addOne(1)); 
console.log(addTwo(2)); 
```

</details>

<details>
<summary>Пример генерация url</summary>

```js
function generateUrl(domain){
    return function(url){
        console.log(`http://${url}.${domain}`); 
    }
}

const comUrl = generateUrl('com'); 
const ruUrl = generateUrl('ru'); 

console.log(comUrl('google')); 
console.log(ruUrl('yandex')); 
```

</details>

<details>
<summary>Подвязка контекста</summary>

```js
function logPerson(){
    console.log(`Person: ${this.name}, ${this.age}, ${this.job}`); 
}

const person1 = {
    name: 'Miha', 
    age: 22, 
    job: 'Frontend'
}

const person2 = {
    name: 'Elena', 
    age: 19, 
    job: 'SMM'
}

function bind(context, fn){
    return function(...args){
        fn.apply(context, args); 
    }
}

bind(person1, logPerson)(); 
bind(person2, logPerson)(); 
```

</details>

## Currying 

> Higher-order functions

```js
function sayHello() {
    return "Hello, world"
}

function greet(fnMsg) {
    console.log(fnMsg())
}

greet(sayHello)
```

> Function Composition

```js
import { compose, pipe } from 'lodash/fp'

let input = " Javascript "
let output = "<div>" + input.trim() + "</div>";

const trim = str => str.trim();
const wrapInDiv = str => `<div>${str}</div>`
const toLowerCase = str => str.toLowerCase();

//function composition
const result = wrapInDiv(toLowerCase(trim(input)))

//Composing and Piping
const transform = compose(wrapInDiv, toLowerCase, trim)
transform(input)

const piped = pipe(trim, toLowerCase, wrapInDiv);
piped(input)
```

> Currying 

```js
function add(a) {
    return function (b) {
        return a + b
    }
}

const add1 = add(1);
add1(2)

add(1)(3)

const add2 = a => b => a + b

add2(2)(3)
```

```js
import { compose, pipe } from 'lodash/fp'

let input = " Javascript "
let output = "<div>" + input.trim() + "</div>";

const trim = str => str.trim();
// const wrapInDiv = str => `<div>${str}</div>`
const toLowerCase = str => str.toLowerCase();

//currying
//const wrap = (type, str) => `<${type}>${str}</${type}>`
const wrap = type => str => `<${type}>${str}</${type}>`

const piped = pipe(trim, toLowerCase, wrap("div"));
console.log(piped(input))
```

### Функции первого класса. Функции в качестве аргументов

```js
const years = [1956, 1962, 1984, 1988, 2015];

function calcArr(arr, fn) {

    let newArr = [];

    for (let i = 0; i < arr.length; i++) {
        newArr.push(fn(arr[i]))
    }
    return newArr;
}


function calcAge(year) {
    return new Date().getFullYear() - year;
}

function isFullAge(year) {
    let age = calcAge(year)
    return age > 18 ? true : false;
}

const ages = calcArr(years, calcAge);
const fullAge = calcArr(years, isFullAge);

console.log(ages)
console.log(fullAge)
``` 

###  Функции которые возвращают функции

```js
function interViewQuestion(job) {

    switch (job) {
        case 'дизайнер':
            return function (name) {
                console.log(`Расскажи ${name}, что такое UX дизайн?`)
            }
            break;
        case 'программист':
            return function (name) {
                console.log(`Расскажи ${name}, что такое ООП?`)
            }
            break;
        default:
            return function (name) {
                console.log(`Расскажи ${name}, о своей профессии?`)
            }
    }
}

let designer = interViewQuestion('дизайнер')
designer('Mark')
// Каррирование
interViewQuestion('программист')('Andrew')
```

### IIFE - Анонимные самовызывающиеся функции

```js
// Данная конструкция используется для создания новой области видимости и
// и скрыть ее от внешней области видимости. Безопасно располагать переменные и
// они не будут видны во вне и сразу вызвать код на выполнение. 
(function (param) {
    let score = Math.random() * 10;
    console.log(score, param)
})("new param")
```

### IIFE - Анонимные самовызывающиеся функции

```js
// Данная конструкция используется для создания новой области видимости и
// и скрыть ее от внешней области видимости. Безопасно располагать переменные и
// они не будут видны во вне и сразу вызвать код на выполнение. 
(function (param) {
    let score = Math.random() * 10;
    console.log(score, param)
})("new param")
```