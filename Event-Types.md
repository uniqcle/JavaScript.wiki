* [Mouse Events](https://github.com/uniqcle/JavaScript/wiki/Event-Types#mouse-events)
* [Keyboard Events](https://github.com/uniqcle/JavaScript/wiki/Event-Types#keyboard-events)
* [Form Events](https://github.com/uniqcle/JavaScript/wiki/Event-Types#form-events)
* [Frame/Object Events](https://github.com/uniqcle/JavaScript/wiki/Event-Types#frameobject-events)
* [DOM Events](https://github.com/uniqcle/JavaScript/wiki/Event-Types#dom-events)
* [Drag Events](https://github.com/uniqcle/JavaScript/wiki/Event-Types#drag-events)
* [Clipboard Events](https://github.com/uniqcle/JavaScript/wiki/Event-Types#clipboard-events)
* Animation Events
* Media Events
* Transition Events
* Server-Sent Events
* Touch Events
* Print Events
* Misc Events
 

### ```Mouse Events```
| Событие  |     Описание    |   
|----------|:--------------|  
| ```mousedown``` | кнопка мыши нажата над некоторым элементом, но ещё не отпущена. |
| ```mouseup``` | кнопка мыши отпущена |
| ```click ``` | Клик мыши. ```mousedown -> mouseup -> click``` |
| ```contextmenu``` | Клик правой кнопкой мыши.  ```mousedown -> mouseup -> contextmenu``` |
| ```dblclick``` | Двойной клик. ```mousedown -> mouseup -> click -> mousedown -> mouseup -> click -> dblclick``` |
| ```mouseover``` | Курсор мыши входит в область, принадлежащей элементу или одному из его детей. |
| ```mouseout``` | Когда курсор мыши уходит из области, принадлежащей элементу или одному из его детей. |
| ```mousemove``` | Когда курсор мыши перемещается внутри области |
| ```mouseenter``` | Указатель мыши входит в область, принадлежащую элементу. Это событие часто используется вместе с событием ```mouseleave```, которое происходит, когда указатель мыши уходит из области, принадлежащей элементу. Событие ```mouseenter``` подобно событию ```mouseover``` и отличается от него только тем, что событие ```mouseenter``` не всплывает |
| ```mouseleave``` | Указатель мыши уходит из области, принадлежащей элементу. Событие ```mouseleave``` подобно событию ```mouseout``` и отличается от него только тем, что событие ```mouseleave``` не всплывает |

<details> 
<summary> Событие click</summary> 

```js
// Создание HTML-разметки для сообщения
var msg = '<div class=\"header\"><a id=\"close\" href="#">закрыть X</a></div>';
msg += '<div><h2>Техническое обслуживание</h2>';
msg += 'С 12 до 13 часов на сервере производится техническое обслуживание. ';
msg += 'Во время обслуживания могут происходить незначительные сбои в работе сайта.</div>';

var elNote = document.createElement('div');       // Создаем новый элемент
elNote.setAttribute('id', 'note');                // Добавляем идентификатор объявления
elNote.innerHTML = msg;                           // Добавляем сообщение
document.body.appendChild(elNote);                // Записываем его на страницу

function dismissNote() {                          // Объявляем функцию
  document.body.removeChild(elNote);              // Удаляем объявление
}

var elClose = document.getElementById('close');   // Получаем кнопку для закрытия объявления 
elClose.addEventListener('click', dismissNote, false);// Нажимаем эту кнопку и закрываем объявление
```
</details>

<details> 
<summary> Событие mousemove</summary> 

```js
var sx = document.getElementById('sx');        // Элемент для записи значения screenX
var sy = document.getElementById('sy');        // Элемент для записи значения screenY
var px = document.getElementById('px');        // Элемент для записи значения pageX
var py = document.getElementById('py');        // Элемент для записи значения pageY
var cx = document.getElementById('cx');        // Элемент для записи значения clientX
var cy = document.getElementById('cy');        // Элемент для записи значения clientY

function showPosition(event) {                 // Объявляем функцию
  sx.value = event.screenX;                    // Обновляем элемент, используя значение screenX
  sy.value = event.screenY;                    // Обновляем элемент, используя значение screenY
  px.value = event.pageX;                      // Обновляем элемент, используя значение pageX
  py.value = event.pageY;                      // Обновляем элемент, используя значение pageY
  cx.value = event.clientX;                    // Обновляем элемент, используя значение clientX
  cy.value = event.clientY;                    // Обновляем элемент, используя значение clientY
}

var el = document.getElementById('body');      // Получаем элемент body
el.addEventListener('mousemove', showPosition, false); // Позиция обновляется при перемещении мыши
```
</details>

### Keyboard Events
Порядок возникновения событий: ```keydown -> keypress -> keyup```

| Событие  |     Описание    |   
|----------|:--------------|  
| ```keydown``` | Пользователь нажал клавишу. Если он удерживает клавишу, событие повторяется. |
| ```keyup``` | Пользователь отпустил клавишу |
| ```keypress``` | Вставляется символ. Если удерживается - событие повторяется. |

<details> 
<summary> Событие keypress </summary> 

```js
var el;                                                    // Объявляем переменные

function charCount(e) {                                    // Объявляем функцию
  var textEntered, charDisplay, counter, lastkey;          // Объявляем переменные
  textEntered = document.getElementById('message').value;  // Пользовательский текст
  charDisplay = document.getElementById('charactersLeft'); // Элемент счетчика
  counter = (180 - (textEntered.length));                  // Количество оставшихся символов
  charDisplay.textContent = counter;                       // Отображение оставшихся символов

  lastkey = document.getElementById('lastKey');            // Получение клавиши, нажатой последней 
  lastkey.textContent = 'ASCII-код последней нажатой клавиши: ' + e.keyCode; // Создаем сообщение
}

el = document.getElementById('message');                   // Получаем элемент, в котором находится сообщение
el.addEventListener('keypress', charCount, false);// Событие keypress 
```
</details>

### Form Events
| Событие  |     Описание    |   
|----------|:--------------|  
| ```focus``` | Элемент получает фокус. Данное событие не всплывает. |
| ```blur``` | Объект теряет фокус. Данное событие не всплывает. |
| ```focusin``` | Элемент получает фокус. Событие ```focusin``` подобно событию ```focus```, но отличается от него тем, что оно всплывает.  |
| ```focusout``` | Элемент теряет фокус. Событие ```focusout``` подобно событию ```blur```, но отличается от него тем, что оно всплывает.  |
| ```change``` | Изменение значения элемента, но уже после того как элемент потерял фокус. |
| ```input``` | Изменение значение элемента ```input``` или элемента ```textarea```. Отличается от события ```change``` тем, что происходит сразу же после изменения значения элемента. |
| ```invalid``` | Элемент ```input```, данные которого необходимо отправить вместе с другими данными формы на сервер, содержит недопустимые данные. |
| ```submit``` | Пользователь отправил форму. Нажал кнопку ```submit``` |
| ```reset``` | Пользователь нажал кнопку сброса формы |
| ```search``` | Возникает после того как пользователь нажимает на клавишу ```Enter``` или нажимает кнопку ```"x"``` (отмена) в элементе ```input``` с ```type="search"```. |
| ```select``` | Пользователь выделил часть текста в поле ввода формы |

<details> 
<summary> Событие focus и blur</summary> 

```js
function checkUsername() {                        // Объявляем функцию
  var username = el.value;                        // Сохраняем имя пользователя в переменной
  if (username.length < 5) {                      // Если в имени пользователя меньше 5 символов
    elMsg.className = 'warning';                  // Изменяем атрибут class у этого сообщения
    elMsg.textContent = 'Имя слишком короткое...';// Стираем сообщение
  } else {                                        // Иначе
    elMsg.textContent = '';                       // Обновляем сообщение
  }
}

function tipUsername() {                          // Объявляем функцию
  elMsg.className = 'tip';                        // Меняем у сообщения атрибут class
  elMsg.innerHTML = 'Имя пользователя должно содержать не менее 5 символов'; // Добавляем сообщение
}

var el = document.getElementById('username');     // Получаем введенное имя пользователя
var elMsg = document.getElementById('feedback');  // Элемент, в котором будет содержаться сообщение

// Когда поле для ввода имени пользователя получает / теряет фокус, вызываем одну из функций, записанных выше:
el.addEventListener('focus', tipUsername, false); // Событие focus вызывает функцию tipUsername()
el.addEventListener('blur', checkUsername, false);// Событие blur вызывает функцию checkUsername()

/* ВАРИАНТ ДЛЯ ОБЕСПЕЧЕНИЯ СОВМЕСТИМОСТИ С IE8 (и версии ниже)

if (el.addEventListener) {
  el.addEventListener('focus', tipUsername, false);
  el.addEventListener('blur', checkUsername, false);
} else {
  el.attachEvent('onfocus', tipUsername);
  el.attachEvent('onblur', checkUsername);
}

*/
```

</details>

### Frame/Object Events
События пользовательского интерфейса происходят когда пользователь взаимодействует с интерфейсом самого браузера, а не с веб-страницей. 

| Событие  |     Описание    |   
|----------|:--------------|  
| ```DOMContentLoaded``` | браузер полностью загрузил HTML, было построено DOM-дерево, но внешние ресурсы, такие как картинки ```<img>``` и стили, могут быть ещё не загружены. |
| ```load``` | Загрузка веб-страницы завершена. Наиболее часто используется для элемента body, чтобы выполнить сценарий сразу же после того как веб-страница полностью загрузится. |
| ```unload``` | Происходит при выгрузке страницы (например, при закрытии вкладки (окна) браузера). |
| ```beforeunload``` | Событие происходит, перед тем как документ будет выгружен. Это событие позволяет отображать дополнительное сообщение в диалоговом окне подтверждения "Вы действительно хотите покинуть эту страницу?". Стандартное сообщение, которое появляется при закрытии документа, может отличаться в разных браузерах. Но его Вы не можете изменить или удалить, Вы можете только с помощью этого метода добавить к нему собственное сообщение, которое будет отображаться вместе с сообщением по умолчанию. |
| ```error``` | Браузер встретил ошибку JS |
| ```resize``` | Размер окна браузера был изменен |
| ```scroll``` | Пользователь прокрутил страницу вниз или вверх |

<details> 
<summary> Событие load</summary> 

```js
function setup() {                                  // Объявляем функцию
  var textInput;                                    // Создаем переменную
  textInput = document.getElementById('username');  // Получаем имя, введенное пользователем
  textInput.focus();                                // Помещаем имя пользователя в фокус
}

window.addEventListener('load', setup, false); // Когда страница загрузится, вызываем функцию setup()
```

</details>

<details> 
<summary> Событие unload</summary> 

```js
function setup() {
  var textInput;
  textInput = document.getElementById('message');
  textInput.focus();
}

window.addEventListener('DOMContentLoaded', setup, false);

window.addEventListener('beforeunload', function(event) {
  // Пример обновлен для обеспечения кросс-браузерной совместимости (по рекомендации MDN)
  var message = 'Вы ввели данные, которые не будут сохранены';
  event.returnValue = message;
  return message;
});

//ИЛИ ТАК

/*
window.onbeforeunload = function(e) {
  var dialogText = 'Dialog text here';
  e.returnValue = dialogText;
  return dialogText;
};

Когда это событие возвращает (или выставляет свойство returnValue)  значение, 
отличное от null или undefined, пользователю предлагается подтвердить unload 
страницы в prompt 
*/
```

</details>

### DOM Events
События, связанные с изменением DOM-элементов (добавление/удаление).

| Событие  |     Описание    |   
|----------|:--------------|  
| ```DOMNodeInserted``` | Срабатывает, когда дерево DOM вставляет узел - например, при помощи метода ```appendChild```, ```replaceChild```, ```insertBefore``` |
| ```DOMNodeRemoved``` | Срабатывает, когда из дерева DOM удалятся элемент - например, при помощи методов ```removeChild()```, ```replaceChild()``` |
| ```DOMSubtreeModified``` | Срабатывает при изменении структуры дерева DOM (только после 2-х вышеупомянутых событий) |
| ```DOMNodeInsertedIntoDocument``` | Срабатывает, когда узел вставляется в дерево DOM как потомок другого узла, уже имеющегося в документе.  |
| ```DOMNodeRemovedFromDocument``` | Срабатывает, когда из дерева DOM удаляется узел, а его родительский узел остается в документе |

<details> 
<summary> Изменение DOM </summary> 

```js
var elList, addLink, newEl, newText, counter, listItems; // Объявляем переменные

elList  = document.getElementById('list');               // Получаем список
addLink = document.querySelector('a');                   // Получаем кнопку добавления элемента
counter = document.getElementById('counter');            // Получаем счетчик элементов

function addItem(e) {                                    // Объявляем функцию
  e.preventDefault();                                    // Подавляем стандартное поведение ссылки 
  newEl = document.createElement('li');                  // Новый элемент li
  newText = document.createTextNode('New list item');    // Новый текстовый узел
  newEl.appendChild(newText);                            // Добавляем текст в li
  elList.appendChild(newEl);                             // Добавляем li в список
}

function updateCount() {                                 // Объявляем функцию
  listitems = list.getElementsByTagName('li').length;    // Получаем общее количество элементов li
  counter.innerHTML = listitems;                         // Обновляем счетчик
}

addLink.addEventListener('click', addItem, false);       // Щелчок по кнопке
elList.addEventListener('DOMNodeInserted', updateCount, false); // DOM обновляется
```

</details>

### Drag Events
События, связанные с перетаскиваемым объектом (draggable target, исходный объект):

| Событие  |     Описание    |   
|----------|:--------------|  
| ```dragstart``` | Происходит, когда пользователь начал перетаскивать элемент |
| ```drag``` | Происходит, когда пользователь перетаскивает элемент |
| ```dragend``` | Происходит, когда пользователь закончил перетаскивания элемента, т.е. когда отпустил курсор мыши. |

События, связанные с объектом (drop target), который принимает перетаскиваемый объект (draggable target)

| Событие  |     Описание    |   
|----------|:--------------|  
| ```dragenter``` | Происходит, когда перетаскиваемый объект (draggable target) вошёл в область элемента (drop target), который может принять перетаскиваемый объект (draggable target) |
| ```dragleave ``` | Происходит, когда перетаскиваемый объект (draggable target) покидает пределы элемента (drop target), который может его принять. |
| ```dragover``` | Происходит, когда перетаскиваемый объект (draggable target) перемещается в области элемента (drop target), который может его принять. |
| ```drop``` | происходит, когда пользователь отпускает перетаскиваемый объект (draggable target) в область элемента (drop target) |

### Clipboard Events
| Событие  |     Описание    |   
|----------|:--------------|  
| ```cut``` | Происходит, когда пользователь вырезает содержимое элемента. |
| ```copy``` | Пользователь копирует содержимое элемента. Событие ```copy``` также происходит, когда пользователь копирует элемент (например, изображения, созданные с помощью элемента ```img```). Событие ```copy``` используется в основном для элементов ```input``` с ```type="text"```. |
| ```paste``` | Происходит, когда пользователь вставляет некоторое содержимое в элемент. |