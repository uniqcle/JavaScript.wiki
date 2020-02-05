- [Properties of ```event``` Object](https://github.com/uniqcle/JavaScript/wiki/Event-Object#properties-of-event-object)
- [Additional Properties of ```event``` Object](https://github.com/uniqcle/JavaScript/wiki/Event-Object#additional-properties-of-event-object)
- [Change Behavior By Default](https://github.com/uniqcle/JavaScript/wiki/Event-Object#change-behavior-by-default) ```preventDefault()```, ```stopPropagation()```, ```return false```
- [Event Delegation](https://github.com/uniqcle/JavaScript/wiki/Event-Object#event-delegation)
- [On which element the event occurred](https://github.com/uniqcle/JavaScript/wiki/Event-Object#on-which-element-the-event-occurred)

При срабатывании события, в объекте ```event``` можно найти информацию:
- На каком элементе произошло событие ```target```
- Какая клавиша была нажата при событии ```keypress```
- В какой части области просмотра был сделан щелчок и произошло событие ```click```

Объект ```event``` сообщается любой функции, занимающейся обработкой или слушанием событий. 

> Если требуетя передать аргументы именованной функции, то объект ```event``` сначала будет передан анонимной функции обертке. 

<details> 
<summary> Слушатель событий, не имеющий параметров </summary> 

```js
function checkUsername(e){
  var target = e.target; 
}

var el = document.getElementById('username');
el.addEventListener('blur', checkUsername, false); 
```

</details>


<details> 
<summary> Слушатель событий с параметрами </summary> 

```js
function checkUsername(e, minLength){
var target = e.target;
}

var el = document.getElementById('username');
el.addEventListener('blur', function(e){
checkUsername(5); 
}, false); 
```

</details>

### Properties of ```event``` Object:

| Свойство  |     Значение    |   
|----------|:-------------:|  
| ```target``` | Цель события (тот элемент, с кот. происходит взаимодействие) |
| ```type``` | Тип сработавшего события |
| ```cancelable``` | Возможность или невозможность отмены того поведения, кот. задано по умолч. |
| ```currentTarget``` | DOM-элемент, который вызвал обработчик события. |
| ```eventPhase``` | число, показывающее на каком этапе произошло событие (1 - этапе погружения (перехвата), 2 - на цели, 3 - на этапе всплытия). |
| ```timestamp``` | число (дата), когда произошло событие |
| ```bubbles``` | возвращает логическое значение, указывающее может ли данное событие всплывать |
| ```defaultPrevented``` | проверяет можно ли вызвать метод ```preventDefault()``` для данного события. |
| ```view``` | возвращает ссылку на объект window, в котором произошло событие. |

### Additional Properties of ```event``` Object
<details> 
<summary> Свойства объекта event, предназначенные для получения дополнительной информации о событиях, связанных с клавиатурой и мышью </summary> 

| Метод  |     Значение    |   
|----------|:-------------|  
| ```which``` (для мыши) | возвращает число, указывающее, какая кнопка мыши была нажата (1 - левая кнопка, 2 - средняя кнопка, 3 - правая кнопка). Это свойство в основном используется вместе с событием ```mousedown```. Данное свойство может использоваться для получения дополнительной информации о событие, связанном с нажатием кнопки мыши. |
| ```button``` (для мыши) | возвращает число, указывающее, какая кнопка мыши была нажата. Данное свойство может использоваться для получения дополнительной информации о событие, связанном с нажатием кнопки мыши. |
| ```clientX```, ```clientY``` (для мыши) | возвращают информацию о положении курсора (```clientX``` - горизонтальная координата, ```clientY``` - вертикальная координата) относительно левого верхнего угла клиентской области. |
| ```screenX```, ```screenY``` (для мыши)  | возвращают информацию о положении курсора (```screenX``` - горизонтальная координата, ```screenY``` - вертикальная координата) относительно левого верхнего угла экрана. |
| ```detail``` (для мыши) | возвращает число, указывающее сколько раз была нажата кнопка мыши в некоторой области за короткий промежуток времени. |
| ```altKey```, ```ctrlKey```, ```metaKey```, ```shiftKey``` (для мыши и клавиатуры) | получение дополнительной информации о том была ли нажата соответствующая клавиша ```alt```, ```ctrl```, ```meta``` и ```shift``` в тот момент когда произошло событие. |
| ```relatedTarget``` (для мыши) | Например, свойство ```relatedTarget``` (для мыши) может быть использовано для получения дополнительной информации о событиях mouseover или mouseout. Для события ```mouseover```: свойство ```target``` - указывает на элемент, который сейчас находится под курсором; а свойство ```relatedTarget``` - на элемент с которого курсор пришёл.  Для события ```mouseout```: свойство ```target``` - указывает на элемент с которого курсор пришёл; а ```relatedTarget``` (для мыши) - на элемент, который сейчас находится под курсором. |
| ```charCode``` (для клавиатуры) | возвращает код символа ```Unicode``` нажатой клавиши (для события ```keypress```). Если данное свойство использовать для получения дополнительной информации о событиях ```keydown``` или ```keyup```, то оно всегда вернёт "0". |
| ```keyCode```, ```which``` (для клавиатуры) | возвращает код символа ```Unicode``` (для события ```keypress```) или код ключа ```Unicode``` (для событий ```keydown``` и ```keyup```). |

```js
//При перемещении мыши (событие mousemove) по веб-странице, вывести координаты курсора в элемент, имеющий id="myP".
<p id="myP"></p>
document.addEventListener("DOMContentLoaded",function() {
  document.addEventListener("mousemove", function(event) {
    var myP = document.getElementById("myP");
    var X = event.clientX;
    var Y = event.clientY;
    myP.textContent = "X = " + X + "; Y = "+ Y;
  }, false);
},false);  
```

</details> 

<details> 
<summary> Использование слушателей событий с объектом event </summary>

```js
function checkLength(e, minLength) {         // Объявляем функцию
  var el, elMsg;                             // Объявляем переменные
  if (!e) {                                  // Если объект event не существует
    e = window.event;                        // Используем код отката для старых версий IE 
  }
  el = e.target || e.srcElement;             // Получаем цель события
  elMsg = el.nextSibling;                    // Получаем следующий смежный элемент этого элемента

  if (el.value.length < minLength) {         // Если текст слишком короткий – задаем сообщение
    elMsg.innerHTML = 'Имя пользователя должно содержать не менее ' + minLength + ' символов';
  } else {                                   // Иначе
    elMsg.innerHTML = '';                    // Сбрасываем сообщение
  }
}

var elUsername = document.getElementById('username');// Получаем имя, введенное пользователем
if (elUsername.addEventListener) {           // Если слушатель событий поддерживается
  elUsername.addEventListener('blur', function(e) {  // Событие blur
    // ПРИМЕЧАНИЕ: Используется функция checkLength(), а не checkUsername()
    checkLength(e, 5);                             // Вызываем функцию checkLength()
  }, false);                                       // Захватываем на этапе всплывания
} else {                                           // Иначе
  elUsername.attachEvent('onblur', function(e) {   // Код отката для IE: onblur
    // ПРИМЕЧАНИЕ: Используется функция checkLength(), а не checkUsername()
    checkLength(e, 5);                             // Вызываем функцию checkLength()
  });
}
```

</details> 

### Change Behavior By Default

#### ```preventDefault()```
Отменить стандартное действие браузера, если это конечно возможно. Например, оставить пользователя на странице в случае нажатия на ссылке или отправке формы. 
```js
element.addEventListener("click", function(event) {
  ...
  if(event.preventDefault){
    event.preventDefault(); 
  } else {
    event.returnValue = false; // IE 5-8
  }
}, false);
```

#### ```stopPropagation()```
Предотвратить всплытие события (пузырька). Обработав событие на одном элементе, вы, возможно, захотите предотвратить всплывание этого события вверх по дереву элементов, к предкам
(особенно если на элементах-предках установлены свои обработчики, реагирующие на аналогичные события). 

```js
if(event.stopPropogation){
  event.stopPropogation(); 
} else {
  event.cancelBubble = true; 
}
```

#### ```return false;```

Применение обоих методов сразу. Отменяет поведение элемента, заданное по умолч., а также препятствует дальнейшему всплыванию событию и захвату его на вышестоящих элементах. Работает в любых браузерах. 

> Если вы подписались на событие через JavaScript с помощью свойства объекта ```on[event]```, т.е. способом, не рекомендованным стандартом ```addEventListener()```. То для отмены стандартного действия кроме ```event.preventDefault()``` также можно ещё использовать ```return false```

```js
element.onclick = function(event) {
  //...
  return false;
}
```

> Предупреждение: Данный способ (return false) не будет работать, если обработчик назначен через метод addEventListener().

### Event Delegation

Если создавать слушатели сразу для множества элементов на странице, то замедляется работа. Благодаря потоку событий можно слушать события на родительском элементе. 

Можно ставить обработчики событий на родительском элементе, а заетем использовать свойством ```target``` объекта ```event```, чтобы определить на каком дочернем элементе произошло событие. 

Прикрепляя обработчик событий к объемлющему эл-ту, у вас есть возможность реагировать всего на один элемент (а не ставить обработчики на каждый из его многочисленных потомков). 

Преимущества, связанные с делегированием событий

- Работа с новыми элементами
- Устранение неудобств, связанных с ключевым словом ```this```
- Упрощение кода

<details> 
<summary> event-delegation.html </summary>

```html
<!DOCTYPE html>
<html>
  <head>
  <meta charset="UTF-8">
  <title>JavaScript и jQuery - Глава 6</title>
    <link rel="stylesheet" href="css/c06.css" />
  </head>
  <body>
    <div id="page">
      <h1>Король вкуса</h1>
      <h2>Продовольственная лавка</h2>
      <ul id="shoppingList">
        <li class="complete"><a href="itemDone.php?id=1"><em>свежий</em> инжир</a></li>
        <li class="complete"><a href="itemDone.php?id=2">кедровые орешки</a></li>
        <li class="complete"><a href="itemDone.php?id=3">пчелиный мед</a></li>
        <li class="complete"><a href="itemDone.php?id=4">бальзамический уксус</a></li>
      </ul>
    </div>
    <script src="js/event-delegation.js"></script>
  </body>
</html>
```
</details>

<details> 
<summary> event-delegation.js</summary>

```js
function getTarget(e) {                          // Объявляем функцию
  if (!e) {                                      // Если объект события отсутствует 
    e = window.event;                            // Используем объект event, применявшийся в старых версиях IE 
  }
  return e.target || e.srcElement;               // Получаем цель события
}

function itemDone(e) {                           // Объявляем функцию
  // Удаляем элемент из списка
  var target, elParent, elGrandparent;           // Объявляем переменные
  target = getTarget(e);                         // Получаем ссылку того элемента, по которому был сделан щелчок
  elParent = target.parentNode;                  // Получаем соответствующий элемент из этого списка
  elGrandparent = target.parentNode.parentNode;  // Получаем соответствующий список
  elGrandparent.removeChild(elParent);           // Удаляем элемент из списка

  // Запрещаем переход по данной ссылке куда-либо с текущей страницы
  if (e.preventDefault) {                        // Если метод preventDefault() применим 
    e.preventDefault();                          // Используем preventDefault() 
  } else {                                       // Иначе
    e.returnValue = false;                       // Используем прием для старых версий IE 
  }
}

// Создаем слушатели событий для вызова функции itemDone() при щелчке
var el = document.getElementById('shoppingList');// Получаем список покупок

if (el.addEventListener) {                       // Если слушатели событий применимы
  el.addEventListener('click', function(e) {     // Добавляем слушатель событий щелчка
    itemDone(e);                                 // Вызывается функция itemDone()
  }, false);                                     // В потоке выполнения программы наступает фаза всплывания событий
} else {                                         // Иначе
  el.attachEvent('onclick', function(e) {        // Используем модель, применявшуюся в старых версиях IE: onclick
    itemDone(e);                                 // Вызываем функцию itemDone()
  });
}
```
</details>

### On which element the event occurred

Если при вызове функции необходимо определить на каком именно эл-те произошло событие, то удобнее всего пользоваться для этого свойством ```target``` объекта ```event```.
Но также можно решить и с помощью ```this```

#### Ключевое слово ```this```
Ключевое слово ```this``` означает владельца функции. Оно означает тот элемент, на котором произошло событие. 
Такой механизм работает, когда функции не сообщаются какие-либо параметры (и, соответственно, она не вызывается анонимной функции). 

```js
function checkUsername(){
 var elMsg = document.getElementById('feedback');
 if(this.value.length < 5){
   elMsg.innerHTML = 'Имя слишком короткое';
 } else {
   elMsg.innerHTML = ''; 
 }
}

var el = document.getElementById('username'); 
el.addEventListener('blur', checkUsername; false); 
```

#### Использование параметров
Если передаете функции параметры, то ```this``` больше не работает, т.к элемент, к которому был прикреплен слушатель событий, 
уже не является владельцем функции - напротив, здесь мы имеем дело с анонимной функцией. 
Можно сообщить функции тот элемент, на котором было вызвано событие, в качестве еще одного параметра. 

В обоих случая оптимальный подход связан с использованием объекта ```event```. 

```js
function checkUsername(el, minLength){
var elMsg = document.getElementById('feedback');
if(el.value.length < minLength){
  elMsg.innerHTML = 'Имя слишком короткое'; 
} else {
  elMsg.innerHTML = ''; 
}
}

var el = document.getElementById('username');
el.addEventListener('blur', function(){
  checkUsername(el, 5);
}, false);
```  