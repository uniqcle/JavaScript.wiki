Существует 3 способа привязки обработчика к событию. 
- [через код HTML](https://github.com/uniqcle/JavaScript/wiki/on%5Bevent%5D-or-addEventListener()#via-html-onevent--funcname) (не рекомендуется использовать).
- [С помощью задания элементу свойства](https://github.com/uniqcle/JavaScript/wiki/on%5Bevent%5D-or-addEventListener()#elementonevent--funcname) ```on[событие]```
- [С помощью метода](https://github.com/uniqcle/JavaScript/wiki/on%5Bevent%5D-or-addEventListener()#addeventlistener) ```addEventListener()```.
- [Examples](https://github.com/uniqcle/JavaScript/wiki/on%5Bevent%5D-or-addEventListener()#examples)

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
```js
var pullfiles=function(){ 
    // выбираем файловые инпуты на странице
    var fileInput = document.querySelector("#myfiles");
    var files = fileInput.files;
    // кешируем files.length 
    var fl=files.length;
    var i=0;

    while ( i < fl) {
        // локализуем файловую переменную в цикле
        var file = files[i];
        alert(file.name);
        i++;
    }    
}

// привязываем событие изменения input
document.querySelector("#myfiles").onchange=pullfiles;
```
> Если за вызываемой функцией сразу идут скобки интерпретатор сразу же должен выполнить записанный в ней код. Если необходимо чтобы код выполнился после срабатывания события, то скобки не ставятся. 

```js
function checkUsername() {                            // Объявляем функцию
  var elMsg = document.getElementById('feedback');    // Получаем элемент обратной связи
  if (this.value.length < 5) {                        // Если имя пользователя слишком короткое
    elMsg.textContent = 'Имя пользователя должно содержать не менее 5 символов';  // Указываем сообщение
  } else {                                            // Иначе
    elMsg.textContent = '';                           // Сбрасываем сообщение
  }
}

var elUsername = document.getElementById('username'); // Получаем имя, введенное пользователем
elUsername.onblur = checkUsername;  // При выходе элемента из фокуса вызвать функцию checkuserName()
```
> Ключевое слово ```this``` в условной конструкции проверяет сколько символов ввел пользователь. Она работает в большинстве браузеров, т.к они "знают" что ```this``` **относится к элементу на котором произошло событие**. 

### ```addEventListener()```
Наиболее предпочтительным и рекомендуется стандартом.

Метод ```addEventListener```, предназначен для добавления прослушивателя ```(listener)``` определённого события ```(event)``` к элементу и выполнения обработчика ```(callback)``` при его наступлении. Кроме метода ```addEventListener``` есть ещё один метод ```removeEventListener```, который предназначен для выполнения обратного действия, т.е. для удаления прослушивателя.

```js
element.addEventListener(event, callback, phase);
element.removeEventListener(event, callback, phase);
```

Метод addEventListener имеет 3 параметра:

- ```event``` (обязательный) - имя события, на которое Вы хотите подписаться (прослушивать);
- ```callback``` (обязательный) - функция (анонимная или именованная), которая будет выполнять обработку события;
- ```phase``` (не обязательный) - этап, на котором будет перехватываться событие. Данный параметр принимает 2 значения: ```true``` (на этапе погружения (перехвата) события) и ```false``` (на этапе всплытия события). Если данный параметр не указать, то будет использоваться значение false.

#### С помощью анонимной функции
```js
element.addEventListener("click", function {
  //...
});
```
```js
document.addEventListner("click",function() {
  document.body.style.backgroundColor = green;
});
```

#### С помощью именованной функции
```js
element.addEventListener("click", myFunction);
//функция myFunction
function myFunction() {
  //...
}
```
> **Обратите внимание!** при вызове функции **отсутствуют скобки**, так как при их наличии функция выполнилась бы сразу после загрузки страницы, а не в момент интересующего нас события. 
```js
//когда вся страница загрузилась, вызываем нашу функцию pageInit
window.addEventListener( "load", pageInit);
//функция pageInit()
function pageInit() {
  //подписываемся на события
}
```
> Обработчик события, который Вы добавили с помощью метода ```addEventListener()``` можно при необходимости удалить с помощью метода ```removeEventListener()```. Удалить обработчик события можно только в том случае, если он в методе ```addEventListener()``` задан в виде именованной функции. Если Вы задали обработчик в виде анонимной функции в методе ```addEventListener()```, то его удалить с помощью метода ```removeEventListener()``` не получится.

#### Использование параметров
> С обработчиками и слушателями событий нельзя ставить скобки после имени функции. 

> Если требуется сообщить аргументы функции, которая вызывается обработчиком или слушателем событий,ее необходимо "обвернуть" анонимной функцией. 

> Хотя у анонимной функции и есть скобки, она запускается только после срабатывания события. 

> Именованная функция может использовать аргументы, поскольку она выполняется только после вызова анонимной функции. 

```js
el.addEventListener('blur', function(){
  checkUsername(5);
}, false); 
```


### Examples
Обрабатывать события необходимо только после того страница полностью загрузится:
```js
//когда вся страница загрузилась, вызываем нашу функцию pageInit
window.addEventListener( "load", pageInit);
//функция pageInit()
function pageInit() {
  //подписываемся на события
}
```
Вышеприведенный код можно записать более кратко, с помощью анонимной функции:
```js
window.addEventListener( "load", function() {
//подписываемся на события
}
```
Более правильно работать не с событием ```load``` (происходит после полной загрузки страницы), а с событием ```DOMContentLoaded```, которое происходит после того как браузер загрузил документ HTML и построил DOM-дерево. Т.е. для того чтобы работать с DOM-деревом нет необходимости ждать пока загрузятся все ресурсы HTML-страницы достаточно чтобы браузер построил дерево DOM.
```js
//HTML документ загрузился и дерево DOM построено
document.addEventListener( "DOMContentLoaded", pageInit);
//функция pageInit()
function pageInit() {
  //подписываемся на события
}
```
Вышеприведенный код можно записать более кратко, с помощью анонимной функции:
```js
document.addEventListener( "DOMContentLoaded", function() {
  //подписываемся на события
}
```