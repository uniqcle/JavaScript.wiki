Задает или возвращает одно или несколько свойств стиля для выбранных элементов.
```js
$( selector ).сss( propertyName, value ) // устанавливаем значение CSS свойства 

$( selector ).сss( {   // устанавливаем значения CSS свойств (передаем в объекте) 
		propertyName: value,
		propertyName: value,
		propertyName: value
		} ) 
// устанавливаем значение CSS свойства с использованием функции
$( selector ).сss( propertyName, function( index, value) ) 
```

jQuery одинаково интерпретирует как CSS, так и DOM свойства. 
```js
.css({ "background-color": "#000",
	   "border-left": "1px solid green" })

.css({ "backgroundColor": "#000",
	   "borderLeft": "1px solid green" })
```
```js
  // Изменяем некоторые свойства всех элементов списка.
  $('li').css({
    'background-color': '#c5a996',
    'border': '1px solid #fff',
    'color': '#000',
    'text-shadow': 'none',
    'font-family': 'Georgia',
    'padding-left': '+=75'
  });
});
```
В качестве значения строки также можно использовать относительные значения, которые начинаются с ```+=``` или ```-=```. Первое выражение используется для увеличения текущего значения CSS свойства, а второе - для уменьшения.
```js
// увеличим отступ слева и справа у элементов .container на 10px:
$('.container').css({
  "padding-left": "+=10",
  "padding-right":"+=10"
});
```
Ещё один способ использования метода css - это применение в качестве 2 параметра функции.
```js
.css('имяСвойства',функция)
// функция: Function( Integer index, String value ) => String или Number
```
Вариант использования метода css, у которого в качестве второго параметра используется функция обычно находить применение, когда значение необходимо как-то вычислить или определить по какому-то алгоритму.

Например, установим всем элементам ```.text```, у которых цвет шрифта не равен чёрному, CSS свойство ```color```, равное ```red```.

```js
$('.text').css('color',function(index,value){
  if (value!=='rgb(0, 0, 0)') {
    return 'red';
  }
});
```

> при использовании метода ```.css()```, jQuery игнорирует директиву ```!important```, которая отменяет значимость последнего определенного стиля. Если Вам необходимо сделать какой-то стиль приоритетным, то Вы можете определить это в таблице стилей, и, например, добавить этот класс элементу с помощью метода ```.addClass()```.

Чтобы в jQuery убрать определённый стиль у элемента, ему необходимо присвоить просто пустую строку.
```js
$('img').css('height','');
```

<details> 
<summary> Изменение св-в CSS </summary> 

```js
//Получение свойства объекта
var colorVar = $('#main_h1').css('color');

//Изменение свойств объекта. 1 способ
$('#main_h1').css('font-size', 19).css('color', 'blue');

//Изменение свойств объекта. 2 способ - с помощью литерала объекта
$('#main_h1').css({'color':'green', 'font-size': '25px'});
```

</details>

<details> 
<summary> Использование функции в качестве значения параметра метода .css() </summary> 

```html
<!DOCTYPE html>
<html>
	<head>
		<title>Использование функции в качестве значения параметра метода .css()</title>
		<style>CSS стили</style>
		<script src = "https://ajax.googleapis.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>
		<script>
	$( document ).ready(function(){
	  $( "button" ).click(function(){ // задаем функцию при нажатиии на элемент <button>
	   $( "div" ).css( "width", function( index, value ){
	     return parseFloat( value ) * 1.1;} ); // с помощью функции parseFloat преобразуем строку в число (старое значение) * 1.1});
	   });
	});
		</script>
	</head>
	<body>
		<button>Клик</button>
		<div></div>
	</body>
</html>
```

</details>

<details> 
<summary> при нажатии на HTML элемент div выведим его ширину и высоту </summary> 

```html
<div style="width: 100px; height: 100px; background-color: bisque;"></div>
<div style="width: 200px; height: 200px; background-color: lightseagreen;"></div>
...
<script>
  // при нажатии на элемент div
  $('div').click(function () {
    // создадим переменную, которая будет содержать результат
    var output = [];
    // получим значения сразу нескольких CSS свойств
    var cssProperties = $(this).css(['width', 'height']);
    // переберём полученные свойства
    $.each(cssProperties, function (prop, value) {
      // добавим в массив элемент, содержащий имя свойства и значения
      output.push(prop + ": " + value);
    });
    //выведем массив в качестве содержимого элемента
    $(this).html(output.join('<br>'));
  });
</script>
```

</details>