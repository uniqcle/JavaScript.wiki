- [Function Declaration](https://github.com/uniqcle/JavaScript/wiki/Functions#function-declaration)
- [Function-expression](https://github.com/uniqcle/JavaScript/wiki/Functions#function-expression) ```Named```, ```Anonymous```, ```Immediately Called```
- [Arrow Function](https://github.com/uniqcle/JavaScript/wiki/Functions#arrow-function) ```()=>{}```
- [Timers](https://github.com/uniqcle/JavaScript/wiki/Functions#timers)
- [Closures](https://github.com/uniqcle/JavaScript/wiki/Functions#closures)
- [Arguments](https://github.com/uniqcle/JavaScript/wiki/Functions#arguments)
- [Currying ](https://github.com/uniqcle/JavaScript/wiki/Functions#currying)
- [Getters/Setters Methods](https://github.com/uniqcle/JavaScript/wiki/Functions#getterssetters-methods)
- [Try/Catch](https://github.com/uniqcle/JavaScript/wiki/Functions#trycatch) ```throw new Error() try{...} catch(e){...}```
- [Array/Object Destructuring](https://github.com/uniqcle/JavaScript/wiki/Functions#arrayobject-destructuring-spread-rest) ```Spread```, ```Rest```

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
Анонимные ф-ии применяются для работы с кодом, который должен выполниться в рамках задачи всего один раз, а не многократно вызываться в разных частях сценария. 

Например,

- В качестве аргумента при вызове ф-ии (для вычисления значения этой ф-ии)

- Для присваивания объекту значения свойства

- В обработчиках событий для выполнения задачи, связанной с произошедшим событием

- Для исключения конфликтов между 2-мя сценариями, в которых могут использоваться одноименные переменные

- Используются в качестве обертки вокруг определенного кода. Любые переменные, объявляемые внутри такой анонимной ф-ии, фактически оказываются защищены от переменных из других сценариев, которые могут иметь те же имена. 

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

### Timers 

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

## Arguments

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

## Array/Object Destructuring ```...spread```, ```...rest```

```Деструктуризация (destructuring assignment)``` – особый синтаксис присваивания, при котором можно присвоить массив или объект сразу нескольким переменным. 

> Variable Destructuring

```js
let a = 13; 
let b = 27; 

[a, b] = [b, a]; 
console.log(a, b) //27 13 Раньше чтобы поменять переменные нужна была 3-яя
```

> Array Destructuring

```js
let [age, height, grade] = [16, 178, 10]; 

console.log(age);  //16
console.log(height); //170
console.log(grade); //[ 'adf', 'zzz', 123 ]
```

<details>
<summary>rest example</summary>

```js
const alphabet = ['A', 'B', 'C', 'D', 'E', 'F']; 
const numbers = ['1', '2', '3', '4', '5', '6']; 

//deprecated old
// const a = alphabet[0]; 
// const b = alphabet[1]; 

//new
const [a, b, c, ...rest] = alphabet; 

console.log(a, b, c, rest); //A B C [ 'D', 'E', 'F' ]
```

</details>


<details>
<summary>Combine arrays</summary>

```js
//const newArr = alphabet.concat(numbers);  //deprecated
const newArr = [...alphabet, ...numbers];

console.log(newArr); //['A', 'B', 'C', 'D', 'E', 'F', '1', '2', '3', '4', '5', '6' ]
```

</details>

<details>
<summary>Destructuring in functions</summary>

```js
function sumAndMultiply(a,b){
    return [a+b, a*b ]
}

const [sum, multiply, division = 'no division'] = sumAndMultiply(2,3); 

console.log(sum, multiply, division); //5 6 no division
```

</details>

> Object Destructuring

```js
const objForDestruct = {name : "Player1", x: 50, y: 40} 
const {name: playerName, x: playerX, y: playerY} = {name : "Player1", x: 50, y: 40}; 

console.log( playerName, playerX, playerY ) //Player1 50 40
```

<details>
<summary>Destructuring in objects</summary>

```js
const personOne = {
    name: 'Kyle', 
    age: 24, 
    address: {
        city: 'Somewhere', 
        state: 'One of them'
    }
}

const personTwo = {
    name: 'Sally', 
    age: 32, 
    favoriteFood: 'lemon', 
    address: {
        city: 'Somewhere else', 
        state: 'Another one of them'
    }
}

const {name: firstName, age, favoriteFood = 'Rice', ...rest} = personOne; 
const {name: secondName, address: {city} } = personTwo

console.log(firstName, age, favoriteFood, rest); //Sally 32 lemon { address: { city: 'Somewhere else', state: 'Another one of them' } }
console.log(secondName, city) //Sally Somewhere else
```

</details>

<details>
<summary>Combining objects</summary>

```js
const personOne = {
    name: 'Kyle', 
}

const personTwo = {
    name: 'Sally', 
    age: 32, 
    favoriteFood: 'lemon', 
    address: {
        city: 'Somewhere else', 
        state: 'Another one of them'
    }
}


const personThree = {...personOne, ...personTwo}

// {
//     name: 'Sally',
//     age: 32,
//     favoriteFood: 'lemon',
//     address: { city: 'Somewhere else', state: 'Another one of them' }
//   }
```

</details>

<details>
<summary>Desctructing objects in functions </summary>

```js

const personTwo = {
    name: 'Sally', 
    age: 32, 
    favoriteFood: 'lemon', 
    address: {
        city: 'Somewhere else', 
        state: 'Another one of them'
    }
}

//without Destructuring
function printUser(user){
    console.log( `Name is : ${user.name}. Age is ${user.age}. Food is ${user.favoriteFood}`); 
}

printUser(personTwo); //Name is : Sally. Age is 32. Food is lemon

//Desctructing
function printUser({name, age, favoriteFood}){
    console.log( `Name is : ${name}. Age is ${age}. Food is ${favoriteFood}`);
}
    
printUser(personTwo); //Name is : Sally. Age is 32. Food is lemon
```

</details>

### Getters/Setters Methods

```js
const person = {
    name: 'Andrey', 
    lastName: 'Anuchkin', 
    fullName: function(){
        return this.name + ' ' + this.lastName
    }, 
    get fullNameSample() { //ES 6
        return this.name + ' ' + this.lastName; 
    }, 
    set fullNameSample(value){
        const parts = value.split(' '); 
        this.name = parts[0]; 
        this.lastName = parts[1]
    }
}; 

console.log( `${person.name} ${person.lastName}`); 

person.fullNameSample = 'John Doe'; // set

console.log (person.fullNameSample );  // get
```

## Try/Catch

```js
const person = {
    firstName: 'Andrey',
    lastName: 'Anuchkin',
    age: 36,
    get info(){
        return `${this.firstName} ${this.lastName} ${this.age}`
    }, 
    set info(string) {
        if( typeof string !== 'string')
            throw new Error('Value is not a string!')
        
        const arr = string.split(' ');

        if(arr.length !== 3)
            throw new Error('Enter First, Last Name and Age'); 

        this.firstName = arr[0];
        this.lastName = arr[1]
        this.age = arr[2]
    }
}


try {
    person.info = 'Andrey Anuchkin 27';
} catch(e){
    console.error( e );  
}
```