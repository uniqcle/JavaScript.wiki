### Простая функция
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
### Возврат массива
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
### Функция-выражение. Именованная.
```js
function getSize(width, height){
	return width * height; 
}

var size = getSize(2, 3); 
```
### Функция-выражение. Анонимная.
```js
var size = function(width, height){
	return width*height; 
}

var area = size(3, 3); 
```
> Ф-ия выражение не обрабатывается, пока интерпретатор не дойдет до инструкции, в которой она содержится. 
Следовательно нельзя вызвать такую ф-ию прежде, чем интерпретатор ее обнаружит. 
### Немедленно вызываемая функция-выражение
```js
// Конечные скобки дают команду интерпретатору немедленно вызвать ф-ию
// Внешние скобки гарантируют, что интерпретатор будет тракторвать этот код как выражение
var area = (function(){
	var width = 3; 
	var height = 2; 
	return width * height; 
}() ); 
```