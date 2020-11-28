- [Simple Function](https://github.com/uniqcle/JavaScript/wiki/Functions#simple-function)
- [Return Array](https://github.com/uniqcle/JavaScript/wiki/Functions#return-array)
- [Function-expression. Named](https://github.com/uniqcle/JavaScript/wiki/Functions#function-expression-named)
- [Function-expression. Anonymous](https://github.com/uniqcle/JavaScript/wiki/Functions#function-expression-anonymous)
- [Function-expression Immediately Called](https://github.com/uniqcle/JavaScript/wiki/Functions#function-expression-immediately-called)
- [Arrow Function](https://github.com/uniqcle/JavaScript/wiki/Functions#arrow-function)
- ```setTimeout```/```setInterval```
- [Callback](https://github.com/uniqcle/JavaScript/wiki/Functions#callback)
- [Closures](https://github.com/uniqcle/JavaScript/wiki/Functions#closures)

### Simple Function
```javascript
// Создаем переменную с именем msg для хранения сообщения
var msg = 'Подпишитесь на нашу рассылку и получите скидку 10%!';

// Создаем функцию для обновления содержимого элемента
function updateMessage() {
  var el = document.getElementById('message');
  el.textContent = msg;
}

// Вызываем функцию
updateMessage();
```
### Return Array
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
### Function-expression. Named.
```js
function getSize(width, height){
	return width * height; 
}

var size = getSize(2, 3); 
```
### Function-expression. Anonymous
```js
var size = function(width, height){
	return width*height; 
}

var area = size(3, 3); 
```
> Ф-ия выражение не обрабатывается, пока интерпретатор не дойдет до инструкции, в которой она содержится. 
Следовательно нельзя вызвать такую ф-ию прежде, чем интерпретатор ее обнаружит. 
### Function-expression Immediately Called
```js
// Конечные скобки дают команду интерпретатору немедленно вызвать ф-ию
// Внешние скобки гарантируют, что интерпретатор будет тракторвать этот код как выражение
var area = (function(){
	var width = 3; 
	var height = 2; 
	return width * height; 
}() ); 
```
Анонимные ф-ии применяются для работы с кодом, который должен выполниться в рамказ задачи всего один раз, а не многократно вызываться в разных частях сценария. 

Например,

- В качестве аргумента при вызове ф-ии (для вычисления значения этой ф-ии)

- Для присваивания объекту значения свойства

- В обработчиках событий для выполнения задачи, связанной с произошедшим событием

- Для исключения конфликтов между 2-мя сценариями, в которых могут использоваться одноименные переменные

- Используются в качестве обертки вокруг определенного кода. Любые переменные, объявляемые внутри такой анонимной ф-ии, фактически оказываются защищены от переменных из других сценариев, которые могут иметь те же имена. 

### Arrow Function
```js
//JavaScript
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

Захватывают this из окружающего контекста

### ```setTimeout()```/```setInterval()```

### Callback
```js
	function getPosts(cb){
 		var xhr = new XMLHttpRequest(); 
		xhr.open('GET', 'https://jsonplaceholder.typicode.com/posts'); 
		xhr.send();
		xhr.onload = function(e){
			var response = JSON.parse(xhr.response); 
			cb( response );
		}
 	}

 	var btn = document.getElementById('getData');
	btn.addEventListener('click', e =>{
		getPosts(response => {
			console.log(response);
		});
	} );
```
### Closures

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