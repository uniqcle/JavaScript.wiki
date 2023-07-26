
```this``` используется в функциях и объектах. Это то что окружает ф-ию и в каких условиях она вызывается. 

> ### 1. Обычная ф-ия: ```this``` - window, но если ```use strict``` - ```undefined```

```js
//'use strict';

function showThis(a, b) {
    console.log(this) // window

    function sum() {
        console.log(this) // window
        return a + b
    }

    console.log(sum())
}

showThis(3, 4)
```

<details>
<summary> пример. для возвращения свойств объекта window </summary> 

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

Все глобальные переменные также становятся свойствами объекта ```window```. Поэтому когда ф-я находится в глобальном контексте, мы можем обращаться при помощи объекта ```window``` и к глобальным переменным и к др. свойствам этого объекта. 

Здесь ф-я ```showWidth()``` находится в глобальной области видимости, а код ```this.width``` относится к переменной width.
```js
var width = 500; 
var shape = {width: 300}; 
var showWidth = function(){
	document.write(this.width);  // Запишет значение 500
}; 
```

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

</details>

> ### 2. ```this``` в конструкторах и классах - это новый экземпляр объекта. 

```js
function User(name, id) {
    this.name = name;
    this.id = id
    this.hello = function () {
        console.log(`Hello, ${this.name}`)
    }
}
let Ivan = new User('Ivan', 10) 
```

<details>
<summary> пример. методы в объектах </summary>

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

Если бы мы создавали несколько объектов при помощи конструктора объектов (причем у каждой фигуры были бы свои размеры), то ```this``` указывало бы на конкретный экземпляр создаваемого объекта.  При вызове метода ```getArea()``` он рассчитывал бы размеры данного конкретного экземпляра объекта. 

</details>

> ### 3. Контекст у методов объекта - сам объект.  А если вызывается ф-я внутри метода, то контекст теряется - ```undefined```, поэтому используем стрелочн. ф-ию ```() => {}```

```js
const obj = {
    a: 20,
    b: 15,
    sum: function () {
        console.log(this) // obj

        function shout() {
            console.log(this) // undefined
        }
        shout();
    }
}

obj.sum()
```

<details> 
<summary> пример. вариант со стрелочной ф-ей (при потере контекста) </summary> 

```js
const objArrow = {
    a: 20,
    b: 15,
    sum: function () {
        console.log(this) // obj

        const shout = () => {
            console.log(this) // obj
        }
        shout();
    }
}

objArrow.sum()
```

</details>

> ### Потеря контекста

Пример с обработчиком событий. При передаче ```callback``` контекст теряется. 

```js
btn.addEventListener('click', function () {
    // button. сам элемент, на кот. произошло событие. this = event.target
    console.log(this) 
    this.style.backgroundColor = 'red'
})

btn.addEventListener('click', () => {
    // undefined. Со стрелочн. ф-ей контекс вызова теряется. Поэтому используют e.target
    console.log(this) 
    this.style.backgroundColor = 'red'
})
```

> Проблема. ```this``` внутри функций ```callback``` ссылается на ```window```, а не на объект который нам нужен.

```js
var obj = {
    objName: "Object with array",
    numbers: [10, 15, 25, 05],
    value: 100,
    increaseArrayOnValue: function () {
        this.numbers.forEach(function (item) {
            console.log(this); // Window
            console.log(item); // 15
            console.log(this.value); // undefined
            console.log(item + this.value); // NaN
        })
    }
}

obj.increaseArrayOnValue();
```

<details>
<summary> 1-й вариант решения: Сохраняем this в that </summary>

```js
var obj = {
    objName: "Object with array",
    numbers: [10, 15, 25, 05],
    value: 100,
    increaseArrayOnValue: function(){
        var that = this;
        this.numbers.forEach(function(item){
            console.log(that);
            console.log(item); // 15
            console.log(that.value); // undefined
            console.log(item + that.value); // NaN
        })
    }

}
obj.increaseArrayOnValue();
```

</details>

<details>
<summary> 2-й вариант решения: Привязка контекста через bind() </summary>

```js
var obj = {
    objName: "Object with array",
    numbers: [10, 15, 25, 05],
    value: 100,
    increaseArrayOnValue: function () {

        this.numbers.forEach(function (item) {
            console.log(this); // Window
            console.log(item); // 15
            console.log(this.value); // undefined
            console.log(item + this.value); // NaN
        }.bind(this))

    }

}
obj.increaseArrayOnValue();
```

</details>

<details>
<summary> 3-й вариант решения: Используем стрелочную ф-и </summary>

```js 
var obj = {
    objName: "Object with array",
    numbers: [10, 15, 25, 05],
    value: 100,
    increaseArrayOnValue: function () {
        this.numbers.forEach((item)=>{
            console.log(this); // obj
            console.log(item); // 15
            console.log(this.value); // 100
            console.log(item + this.value); // 115
        })
    }
}
obj.increaseArrayOnValue();
```

</details> 

```



> ### 5. ```() => {}``` у стрелочн. ф-ии нет своего контекста вызова.  Берет у своего родителя

```js
const objArrow = {
    a: 20,
    b: 15,
    sum: function () {
        console.log(this) // objArrow

        const shout = () => {
            console.log(this) // objArrow
        }
        shout();
    }
}

