* [Keyword ```this```](https://github.com/uniqcle/JavaScript/wiki/Keyword-this-in-Object#keyword-this)
* [Changing ```this```](https://github.com/uniqcle/JavaScript/wiki/Keyword-this-in-Object#changing-this)
  - [```.call()```](https://github.com/uniqcle/JavaScript/wiki/Keyword-this-in-Object#call)
  - [```.apply()```](https://github.com/uniqcle/JavaScript/wiki/Keyword-this-in-Object#apply)
  - [```.bind()```](https://github.com/uniqcle/JavaScript/wiki/Keyword-this-in-Object#bind)


## Keyword ```this```

```this``` используется в функциях и объектах. Его значение зависит от того, где объявляется функция. Всегда указывает на один объект, которым оперирует функция. 

### Function in Global Scope

Когда ф-я создается на верхнем уровне сценария (т.е не внутри др. объекта или ф-ии), она находится в глобальной области видимости или глобальный контекст. 
По умолч. таким контекстом является объект window, т.е оперирует объектом окна. 
```js
//Здесь this применяется для возвращения свойств объекта window
function windowSize(){
	var width = this.innerWidth; 
	var height = this.innerHeight; 
	return [height, width];
}
```
### Variables in Global Scope 

Все глобальные переменные также становятся свойствами объекта ```window```. Поэтому когда ф-я находится в глобальном контексте, мы можем обращаться при помощи объекта ```window``` и к глобальным переменным и к др. свойствам этого объекта. 

Здесь ф-я ```showWidth()``` находится в глобальной области видимости, а код ```this.width``` относится к переменной width.
```js
var width = 500; 
var shape = {width: 300}; 
var showWidth = function(){
	document.write(this.width);  // Запишет значение 500
}; 
```
### Methods in Object

Когда ф-я определяется внутри объекта, она становится методом. В методе ```this``` указывает на объект, к которому она принадлежит
```js
// Метод getArea() находится внутри объекта shape, 
// поэтому this указывает на этот объект shape, в котором содержится этот метод
var shape = {
	width: 600, 
	height: 400, 
	getArea: function(){
		return this.width * this.height; // Равноценно shape.width * shape.height
	}
}; 
```
Если бы мы создавали несколько объектов при помощи конструктора объектов (причем у каждой фигуры были бы свои размеры), то ```this``` указывало бы на конкретный экземпляр создаваемого вами объекта.
При вызове метода ```getArea()``` он рассчитывал бы размеры данного конкретного экземпляра объекта. 

### Function-Expression in Object

Если именованная ф-я определяется в глобальном области видимости, а затем используется как метод объекта, ```this``` указывает на тот объект, в котором содержится этот метод.
```js
// Ф-я выражение showWidth() присваивается как метод объекта
var width = 500; 
var shape = {width: 300}; 

var showWidth = function(){
	document.write(this.width);
}; 
// Указывает, что ф-я showWidth() используется как метод объекта shape.
// Метод получает другое имя getWidth()
shape.getWidth = showWidth; 
// При вызове метода getWidth(), хотя он и используется ф-ю showWidth(), 
// this теперь указывает на объект shape, а не на глобальный контекст. 
// На страницу запишется  300
shape.getWidth(); 
```

<details>
<summary>this keyword </summary>

> method - object

```js
const video = {
    title: 'a', 
    play(){
        console.log(this)
    }
}
video.stop = function(){
    console.log('this')
}

video.stop(); // { title: 'a', play: [Function: play], stop: [Function (anonymous)] }
video.play(); // { title: 'a', play: [Function: play], stop: [Function (anonymous)] }
```

> function - global (window, global)

```js
function playVideo(){
    console.log(this)
}

playVideo(); //global object Window
```

> constructor function

```js
function Video(title){ 
    this.title = title; 
    console.log(this)
}

//new creates {} empty object
const v = new Video('a') //Video { title: 'a' }
```

> this in callback functions are global

```js
const video = {
    title: 'a', 
    tags: ['a', 'b', 'c'], 
    showTags(){
        this.tags.forEach((tag)=>{
            console.log(this.title, tag);
        }, this);
    }
}

video.showTags(); 
```

</details>

## Changing ```this```

```js
function playVideo(a=1, b=2){
    console.log(a, b); 
    console.log(this) //widnow object
}

 
playVideo.call({title: 'Mosh'}, 3, 4);
playVideo.apply({title: 'Mosh'}, [5,6]) 
playVideo.bind({ title: 'Mosh' })(7,8); 
//another solution bind
const fn = playVideo.bind({title: 'Mosh'}); 
fn(); 

playVideo(); 
```

### ```.call()```

```js
const person = {
    name: 'Andrey', 
    age: 22
}

function logInfo(phone, email){
    console.log(`Имя: ${this.name}, Телефон: ${phone}, Email: ${email}`); 
}

function call(fn, context, ...args){
	 const uniqID = Date.now().toString(); 
	 context[uniqID] = fn; 
	 const result = context[uniqID](...args); 
	 delete context[uniqID]
	 return result; 
}; 

call(logInfo, person, '234234', 'uniqcle@yandex.ru'); 
```

### ```.apply()```

```js
const person = {
    name: 'Andrey', 
    age: 22
}

function logInfo(phone, email){
    console.log(`Имя: ${this.name}, Телефон: ${phone}, Email: ${email}`); 
}

function apply(fn, context, args){
	 const uniqID = Date.now().toString(); 
	 context[uniqID] = fn; 
	 const result = context[uniqID](...args); 
	 delete context[uniqID]
	 return result; 
}; 

apply(logInfo, person, ['234234', 'uniqcle@yandex.ru']); 
```

### ```.bind()```

<details>
<summary> Варианты реализации bind </summary>

```js
const person = {
    name: 'Andrey', 
    age: 22
}

function logInfo(phone, email){
    console.log(`Имя: ${this.name}, Телефон: ${phone}, Email: ${email}`); 
}
// demo
logInfo.bind(person)('234234', 'uniqcle@yandex.ru'); 
logInfo.bind(person, '234234' )( 'uniqcle@yandex.ru'); 
logInfo.bind(person, '234234', 'uniqcle@yandex.ru' )();

//1. Простой

function bind(fn, context, ...rest){
    return fn.bind(context, ...rest); 
}

bind(logInfo, person)('234234', 'uniqcle@yandex.ru'); 
bind(logInfo, person, '234234')('uniqcle@yandex.ru');
bind(logInfo, person, '234234', 'uniqcle@yandex.ru')(); 


// 2. Без встроенных методов

function bind(fn, context, ...rest){
    return function(...args){
        const uniqID = Date.now().toString(); 
        context[uniqID] = fn; 
        const result = context[uniqID](...rest.concat(args)); 
        delete context[uniqID]
        return result; 
    }
}

bind(logInfo, person)('234234', 'uniqcle@yandex.ru'); 
bind(logInfo, person, '234234')('uniqcle@yandex.ru');
bind(logInfo, person, '234234', 'uniqcle@yandex.ru')(); 


// 3. ES 5

function bind(fn, context){
    const rest = Array.prototype.slice.call(arguments, 2); 
    return function(){
        const args = Array.prototype.slice.call(arguments)
        fn.apply(context, rest.concat(args)); 
    }
}

bind(logInfo, person)('234234', 'uniqcle@yandex.ru'); 
bind(logInfo, person, '234234')('uniqcle@yandex.ru');
bind(logInfo, person, '234234', 'uniqcle@yandex.ru')(); 

//4. ES6
function bind(fn, context, ...rest){
    return function(...args){
        fn.call(context, ...rest.concat(args)); 
    }
}

bind(logInfo, person)('234234', 'uniqcle@yandex.ru'); 
bind(logInfo, person, '234234')('uniqcle@yandex.ru');
bind(logInfo, person, '234234', 'uniqcle@yandex.ru')(); 
```

</details>

<details>
<summary> example call, apply, bind </summary> 

```js
function sayHello(){
    console.log('Hello, ', this); 
}

const person = {
    name: 'Fedor', 
    surname: 'Vladilen', 
    hello: sayHello, 
    helloWindow: sayHello.bind(window), //передаем контекст this из глобально. области
    helloThis: sayHello.bind(this), 
    logInfo: function(job, phone){
        console.group(`${this.name} info`); 
        console.log(`Name is ${this.name}`);
        console.log(`Surname is ${this.surname}`);  
        console.log(`Phone is ${phone}`);
        console.log(`Job is ${job}`) 
        console.groupEnd(); 
    }
}

const lena = {
    name: 'Elena', 
    surname: 'Viktorovna'
}

// .bind() Передаем контекст другого объекта
const fnLenaLog = person.logInfo.bind(lena)('Frontend', '324234');
fnLenaLog;  

const fnLenaLog = person.logInfo.bind(lena);
fnLenaLog('Frontend', '324234'); 
 
// или так
const fnLenaLog = person.logInfo.bind(lena, 'Frontend', '324234');
fnLenaLog();  

//.call() вызывать можно сразу с параметрами
const fnLenaLog = person.logInfo.call(lena, 'Frontend', '324234');
fnLenaLog;  

//.apply() 2-й аргумент массив
const fnLenaLog = person.logInfo.apply(lena, ["Frontend", "23423423"]); 
fnLenaLog; 
```

</details>

<details>
<summary>function Circle(radius) </summary>

```js
function Circle(radius){
    this.radius = radius; 
    this.draw = function(){
        console.log('drawing')
    }
}

Circle.call({}, 1);  // new Circle(1); 
Circle.apply({}, [1, 2, 3, 4])

const another = new Circle(2); 
```

</details>


<details>
<summary> example call, apply, bind </summary>

```js
const elem = document.querySelector('.b-1');
const elem2 = document.querySelector('.b-2');
```

>  CALL

```js
//elem.onclick = test; 

function test(color){
    this.style.background = color; 
}

// test.call(elem); Вызываем ф-ию и передаем контекст

elem2.addEventListener("click", function(){
    test.call(elem, 'orange'); // аргументы передаем списком
}); 
```

> APPLY

```js
elem2.addEventListener("click", function(){
     test.apply(elem, ['orange']); // аргументы передаем массивом
 }); 
```

> BIND привязываем контекст и создаем новый экземпляр ф-ии

```js
const a = test.bind(elem, 'orange'); 
const b = test.bind(elem2, 'green'); 

elem.onclick = a; 
elem2.onclick = b; 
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
