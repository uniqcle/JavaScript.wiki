- [**Creating Element**](https://github.com/uniqcle/JavaScript/wiki/Manipulating-jQuery-Element#creating-element) ```$(html)```
- [**Inserting**](https://github.com/uniqcle/JavaScript/wiki/Manipulating-jQuery-Element#inserting) 
```.append()```/```.appendTo()```, 
```.prepend()```/```.prependTo()```,
```.after()```/```.insertAfter()```, 
```.before()```/```.insertBefore()```, 
```.wrapAll()```/```.wrapInner()```,
- [**Coping**](https://github.com/uniqcle/JavaScript/wiki/Manipulating-jQuery-Element#coping) ```.clone()```,
- [**Replacing**](https://github.com/uniqcle/JavaScript/wiki/Manipulating-jQuery-Element#replacing) ```.replaceAll()```, ```.replaceWith()```
- [**Deleting**](https://github.com/uniqcle/JavaScript/wiki/Manipulating-jQuery-Element#deleting) 
```.detach()```, 
```.empty()```, 
```.remove()```, 
```.unwrap()```
- [**Removing**](https://github.com/uniqcle/JavaScript/wiki/Manipulating-jQuery-Element#removing) ```.detach().appendTo()```
- [**Sizing**](https://github.com/uniqcle/JavaScript/wiki/Manipulating-jQuery-Element#sizing) ```.width()```/```.innerWidth()```/```.outerWidth()```, ```.height()```/```.innerHeight()```/```.outerHeight()```
- [**Position**](https://github.com/uniqcle/JavaScript/wiki/Manipulating-jQuery-Element#position)  ```.offset()```, ```.position()```, ```.scrollTop()```/```.scrollLeft()```
 


### Creating Element

**1. Вариант. Посредством передачи HTML-строки**

Создание элементов в jQuery осуществляется посредством передачи HTML-строки в главную функцию этой библиотеки.
```js
jQuery( html [, ownerDocument ] )
```
```js
//  создание элемента из HTML-строки
$('<div class="alert-message">Новый текст сообщения.</div>'); 
// Пример создания нескольких элементов из HTML-строки
$('<figure>' +
  '<img src="cat_in_hat.png" alt="Кот в шляпе">' +
  '<figcaption>Кот в шляпе</figcaption>' +
'</figure>')
```

**2. Вариант. Поэлементный способ**

В том случае, если вы не уверены в источнике, из которого берёте HTML данные. 

```js
jQuery( html[, attributes] )
```

```js
$('<div class="alert-message">Новый текст сообщения.</div>')
// поэлементное создание HTML-кода представленного строчкой выше
$('<div>', {
  'class': 'alert-message',
  text: 'Новый текст сообщения.'
})
```

<details> 
<summary> Cоздадим HTML фрагмент, используя поэлементый способ создания </summary> 

```js
$('<figure>' +
  '<img src="cat_in_hat.png" alt="Кот в шляпе">' +
  '<figcaption>Кот в шляпе</figcaption>' +
'</figure>')
// поэлементное создание HTML-кода представленного строчками выше
$('<figure>')
  .append('<img>', {
    src: 'cat_in_hat.png',
    alt: 'Кот в шляпе'
  })
  .append('<figcaption>', {
    text: 'Кот в шляпе'
  });
```

</details>


> Созданный элемент не отобразиться на странице, так как мы его только создали. Для того чтобы элемент отобразился на странице его нужно вставить в неё.


### Inserting

> 1ая группа это методы **для вставки новых элементов внутрь других**  ```append```, ```appendTo```, ```prepend```, ```prependTo```, ```html``` и ```text```.

> 2ая группа это методы **для вставки новых элементов за пределами существующих элементов**, т.е. перед или после них. К ним относятся ```after```, ```insertAfter```, ```before``` и ```insertBefore```.

> 3я группа это методы, **для вставки нового контента обернутого относительно существующих** ```wrap```, ```wrapAll``` и ```wrapInner```.

#### ```.append()```

Добавляет контент внутрь выбранных элементов в конец, после имеющихся. 
```js
$( selector ).append( content, [content] ) 
```
```js
$(document).ready(function(){
  $("#btn1").click(function(){
    $("p").append(" <b>Appended text</b>.");
  });
  $("#btn2").click(function(){
    $("ol").append("<li>Appended item</li>");
  });
});
```

#### ```.appendTo()```
Методы ```.append()``` и ```.appendTo()``` выполняют одну и ту же задачу, главное отличие этих методов заключается в синтаксисе.
```js
$( content ).appendTo( selector )
```
 
```js
$(document).ready(function(){
  $("#btn1").click(function(){
  $(" <b>Appended text</b>.").appendTo('p'); 
  });
  $("#btn2").click(function(){
  $("<li>Appended item</li>").appendTo("ol"); 
  });
});
```

#### ```.prepend()```
Вставляет содержимое, указанное в параметре метода в начало каждого выбранного элемента в наборе совпавших элементов.
```js
$( selector ).prepend( content, [content] ) 
```
```js
$(document).ready(function(){
  $("#btn1").click(function(){
    $("p").prepend("<b>Prepended text</b>. ");
  });
  $("#btn2").click(function(){
    $("ol").prepend("<li>Prepended item</li>");
  });
});
```

#### ```.prependTo()```
Вставляет содержимое в начало каждого целевого элемента в наборе совпавших элементов. Методы ```.prepend()``` и ```.prependTo()``` выполняют одну и ту же задачу, главное отличие этих методов заключается в синтаксисе.
```js
$( content ).prependTo( selector )
```

```js
$(document).ready(function(){
  $("button").click(function(){
    $("<span>Hello World! </span>").prependTo("p");
  });
});
```

#### ```.after()```
Вставляет указанное содержимое, переданное в параметре метода после каждого выбранного элемента.
```js
$( target ).after( content ) 
```

```js
$(document).ready(function(){
  $("button").click(function(){
    $("p").after("<p>Hello world!</p>");
  });
});
```

#### ```.insertAfter()```
Вставляет указанное содержимое после каждого целевого элемента, переданного в параметре метода. 
```js
$( content ).insertAfter( target )
```
```js
$(document).ready(function(){
  $("button").click(function(){
    $("<span>Hello world!</span>").insertAfter("p");
  });
});
```

#### ```.before()```
Вставляет указанное содержимое, переданное в параметре метода перед каждыми выбранным элементом.
```js
$( selector ).before( content )
```
```js
$(document).ready(function(){
  $("button").click(function(){
    $("p").before("<p>Hello world!</p>");
  });
});
```
#### ```.insertBefore()```
Вставляет указанное содержимое перед каждым целевым элементом, переданным в параметре метода.
```js
$( content ).insertBefore( selector )
```
```js
$(document).ready(function(){
  $("button").click(function(){
    $("<span>Hello world!</span>").insertBefore("p");
  });
});
```

#### ```.wrapAll()```
Обертывает каждый совпавший элемент, или элементы в наборе, выбранными HTML элементами.
```js
$(selector).wrap( wrappingElement ) 
```

```js
$( document ).ready(function(){
	  $( "button" ).click(function(){ // задаем функцию при нажатиии на элемент <button>
	    $( "p" ).wrap('<div class="orangeBorder"></div>'); // обертываем каждый элемент <p> в документе  
	  });
	});
```

#### ```.wrapInner()```
Обертывает содержимое каждого HTML элемента, или элементов выбранными элементами.
```js
$(selector).wrapInner( wrappingElement ) 
```
```js
$(document).ready(function(){
  $("button").click(function(){
    $("p").wrapInner("<b></b>");
  });
});
```

### Coping

#### ```.clone()```
Создает копию выбранных элементов, включая дочерние узлы, текст и атрибуты.
```js
$( selector ).clone([withDataAndEvents] [, deepWithDataAndEvents])
```
Параметры ```withDataAndEvents``` и ```deepWithDataAndEvents``` являются необязательными. По умолчанию первый параметр равен ```false```, а второй равен значению первого.

Первый параметр ```withDataAndEvents``` указывает, следует ли копировать обработчики событий и данные вместе с элементами.

Второй параметр делает аналогичные действия, но не для самого клонированного элемента, а для всех его дочерних элементов.

```js
$(document).ready(function(){
  $("button").click(function(){
    $("p").clone().appendTo("body");
  });
});
```

### Replacing

#### ```.replaceAll()```
Позволяет заменить каждый целевой элемент набором соответствующих элементов. 
```js
$( content ).replaceAll( target )
```
```js
$(document).ready(function(){
  $("button").click(function(){
    $("<h2>Hello world!</h2>").replaceAll("p");
  });
});
```

#### ```.replaceWith()```
Заменяет выбранные элементы новым содержимым.
```js
$( selector ).replaceWith( content )
```
```js
$(document).ready(function(){
  $("button").click(function(){
    $("p:first").replaceWith("Hello world!");
  });
});
```
<details> 
<summary> При нажатию на кнопку button заменим её на элемент span с текстом, который был у кнопки. </summary> 

```html
<button>Кнопка</button>

<script>
  $('button').click(function () {
    $(this).replaceWith(function (index, content) {
      // index - инлекс элемента в текущем наборе
      // content - содержимое элемента
      return $('<span>', {
        css: { display: 'inline-block', 'background-color': 'yellow', border: '1px solid black', padding: '3px 10px' },
        text: content
      })
    });
  });
</script>
```

</details>

### Deleting

#### ```.detach()```
Метод ```.detach()``` удаляет выбранные элементы, включая текстовые и дочерние узлы, но **сохраняет данные и события**. Этот метод также сохраняет копию удаленных элементов, что позволяет восстановить их при необходимости.
```js
$(selector).detach()

// С дополнительным фильтром:
$("p").detach(":contains('Два')") // выбирает абзацы, которые содержат текст Два 
```
<details> 
<summary> Удаление и восстановление </summary> 

```html
<div id="detach-wrapper">
  <p>Кнопка, удалять которую будем с помощью метода detach:</p>
  <button id="detach">Нажмите для удаления</button>
</div>
<div id="remove-wrapper">
  <p>Кнопка, удалять которую будем с помощью метода remove</p>
  <button id="remove">Нажмите для удаления</button>
</div>
<div>
  <button id="action-add">Восстановить удалённые кнопки</button>
</div>

<script>
  // переменные, в которые будем сохранять кнопки, чтобы их можно было вернуть обратно
  var detachBtn, removeBtn;

  $('#detach').click(function () {
    // удаляем кнопку с помощью метода detach, сохраняем её в переменную detachBtn
    detachBtn = $(this).detach();
  });

  $('#remove').click(function () {
    // удаляем кнопку с помощью метода remove, сохраняем её в переменную removeBtn
    removeBtn = $(this).remove();
  });
  
  // при нажатию на кнопку #action-add добавляем удалённые кнопки detachBtn и removeBtn на страницу
  $('#action-add').click(function () {
    if ($('#detach').length === 0) {
      $('#detach-wrapper').append(detachBtn);
    }
    if ($('#remove').length === 0) {
      $('#remove-wrapper').append(removeBtn);
    }
  });
</script>
```

</details>


#### ```.empty()```
Метод .empty() **удаляет все дочерние узлы** (детей и потомков) и содержимое у выбранных элементов. Но **не удаляет сам элемент**, или его атрибуты.

```js
$(document).ready(function(){
  $("button").click(function(){
    $("div").empty();
  });
});
```

#### ```.remove()```

Удаляет выбранные элементы из дерева DOM, включая текстовые и дочерние узлы, и в отличии от метода .detach() **не сохраняет данные и события.**

```js
$( selector ).remove()

С дополнительным фильтром:
$( "p" ).remove(":contains('Два')") // выбирает абзацы, которые содержат текст Два 
```
```js
$("button").click(function(){
  $("p").remove();
});
```

#### ```.unwrap()```

Удаляет у выбранных элементов родительский элемент из дерева DOM, при этом вложенные элементы остаются на своем месте.
```js
.unwrap( [selector ] )
```
Метод ```unwrap``` имеет один необязательный параметр ```selector```. В качестве данного параметра задаётся селектор, который будет использоваться для проверки родительского элемента. Если родительский элемент не соответствует селектору, то он не будет убран из DOM.

```html
<div class="container-1">
  <div class="inner"></div>
</div>
<div class="container-2">  
  <div class="inner"></div>  
</div>

<script>
$('.inner').unwrap();

// после выполнения:
// <div class="inner"></div>
// <div class="inner"></div>
</script>
```
С использованием selector. Например будем удалять только те оборачиваемые элементы, которые соответсвуют селектору ".container-1"
```js
$('.inner').unwrap('.container-1');
    
// после выполнения:
// <div class="inner"></div>
// <div class="container-2">  
//   <div class="inner"></div>  
// </div>
```

### Removing
Если вам нужно именно переместить элемент, а не скопировать, то в jQuery это можно выполнить посредством использования нескольких методов.
```html
<div class="content-1">
  <p>...</p>
  <button id="move">Переместить кнопку в .content-2</button>
</div>
<div class="content-2">
  <p>...</p>
</div>

<script>
  $('#move').detach().appendTo('.content-2');

  // после выполнения:
  // <div class="content-1">
  //   <p>...</p>
  // </div>
  // <div class="content-2">
  //   <p>...</p>
  //   <button id="move">Переместить кнопку в .content-2</button>
  // </div>
</script>
```
### Sizing

```.width()```,  ширина контейнера (без границ, полей и отступов)

```.innerWidth()```, ширина контейнера плюс поля

```.outerWidth()``` ширина контейнера плюс поля и граница

```.outerWidth(true)``` ширина контейнера плюс поля, граница и отступы

```.height()```, высота контейнера (без границ, полей и отступов)

```.innerHeight()```, высота контейнера плюс поля

```.outerHeight()``` высота контейнера плюс поля и граница

```.outerHeight(true)``` высота контейнера плюс поля, граница и отступы

```js
$(function(){
	var $height = $('#page').height();

	$('ul').append('<p>Высота' + $height + '</p>');
	$('li').width('60%');
	$('li#two').width(200);
	$('li#three').width('75%');
});
```

### Position

Методы ```.offset()``` и ```.position()``` можно использовать для определения положения элементов на странице. 

```.offset()``` получает или устанавливает координаты элемента относительно угла ```document```

```.position()``` получает или устанавливает координаты эл-та относительно любого родительского узла,
вышедшего за пределы нормального потока (с помощью css смещения контейнера). Если ни один из родителей не 
находится за пределами нормального потока, возвращаемое значение будет такое же, как у метода ```.offset()```

Два метода помогают определить положение элемента:
- в рамках страницы
- относительно родительского узла

Каждый из них возвращает объект, содержащий 2 свойства:
- ```top``` положение относительно верхней границы документа или родительского контейнера
- ```left``` положение относительно левой границы док-та или родительского контейнера. 

```.sсrollTop()``` Возвращает вертикальную позицию прокрутки первого совпавшего элемента в наборе, или устанавливает вертикальную позицию прокрутки всем выбранным элементам в наборе.

Вертикальное положение прокрутки соответствует количеству пикселей, которые скрыты от глаз в верхней части области прокрутки. Если полоса прокрутки прижата к верху, или, если элемент не имеет прокрутки, то значение соответствует нулю.
```js
$( selector ).sсrollTop( value )
```
```js
$(function() {
  var $window = $(window);
  var $slideAd = $('#slideAd');
  var endZone = $('#footer').offset().top - $window.height() - 500;

  $window.on('scroll', function() {

    if (endZone < $window.scrollTop()) {
      $slideAd.animate({ 'right': '0px' }, 250);
    } else {
      $slideAd.stop(true).animate({ 'right': '-360px' }, 250);
    }

  });

});
```