objArrow.sum() 
```

<details>
<summary> пример. стрелочные функции и this </summary>

```js
/* ------------------------- ES5 ----------------------------------*/
var objectOne = {
    objectName: "Object One",
    sayHi: function(){
        console.log("-----------------");
        console.log(this);
        console.log(this.objectName); // Object One
        console.log("-----------------");

        function printToConsole(){
            console.log("-----------------");
            console.log(this);
            console.log(this.objectName);  // undefined
            console.log("-----------------");
        }

        printToConsole();
    }
}

objectOne.sayHi();

/* ------------------------- ES6 ----------------------------------*/
 
var objectOne = {
    objectName: "Object One",
    sayHi: function () {
        console.log("-----------------");
        console.log(this);
        console.log(this.objectName); // Object One
        console.log("-----------------");

        const printToConsole = () => {
            console.log("-----------------");
            console.log(this);
            console.log(this.objectName); // Object One
            console.log("-----------------");
        }
        printToConsole();
    }
}

objectOne.sayHi();
``` 

</details>

<details>
<summary> Примеры контекста this в стрелочных ф-х </summary> 

```js
/* --------------------------- Пример 1 ----------------------------- */

var objectOne = {
    objectName: "Object One",
    sayHi: () => {
        console.log(this); // Window
        console.log(this.objectName); // undefined
    }
}

objectOne.sayHi();


/* --------------------------- Пример 2 ----------------------------- */
 
var objectOuter = {
    objectName: "Outer object",
    someAction: function(){

        console.log(this); // objectOuter

        var objectOne = {
            objectName: "Object One",
            sayHi: () => {
                console.log(this); // objectOuter
                console.log(this.objectName); // "Outer object"
            }
        }
        objectOne.sayHi();

    }
}
objectOuter.someAction();
```

</details>

``` 
```
Выводы:
1) Синтаксис стрелочной функции:
() => {}

2) Сокращенный синтаксис стрелочной функции:
() => return value or expression;

3) Стрелочная функция не имеет своего this, а заимствует его из окружения первой нормальной функции, 
метода или объекта в котором находится.

4) Алгоритм поиска определения this для стрелочной функции:

1. Идем вверх до первой нормальной функции (метода или объекта)
2. Смотрим в каком окружении находится эта функция (метод или объект)
3. this "ссылается" на это окружение
 

Стрелочные функции особенные:
у них нет своего «собственного» this. Если мы используем this внутри стрелочной функции, 
то его значение берётся из внешней «нормальной» функции.

Внутри стрелочной функции нет своего this.
this в стрелочной функции - делит this с окружением первой нормальной родительской функции.

1. Идем вверх до первой нормальной функции (метода или объекта)
2. Смотрим в каком окружении находится эта функция (метод или объект)
3. this "ссылается" на это окружение

1. Идем вверх до первой нормальной функции (метода или объекта)
2. Смотрим в каком окружении находится эта функция (метод или объект)
3. this "ссылается" на это окружение
``` 

> ### 5. Ручное привязка контекста ```this```: ```call```, ```apply```, ```bind```

```js
function sayName(surname) {
    console.log(this)
    console.log(this.name + ' ' + surname)
}

const user = {
    name: 'John'
}

// просто связывает и вызывает
sayName.call(user, 'Smith')
sayName.apply(user, ['Smith'])

// создает новую ф-ию, связанную с новым контекстом
const justSay = sayName.bind(user);
justSay('Smith')
```


> ### ```call```, ```apply```, ```bind``` - привязка/переопределение контекста

```js
// this всегда ссылается на тот объект, который вызвал этот метод
const john = {
    name: 'Андрей',
    age: 39,
    job: 'программист',
    sayHello: function (style, timeOfDay) {

        if (style === 'formal') {
            console.log(`Добрый ${timeOfDay}, дамы и господа! Меня зовут ${this.name}. Мне ${this.age}. 
                         Я работаю ${this.job}`)
        }
        if (style === 'friendly') {
            console.log(`Здарова, ребята! Отличный ${timeOfDay}! Я ${this.name}. Мне ${this.age}. Я ${this.job}`)
        }
    }
}

john.sayHello('formal', 'утро');
john.sayHello('friendly', 'день');

mary = {
    name: 'Мария',
    age: 37,
    job: 'дизайнер'
}

// метод call() 
// в первый аргумент call передается новый контекст для this, 
// остальные аргументы передаются "как есть"
john.sayHello.call(mary, 'formal', 'вечер')

//метод apply()
// аналогичен методу call(), но все аргументы передаются массивом
john.sayHello.apply(mary, ['friendly', 'утро'])

// метод bind
// создает копию ф-ии, с привязкой к контексту и устанавливает значения для аргументов
const johnFriendly = john.sayHello.bind(john, 'friendly') // по-умолч. аргументы
johnFriendly('утро')

const maryFormal = john.sayHello.bind(mary)
maryFormal('formal', 'вечер')

john.sayHello.bind(mary)('friendly', 'день')
```


<details> 
<summary> call() </summary>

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

</details>

<details>
<summary> apply() </summary>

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

</details>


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
