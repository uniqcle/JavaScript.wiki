Существует 3 способа привязки обработчика к событию. 
- [через код HTML](https://github.com/uniqcle/JavaScript/wiki/on%5Bevent%5D-or-addEventListener()#via-html-onevent--funcname) (не рекомендуется использовать).
- [С помощью задания элементу свойства](https://github.com/uniqcle/JavaScript/wiki/on%5Bevent%5D-or-addEventListener()#elementonevent--funcname) ```on[событие]```
- [С помощью метода](https://github.com/uniqcle/JavaScript/wiki/on%5Bevent%5D-or-addEventListener()#addeventlistener) ```addEventListener()```.

### via HTML ```on[event] = funcName()```
```js
<button onclick="myFunction()" value="Демонстрация события click">
<script>
//функция, которая будет вызываться при наступлении события click у указанного элемента
function myFunction() {
alert('Событие click');
}
</script>
```
> Использовать не рекомендуется, т.к. он не только загромождает код HTML, но и имеет ограничения связанные с использованием объекта event, ключевого слово this и др.

### ```element.on[event] = funcName();```
Осуществляется через код JavaScript с помощью задания элементу свойства on[событие]. Основной принцип данного метода заключается в следующем:

1. Найти элемент (объект) в DOM-дереве, на событие которого Вы хотите подписаться.
2. Добавить найденному объекту свойство, которое должно иметь следующий вид: on[событие]

#### с помощью безымянной функции
```js
<button id="myBtn" value="Демонстрация события click">
<script>
//в качестве обработчика события будем использовать безымянную функцию:
document.getElementById("myID").onclick = function {
  alert("Событие click");
}
</script>
```

#### С помощью функции
```js
//Найти элемент на событие, которого Вы хотите подписаться
var myButton = document.getElementById("myButton");
//добавить к объекту свойство, имеющее имя on[событие]
//при наступлении события click выполняется функция myFunction
myButton.onclick = myFunction;
//функция myFunction
function myFunction() {
  //код функции
  //...
}
```

### ```addEventListener()```
Наиболее предпочтительным и рекомендуется стандартом.

Метод ```addEventListener```, предназначен для добавления прослушивателя ```(listener)``` определённого события ```(event)``` к элементу и выполнения обработчика ```(callback)``` при его наступлении. Кроме метода ```addEventListener``` есть ещё один метод ```removeEventListener```, который предназначен для выполнения обратного действия, т.е. для удаления прослушивателя.

```js
element.addEventListener(event, callback, phase);
element.removeEventListener(event, callback, phase);
```